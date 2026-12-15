# Internship Watcher

> **Legacy Discord bot.** This is Avy's personal Discord alert bot, forked on 2026-11-25 from [`avyukthNarra/-internship-watcher`](https://github.com/avyukthNarra/-internship-watcher), which is becoming a Supabase-backed website. Board and filter improvements there are pulled in here by hand.

This repository monitors internship postings and routes matching jobs to Discord and email. It is designed to run from GitHub Actions or locally. GitHub's schedule is best effort, so the `*/10` cron is a request to GitHub rather than a delivery guarantee; runs can be delayed for hours.

## Architecture

Each watcher run:

1. Fetches the company boards listed in `config.json` using the Greenhouse, Lever, Ashby, and Workday public APIs. It also reads the enabled SimplifyJobs, vanshb03, and Jobright feeds. The vanshb03 feed (`vanshb03` in `config.json`, with `max_age_days` and `year`) is a separate list of internships whose links are the maintainer's `go.vansh.nyc` shortlinks; cross-feed duplicates are caught by the company, title, location, and season fingerprint, not by URL.
2. Applies the title, location, and season filters to every source. The top-level `terms` list applies to all sources; `simplify.terms` remains a backward-compatible fallback only when top-level `terms` is absent. `keep_unknown_terms` controls whether a posting with no recognizable season term is retained and defaults to keeping unknown terms.
3. Identifies postings by ATS identity or canonical URL. Known campaign parameters are removed, while other URL query parameters are preserved because they may identify the job. Exact identities remain known indefinitely. Cross-source fuzzy fingerprints are retained for `dedup_days` (30 days by default). Legacy `norm:` entries in state are ignored for matching and are not removed.
4. Places each new job into `delivery_state.json` with its individual destinations. Discord notifications are individual posts. There are no digest messages. `max_discord_per_run` defaults to 50; undelivered destinations remain queued for a later run.
5. Delivers to the configured Discord webhooks and email. Retired Notion destinations are skipped without replaying completed deliveries.

The watcher checkpoints intent before external delivery and uses atomic JSON writes. A request timeout can still mean that Discord accepted a message before the response was lost, so a retry can duplicate a Discord post.

The repository also contains the `internship-pinger` Cloudflare Worker. It triggers the `watch.yml` workflow and monitors completed main-branch runs, sending hourly stale or failure warnings. See [`internship-pinger/README.md`](internship-pinger/README.md) for its setup.

The Python modules have separate responsibilities:

| Module | Responsibility |
| --- | --- |
| `watcher.py` | Discover, filter, deduplicate, checkpoint, and deliver postings |
| `job_feeds.py` | Shared board endpoints and feed validation |
| `project_config.py` | Validate configuration, import personal webhook settings, and resolve defaults |
| `source_health.py` | Calculate scan health, format summaries, and choose the run's exit status |
| `job_utils.py` | Job identities, preferences, and atomic JSON storage |

## Setup

Install dependencies with:

```bash
pip install -r requirements.txt
```

### Discord webhooks

Create one or two Discord webhooks and provide their URLs as repository secrets or local environment variables:

| Variable | Use |
| --- | --- |
| `DISCORD_WEBHOOK_URL` | General notifications |
| `DISCORD_WEBHOOK_URL_TOP` | Optional top-company notifications |

For personal profile webhooks, set the `PERSONAL_WEBHOOKS_JSON` GitHub secret to a JSON object mapping `DISCORD_WEBHOOK_*` environment-variable names to webhook URLs. For example, use a placeholder value such as `{"DISCORD_WEBHOOK_URL_EXAMPLE":"https://discord.com/api/webhooks/REDACTED"}`; never commit a real token. The workflow imports these mappings before running the watcher. A profile's `webhook_env` must start with `DISCORD_WEBHOOK_`. This secret is already exposed by the workflow; adding or changing profiles only requires configuration and the matching secret mapping.

### Email

Email is optional. Set `SMTP_USER`, `SMTP_PASS`, and optionally `ALERT_EMAIL`; `SMTP_HOST` and `SMTP_PORT` can be configured in `config.json` or the environment.

### Dry runs and credentials

With no delivery credentials, or with `python watcher.py --dry-run`, the watcher fetches and previews matching boards and feeds but does not write state or call Discord or email. Fetching public boards is the only external activity in this mode. A normal run requires at least one configured delivery destination.

## Configuration

