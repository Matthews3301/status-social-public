---
name: status-social-plans
description: >-
  Create a shareable event invite with Status Social, check who has replied,
  and edit its details. Use when the user is planning a get-together with other
  people and wants a link to send round. Confirm with the user before creating
  or editing an invite.
---

# Status Social plans

Status Social makes an invite page for a dinner, birthday, night out, trip or society social. Guests RSVP from a link in their browser, with no app or sign-up. The MCP server is `https://status-social.com/mcp`: no account or API key.

## Before you create or edit

Creating an invite and editing one are writes. Guests see an edit straight away. Before either call, tell the user what you will send (title, and any date, time, place, details or theme) and wait for them to agree. Do not invent a date, time or place: leave out what the user has not said.

## Create

`status_create_event` with a `title`, plus any `date`, `time`, `timeZone`, `location`, `details`, `theme` or `hostName` the user gave. Only `title` is required.

The result has:

- `claimUrl`: private to the user. Opening it and signing in with a phone number makes them the host. Until then the invite is a draft and guests cannot join.
- `inviteUrl`: the link for guests. It works once the invite is claimed.
- `eventUrl`: where the host manages the event.
- `eventId` and `editKey`: for the two calls below. The `editKey` is a credential for this one event and works for 7 days.

Give the user `claimUrl` and `inviteUrl`, and say that guests can join only after they open the claim link and sign in. Keep `eventId` and `editKey` for later calls in this conversation. Do not show the `editKey` or post it anywhere. Drafts that are never claimed expire after 7 days.

## Check replies

`status_get_event` with the `eventId` and `editKey`. Report each guest's reply: coming (`confirmed`), `maybe`, not coming (`pass`) or not yet replied (`pending`), and whether the user has claimed the invite. Read-only.

## Edit

After the user agrees to the change, `status_update_event` with the `eventId`, `editKey` and only the fields to change: `title`, `details`, `location`, `date`, `time`, `timeZone` or `theme`. The invite link stays the same.

## Limits

These tools do not invite or message guests, run date polls, split costs, share photos, take payments, or cancel or delete events. The host does those on the event page after claiming it. Status Social is not a calendar or a ticketing platform. Without the `editKey` from this conversation, you cannot read or edit an invite: send the user to the event page instead.
