# Support tickets

## Setup (Manage Server)

```text
,ticketsetup @SupportRole [@MoreRoles] [category ID] [#log-channel]
,ticketpanel [#channel]
```

The bot creates a category and transcript channel if omitted. Post the panel so members can open private tickets with its button. Aliases: `setuptickets`/`tsetup`, `tpanel`.

Slash equivalents: `/ticket setup` with support role, optional second role, category, and log channel; `/ticket panel` with an optional channel.

The bot needs permissions to create/manage ticket channels and channel access, send messages/embeds, and attach transcript files. Support roles determine who can manage tickets.

## Inside a ticket

```text
,ticket add @user
,ticket remove @user
,ticket rename name
,ticket claim
,ticket close [reason]
```

`ticket` has alias `t`. Staff can add/remove participants, rename, and claim tickets. The opener or staff can close a ticket. Closing attempts to save an HTML transcript, posts a summary to the configured log channel, and deletes the ticket channel. Slash equivalents are `/ticket add`, `remove`, `rename`, `claim`, and `close`.

Use `,ticketsetup off` or `/ticket disable` (Manage Server) to disable new tickets. Existing tickets remain until closed. Configuration and ticket records use the configured PostgreSQL database.