`config.json` contains the `companies` entries plus explicit defaults for `terms`, `keep_unknown_terms`, `dedup_days` (30), `max_discord_per_run` (50), `follow_up_days` (14, retained for compatibility only), and `profiles` (an empty object unless configured). It also contains the SimplifyJobs and Jobright feed settings. Add a board only after verifying its slug with `verify_boards.py`; unsupported or stale slugs can return 404. The configured `exclude_locations` list uses word-boundary matching and keeps locations that clearly contain a US state or USA. Empty or unknown locations are retained.

New or changed company boards are seeded silently on their first successful fetch: their current postings are recorded without Discord or email delivery, and later postings can alert normally. A failed fetch is retried; dry runs do not save the seed. Existing boards retain their alert behavior, and aggregate feeds are unchanged.

To find boards you don't track yet, `discover_boards.py` tries likely Greenhouse, Lever, and Ashby slugs for a list of company names (`--names file.txt`) or for the open Y Combinator list of companies that are hiring (`--yc --min-team 10`). It prints boards with matching internship postings for you to review and never edits `config.json`; verify each pick with `verify_boards.py --candidate ATS BOARD` before adding it. A board listed under `[NAME DIFFERS - check]` may belong to a different company with a similar name.

Wayve is fetched directly from its Ashby board. Postman is not configured as a direct board; it is included in the SimplifyJobs company filter and remains eligible for Jobright routing. Postman alerts depend on those feeds publishing matching jobs within the configured age window.

### Alert channels

The shipped config has role channels (`swe`, `data`, `research`, `ml`, `embedded`, `hardware`, `quant`). Embedded and firmware titles go to `embedded` only; other hardware goes to `hardware`; `swe` skips embedded titles. A title that fits two roles (for example "Machine Learning Software Intern") posts in both. They stay inactive until `DISCORD_WEBHOOK_SWE`, `_DATA`, `_RESEARCH`, `_ML`, `_EMBEDDED`, `_HARDWARE`, and `_QUANT` are added to `PERSONAL_WEBHOOKS_JSON`.

To get pings for specific companies, add a shared watchlist entry and have people follow that Discord channel:

```json
{"name": "watchlist", "webhook_env": "DISCORD_WEBHOOK_WATCHLIST", "companies": ["Nvidia", "Jane Street"]}
```

Company names match as whole words in any case, so `Nvidia` also matches "NVIDIA Corp". Add or remove names in `config.json`; matching jobs post as they drop.

`alert_channels` (optional list) posts matching jobs into extra Discord channels, in addition to the normal channel. Each entry has a `name`, a `webhook_env`, and any of `roles`, `exclude_roles`, `companies`, `locations`, `terms`, `categories`, `keep_unknown_terms`; empty or missing lists impose no restriction, but an entry must set at least one of `roles`, `companies`, `locations`, `terms`, `categories` (otherwise it would repeat every job). `exclude_roles` rejects titles containing any listed word. Several entries may share one `webhook_env`; a job that matches more than one still posts there once. People opt in by turning on notifications for the channels they care about, so no per-person setup is needed.

```json
{
  "alert_channels": [
    {"name": "quant", "webhook_env": "DISCORD_WEBHOOK_QUANT",
     "companies": ["Jane Street", "Citadel", "Two Sigma"]},
    {"name": "ml-nyc", "webhook_env": "DISCORD_WEBHOOK_MLNYC",
     "roles": ["machine learning", "ml"], "locations": ["New York"], "terms": ["Summer 2027"]}
  ]
}
```

`simplify.category_exclude` (a map of category to keywords) drops category-only pulls whose title contains an unwanted word, for example `"Hardware": ["materials", "technician"]`, and `simplify.category_roles` does the reverse, keeping only titles that contain one of the listed words. Both apply only to postings pulled because of their category, never to companies you track, and are matched as whole words.

A SimplifyJobs term of `N/A` (and `TBD`, `unknown`, `none`) is treated as an unknown season, so `keep_unknown_terms` decides whether those postings are kept. Previously `N/A` was mistaken for a season that never matched, which silently hid those postings.

Channels (and profiles) can also match on `categories`, the SimplifyJobs category of a posting (for example `Hardware`, `Quant`, `Software`, `AI/ML/Data`, `Product`). Only SimplifyJobs postings carry a category.

`simplify.include_categories` pulls every SimplifyJobs posting in those categories regardless of company, still subject to the title, location, and season filters. Such postings go to the general channel and any matching alert channel, but not the TOP channel unless the company is one you track. The shipped config pulls `Hardware` and `Quant` and defines `hardware` and `quant` alert channels; those channels stay inactive until you add `DISCORD_WEBHOOK_HARDWARE` and `DISCORD_WEBHOOK_QUANT` to `PERSONAL_WEBHOOKS_JSON`.

