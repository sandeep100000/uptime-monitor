# Uptime Monitor

A tiny GitHub Actions cron that checks a list of sites every 5 minutes and
emails (via [Resend](https://resend.com)) when one goes **down** — and again
when it **recovers**. It only emails on a *state change*, so a long outage
won't flood your inbox.

This repo is intentionally **public** so GitHub Actions minutes are free and
unlimited. It contains no application code or secrets — the email key and
recipient live in repo **Secrets**, never in the workflow.

## Setup
1. Add two repo secrets (**Settings → Secrets and variables → Actions**):
   - `RESEND_API_KEY` — a Resend API key allowed to send from your verified domain.
   - `ALERT_EMAIL` — where alerts are sent.
2. Edit the `SITES` list in [`.github/workflows/uptime.yml`](.github/workflows/uptime.yml) (one URL per line).
3. Done — it runs every 5 minutes. Trigger a manual test from the **Actions** tab → *Uptime Monitor* → **Run workflow**.

## How "down" is decided
A site is **down** if the request times out / can't connect (`HTTP 000`) or
returns a **5xx** status. Everything else (2xx/3xx/4xx) counts as up.
