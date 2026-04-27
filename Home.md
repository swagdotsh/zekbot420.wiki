
<img width="128" height="128" alt="6ce517a4d6c725cd1b7cb51a4e4a1465" src="https://github.com/user-attachments/assets/9b181455-dc7a-4f1c-907d-ae573f10a8f6" />

# zekbot420 Wiki

Welcome to the **zekbot420** wiki. This is the living documentation for the repository: how to set it up, how to deploy it, and a clear catalog of all bot commands.

---

## Quick Links (start here)

- **Getting Started / Installation** → `Getting-Started`
- **Configuration** → `Configuration`
- **Deploying Slash Commands** → `Slash-Commands`
- [**General Commands**]()
- [**Moderation Guide**](https://github.com/himynameisdon/zekbot420/wiki/Moderation)
- [Last.fm Guide]()
- [**Playing Music**](https://github.com/himynameisdon/zekbot420/wiki/Playing-Music)

---

## Requirements

Before running the bot, make sure you have:

- **Node.js** (LTS recommended)
- **npm**
- A **Discord Bot Token** (from the Discord Developer Portal)
- Any required API keys (if you enable integrations like *last.fm*)

---

## Typical Workflow (high level)

1. Install dependencies
2. Configure environment + bot settings
3. (If applicable) deploy slash commands
4. Run the bot
5. Use `help` (or `/help` if available) to view commands in Discord

This wiki will document the exact commands for each step on the pages listed above.

---

## Commands Overview

Commands are organized by category. Each category will have its own page with:

- Command name + aliases (if any)
- Description
- Permission requirements (if relevant)
- Usage syntax
- Examples
- Notes/edge cases

### Categories

- **Moderation**
  - Ban / Unban
  - Kick
  - Timeout / Untimeout
  - Clear messages
  - Mod log configuration / viewing

- **Utility**
  - Ping
  - Uptime
  - Status
  - Info
  - Help

- **Community / Fun**
  - Polls
  - Avatar tools
  - “Snipe” utilities (message recovery/logging features)
  - Welcome setup / greeting system

- **Last.fm**
  - Link account
  - Now playing
  - Top artists / albums / tracks
  - Plays for an artist/album/track
  - Covers and related lookups

- **Slash Commands**
  - Some commands are also available as `/` commands; these will be documented separately with any differences from prefix commands.

---

## Permissions & Safety Notes

Some commands are **moderation-sensitive** and may require permissions such as:

- Manage Messages
- Kick Members
- Ban Members
- Moderate Members (timeouts, warns, etc.)

The wiki will call out required permissions on each command page, plus any recommended server configuration (roles, channel restrictions, mod log channel setup, etc.).

---

## How to Use This Wiki

If you’re a:

- **Server admin/mod:** start with [**Moderation**](https://github.com/himynameisdon/zekbot420/wiki/Moderation) + **Configuration**
- **Regular user:** start with **General Commands**
- **Developer:** start with **Getting Started** + **Slash Commands** + **Project Structure**