Add each channel's webhook URL to the `PERSONAL_WEBHOOKS_JSON` secret under the same name (for example `{"DISCORD_WEBHOOK_QUANT": "https://discord.com/api/webhooks/REDACTED"}`); no workflow change is needed. A channel whose webhook is not set is skipped.

For profiles, use Discord user IDs as keys, for example:

```json
{
  "profiles": {
    "123456789012345678": {
      "roles": ["machine learning", "software"],
      "companies": ["Example"],
      "locations": ["New York"],
      "terms": ["Summer 2027"],
      "keep_unknown_terms": true,
      "webhook_env": "DISCORD_WEBHOOK_URL_EXAMPLE",
      "follow_up_days": 14
    }
  },
  "max_discord_per_run": 50,
  "dedup_days": 30,
  "follow_up_days": 14,
  "keep_unknown_terms": true
}
```

## Durable state

These files are runtime state. GitHub Actions persists them after each run; local runs write them beside the scripts.

| File | Contents |
| --- | --- |
| `seen.json` | Previously observed source posting IDs (private: kept in the `internship-watcher-state` repo) |
| `delivery_state.json` | Known identities, 30-day fingerprints, legacy `norm:` entries ignored but retained, and pending per-destination queues (private: kept in the `internship-watcher-state` repo) |
| `message_map.json` | Recent Discord message IDs and jobs for delivery receipts (private: kept in the `internship-watcher-state` repo) |
| `notion_state.json` | Archived tracker checkpoints retained for private snapshot compatibility. Do not delete or reseed. |
| `health.json` | Last completed scan, source successes/failures, matching and new counts, pending deliveries, parked (given-up) deliveries, sync errors, and the SimplifyJobs ETag cache (an unchanged feed is skipped via HTTP 304, refetched in full at least hourly and whenever filter settings change) (private: kept in the `internship-watcher-state` repo) |

`health.json` is also the run's operational summary: a source failure or pending delivery is reported explicitly and retried through durable state. A failing source records `failing_since`. Once it has been down for 5 hours the watcher opens a `source-down` GitHub issue (closed automatically on recovery) and dispatches the `source-doctor.yml` workflow, where Claude investigates and opens a PR updating `config.json`; the run itself still succeeds. A broad outage (more than 5 stale sources, or 10% of sources), pending deliveries, and delivery errors fail the run. The source doctor is off unless the repository variable `SOURCE_DOCTOR_ENABLED` is `true`, and it also needs a `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`) or `ANTHROPIC_API_KEY` repository secret.

## Local run

```bash
python watcher.py --dry-run
python watcher.py
```

Check the boards in the actual configuration, a selected company, or a new candidate:

```bash
python verify_boards.py
python verify_boards.py --company Wayve
python verify_boards.py --candidate ashby wayve
python verify_boards.py --candidate workday nvidia/NVIDIAExternalCareerSite/wd5
```

The verifier uses the same endpoints and feed-shape checks as the watcher, reports HTTP/schema errors, and exits nonzero if any board fails. It does not change runtime state or send notifications. Feed options and personal preferences are validated before a watcher scan begins.

Run the tests with `python3 -m unittest discover -s tests -v` and `node --test internship-pinger/worker.test.js`. The workflow always uploads the five state files as a recovery artifact with seven-day retention. Its persistence step always runs, makes up to three rebase/push attempts, and preserves the artifact if a rebase conflict prevents pushing. Do not assume the scheduled workflow runs exactly every ten minutes.

See [IMPROVEMENTS.md](IMPROVEMENTS.md) for prioritized maintenance suggestions and their tradeoffs.

## Troubleshooting

- A 404 for a board usually means its ATS slug changed. Verify it before editing `config.json`.
- A nonzero pending count in `health.json` means a destination will be retried on a later run.
- A duplicate Discord post can result from an accepted webhook request whose response timed out. The queue preserves work for retry; it does not claim exactly-once delivery.
- Deleting state files causes history to be reconsidered. Preserve `seen.json`, `delivery_state.json`, `message_map.json`, and `notion_state.json` unless you intentionally want to reprocess work.

Workday company entries use `ats: "workday"` with `tenant`, `site`, and `host` (for example `wd5`). The verifier accepts `--candidate workday TENANT/SITE/HOST` and `--company NAME`. Workday searches for `intern` and is relevance-capped at the first 100 search results per tenant; enabled aggregate feeds provide backup coverage. Relative posting dates are approximate and may be unavailable.
