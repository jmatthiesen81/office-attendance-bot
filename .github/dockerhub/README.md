<!--
  Docker Hub description of netinventors/office-attendance-bot.

  Published by .github/workflows/dockerhub-description.yml on every push to
  canon that changes this directory, once the repository variable
  DOCKERHUB_ENABLED is true. Docker Hub does not resolve relative links, so
  use absolute URLs (GitHub links point to the canon branch).
  Limit: 25,000 bytes. The short description lives in short-description.txt
  (max. 100 bytes). Source of the content: README.md and docs/en/.
-->

# Office Attendance Bot

A small, self-contained Slack app for weekly office attendance planning.

- Every week (default **Monday 07:00 Europe/Berlin**) each member of the target group gets a private message to tick the days they will be in the office.
- Answers can be changed until the deadline (default **Friday 08:00** of the polled week).
- The results channel holds **exactly one summary message per week**, updated in place on every change.
- Optional reminders go to everyone who has not answered yet.
- Time off: whoever is away all week gets no poll or reminders and is listed as away in the summary.
- Messages in 15 languages, each also, for fun, in nerd and pirate speak (`BOT_LANGUAGE`).
- Optional web interface with Slack login: correct attendance, check days against actual attendance, manage time off and access, and see statistics on office occupancy and how many desks are really needed.

Go · Slack Socket Mode (no public endpoint needed) · SQLite · one container · no paid services.

**Source code and full documentation:** [github.com/jmatthiesen81/office-attendance-bot](https://github.com/jmatthiesen81/office-attendance-bot)

## Tags

| Tag            | Content                                                                      |
| -------------- | ---------------------------------------------------------------------------- |
| `1`            | Recommended. Latest 1.x release: fixes and new features, no breaking changes |
| `1.4`          | Latest patch release of a minor version                                      |
| `1.4.0`        | A fixed release                                                              |
| `latest`       | Latest release                                                               |
| `edge`         | Latest untested state of the main branch, for test servers only              |
| `sha-<commit>` | A specific commit of the main branch                                         |

All images are multi-arch (`linux/amd64`, `linux/arm64`) and include an SBOM and build provenance. The same images are published as `ghcr.io/jmatthiesen81/office-attendance-bot`.

## Quick start with Docker Compose

1. **Create the Slack app** following the [step-by-step guide](https://github.com/jmatthiesen81/office-attendance-bot/blob/canon/docs/en/slack-app-setup.md) (about 10 minutes).
2. **Get the configuration files** from the repository: [`compose.yaml`](https://github.com/jmatthiesen81/office-attendance-bot/blob/canon/compose.yaml), [`.env`](https://github.com/jmatthiesen81/office-attendance-bot/blob/canon/.env) (shared defaults) and [`.env.local.example`](https://github.com/jmatthiesen81/office-attendance-bot/blob/canon/.env.local.example). Copy the latter to `.env.local` and fill in tokens, channel and participants. To use this image instead of ghcr.io, set `image: netinventors/office-attendance-bot:1` in `compose.yaml`.
3. **Start:**

   ```bash
   mkdir -p volumes/officebot && chmod 700 volumes/officebot
   docker compose up -d
   docker compose logs -f officebot
   ```

## Plain `docker run`

```bash
mkdir -p data && chmod 700 data
docker run -d --name officebot --restart unless-stopped \
  --user "$(id -u):$(id -g)" --read-only --tmpfs /tmp \
  --cap-drop ALL --security-opt no-new-privileges:true \
  -v "$PWD/data:/data" \
  -e SLACK_BOT_TOKEN=xoxb-... \
  -e SLACK_APP_TOKEN=xapp-... \
  -e SLACK_SUMMARY_CHANNEL_ID=C123456 \
  -e SLACK_USER_IDS=U123,U456 \
  netinventors/office-attendance-bot:1
```

To try it without Slack, start it with `-e DRY_RUN=true -e SLACK_SUMMARY_CHANNEL_ID=C0 -e SLACK_USER_IDS=U1` instead of the tokens: all messages go to the log.

## Configuration

All settings are environment variables, validated at startup. The most important ones:

| Variable                                       | Default              | Meaning                                                        |
| ---------------------------------------------- | -------------------- | -------------------------------------------------------------- |
| `SLACK_BOT_TOKEN` / `SLACK_APP_TOKEN`          | –                    | Bot token `xoxb-…` and app-level token `xapp-…` (required)     |
| `SLACK_SUMMARY_CHANNEL_ID`                     | –                    | Results channel (required, the bot must be a member)           |
| `SLACK_PARTICIPANTS_CHANNEL_ID`                | –                    | Target group: all members of this channel, or …                |
| `SLACK_USER_IDS`                               | –                    | … an explicit, comma-separated list of user IDs                |
| `POLL_WEEKDAY` / `POLL_TIME`                   | `MONDAY` / `07:00`   | When the weekly poll is sent                                   |
| `POLL_TIMEZONE`                                | `Europe/Berlin`      | Time zone for all times                                        |
| `POLL_DEADLINE_WEEKDAY` / `POLL_DEADLINE_TIME` | `FRIDAY` / `08:00`   | Deadline within the polled week                                |
| `REMINDER_ENABLED`                             | `true`               | Reminders for people who have not answered                     |
| `BOT_LANGUAGE`                                 | `en`                 | Language of the Slack messages                                 |
| `DATABASE_PATH`                                | `/data/officebot.db` | SQLite database                                                |
| `DRY_RUN`                                      | `false`              | `true` = send nothing to Slack, only log                       |

All options: [Configuration](https://github.com/jmatthiesen81/office-attendance-bot/blob/canon/docs/en/README.md#configuration). The web interface and statistics: [Web interface](https://github.com/jmatthiesen81/office-attendance-bot/blob/canon/docs/en/web-interface.md).

## Data and container

- All data is in `/data` (SQLite with WAL). Mount a host directory there; the image declares no `VOLUME`.
- Runtime image `distroless/static:nonroot` (about 15 MB). It runs as any non-root user and works with a read-only root file system.
- Built-in health check (`officebot healthcheck`). `SIGTERM` finishes saves and jobs in progress before exiting.
- The optional web interface listens on `WEB_LISTEN_ADDR` (e.g. `:8080`) and belongs behind a reverse proxy with TLS.

## Common commands

```bash
docker exec officebot /officebot status       # polls, answers, delivery state
docker exec officebot /officebot start-week   # start this week's poll now
docker exec officebot /officebot refresh      # re-render DMs and summary, e.g. after an update
docker exec officebot /officebot version
```

All commands: [CLI commands](https://github.com/jmatthiesen81/office-attendance-bot/blob/canon/docs/en/README.md#cli-commands).

## License

[MPL-2.0](https://github.com/jmatthiesen81/office-attendance-bot/blob/canon/LICENSE)
