# BeeBot

A Discord moderation bot with a tiered warning system (yellow/red/black severity levels with configurable expiry). Built with [discord.py](https://github.com/Rapptz/discord.py) and SQLite.

## Features

- **Tiered Warning System** — Yellow (90 day expiry), Red (180 day expiry), Black (permanent)
- **Slash Commands** — `/bb warn`, `/bb mute`, `/bb unmute`, `/bb ban`, `/bb warnings`, `/bb clear`
- **Context Menu Actions** — Right-click a user to Warn, Mute, or Kick (ban)
- **Server-wide Overview** — View all active warnings across the server
- **Evidence Support** — Attach image URLs to warnings
- **DM Notifications** — Warned users receive a private message with details
- **Audit Log** — All moderation actions logged to a database table and a Discord log channel
- **Soft-delete** — Warnings are cleared (not deleted) for full audit trail
- **Tryout Mod Support** — Separate role for mods-in-training with restricted permissions

## Commands

All slash commands are under the `/bb` group.

| Command | Description | Required Role |
|---------|-------------|---------------|
| `/bb warn <user> <channel>` | Issue a warning with severity/reason/evidence | Mod or Tryout |
| `/bb ban <user> <reason> [delete_days]` | Ban a user from the server | Full Mod |
| `/bb mute <user> <duration> <unit> [reason]` | Timeout a user | Mod or Tryout |
| `/bb unmute <user>` | Remove a timeout | Mod or Tryout |
| `/bb warnings [user]` | View warnings (user-specific or server overview) | Mod or Tryout |
| `/bb clear <user> [warning_id]` | Clear a specific warning or all warnings for a user | Mod or Tryout |

### Context Menu Actions

Right-click a user (Apps sub-menu):

| Action | Description | Required Role |
|--------|-------------|---------------|
| Warn User | Multi-step flow: channel → severity → reason/evidence | Mod or Tryout |
| Mute User | Confirmation → duration | Mod or Tryout |
| Kick User | Confirmation → reason (performs a ban) | Mod or Tryout |

## Warning Severity Levels

| Severity | Colour | Expiry | Description |
|----------|--------|--------|-------------|
| Yellow | 🟡 | 90 days | Minor infractions |
| Red | 🔴 | 180 days | Serious infractions |
| Black | ⚫ | Permanent | Severe infractions |
| None | 🟠 | N/A | Log only (no warning issued, no DM) |

## Setup

### Prerequisites

- Python 3.13+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd BeeBot

# Create a bot on the Discord Developer Portal
# Enable Members intent and Privileged Gateway Intents

# Copy the environment template
cp .env.example .env

# Edit .env with your bot token and IDs
# DISCORD_TOKEN=your-bot-token
# LOG_CHANNEL_ID=channel-id-for-mod-log
# MOD_ROLE_ID=role-id-for-full-mods
# TRYOUT_MOD_ROLE_ID=role-id-for-tryout-mods
# GUILD_ID=optional-guild-id-for-dev-sync

# Install dependencies
uv sync
# or: pip install -r requirements.txt

# Run the bot
python main.py
```

### Docker

```bash
docker build -t beebot .
docker run -d \
  --name beebot \
  -e DISCORD_TOKEN=your-token \
  -e LOG_CHANNEL_ID=... \
  -e MOD_ROLE_ID=... \
  -e TRYOUT_MOD_ROLE_ID=... \
  -v beebot_data:/data \
  beebot
```

A pre-built image is available at `ghcr.io/ericsiane/beebot:latest`.

## Configuration

All configuration is via environment variables (see `.env.example`):

| Variable | Required | Description |
|----------|----------|-------------|
| `DISCORD_TOKEN` | Yes | Bot token from Discord Developer Portal |
| `LOG_CHANNEL_ID` | Yes | Channel ID for moderation action logs |
| `MOD_ROLE_ID` | Yes | Role ID for full moderator permissions |
| `TRYOUT_MOD_ROLE_ID` | Yes | Role ID for tryout/trainee moderator permissions |
| `GUILD_ID` | No | Guild ID for instant slash command sync (development) |
| `DB_PATH` | No | Path to SQLite database file (default: `data/Beebot.db`) |

## Database

SQLite database stored at `data/Beebot.db` (configurable via `DB_PATH`).

### `warnings` table

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-increment warning ID |
| `user_id` | INTEGER | Discord user ID |
| `moderator_id` | INTEGER | Discord moderator user ID |
| `guild_id` | INTEGER | Discord server ID |
| `reason` | TEXT | Warning reason |
| `severity` | TEXT | `yellow`, `red`, or `black` |
| `created_at` | TEXT | ISO 8601 timestamp |
| `expires_at` | TEXT | ISO 8601 timestamp (NULL for permanent) |
| `cleared` | INTEGER | `0` = active, `1` = cleared |
| `cleared_by` | INTEGER | Discord user ID who cleared the warning |
| `cleared_at` | TEXT | ISO 8601 timestamp when cleared |

### `actions_log` table

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-increment log ID |
| `action_type` | TEXT | `warn`, `timeout`, `ban`, `unmute`, `clear_warning`, etc. |
| `user_id` | INTEGER | Target Discord user ID |
| `moderator_id` | INTEGER | Acting moderator Discord user ID |
| `guild_id` | INTEGER | Discord server ID |
| `details` | TEXT | JSON-encoded details |
| `created_at` | TEXT | ISO 8601 timestamp |

## Privacy Policy

**Last updated: June 11, 2026**

### What data BeeBot collects

When a moderator uses a moderation command, BeeBot stores the following in a local SQLite database:

- **Discord user IDs** — the target user, the acting moderator, and (when a warning is cleared) the moderator who cleared it
- **Discord server (guild) ID** — to scope records to the correct server
- **Moderator-provided text** — warning reasons and action details entered by your moderators
- **Timestamps** — when actions were taken and when they expire
- **Action type and severity** — e.g. warn/ban/timeout, yellow/red/black

BeeBot does **not** collect or store usernames, display names, profile pictures, message content, voice activity, presence/status data, or any member information beyond the IDs listed above.

### How data is used

Stored data is used solely to:

- Display a user's warning history to moderators (`/bb warnings`)
- Show a server-wide overview of active warnings (`/bb warnings`)
- Notify the warned user via DM with their warning details
- Produce a moderation audit log in your designated log channel

No data is shared with third parties, sold, or used for advertising or analytics.

### Where data is stored

All data is stored locally on the server running BeeBot — either in `data/Beebot.db` on the host machine or in a Docker volume if running via Docker. Data never leaves your infrastructure.

### Data retention and deletion

- Yellow warnings expire after 90 days; red warnings after 180 days; black warnings and `none`-severity log entries are permanent.
- Cleared warnings are soft-deleted (marked cleared, not removed) to preserve the audit trail. A server administrator can request full deletion by running `DELETE FROM warnings WHERE guild_id = <your_guild_id>` directly on the database.
- If you remove BeeBot from your server, existing records remain in the database until manually deleted.

### Privileged intents

BeeBot uses the **Server Members Intent** to receive `discord.Member` objects required for moderation commands. Member data (roles, join dates, usernames) received via this intent is used only in-memory during command execution and is never persisted to the database.

### Contact

For data removal requests or privacy questions, Please Contact `endless.sora` on discord.

## Project Structure

```
BeeBot/
├── main.py                 # Bot entry point
├── database.py             # Async SQLite database layer
├── cogs/
│   ├── __init__.py
│   └── moderation.py       # Moderation commands and UI views
├── Dockerfile              # Multi-stage Docker build
├── pyproject.toml          # Project metadata and dependencies
├── requirements.txt        # Flat dependency list
├── .env.example            # Environment variable template
├── .github/workflows/
│   └── docker-build.yml    # CI: build and push to GHCR
└── data/                   # SQLite database directory
```
