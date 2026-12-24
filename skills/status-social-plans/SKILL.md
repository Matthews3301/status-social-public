---
name: status-social-plans
description: >-
  Make plans with friends in Status Social: start a plan with a free shareable
  invite link, invite guests by link or phone, track RSVPs, run date polls,
  build group trip itineraries, split shared costs, post comments and upload
  photos. Use when the user is organising or attending a get-together, dinner,
  party, birthday, weekend away, trip or society social and wants a link to
  send round. Confirm with the user before any call that writes or notifies
  guests.
---

# Status Social plans

Status Social helps you make plans with friends in one shareable link: a dinner, birthday party, weekend away, group trip or society social. Guests RSVP from the link in their browser on iPhone or Android, with no app to download. In the API and tools, each plan or invite is an "event". The MCP server is `https://status-social.com/mcp`. The user signs in once with their phone number (OAuth 2.1 with PKCE), and the client handles the token. There is no API key. `status_create_event` and `status_create_event_from_text` also work before sign-in: the plan is live at once, and the result adds a private `claimUrl` for the host and an `editKey` for later changes. Share the `claimUrl` with the user so they can claim the plan, and keep the `editKey` private and handy if they want follow-up edits before signing in.

Not for solo calendar reminders, one-to-one work meetings, or selling tickets to public concerts.

## Before you write

Creating, editing and managing an event are writes, and some send SMS, push or in-app notifications to guests straight away: inviting guests, locking a date, adding a cost, posting a comment with `notify`, uploading a photo. Before any such call, tell the user what you will send and wait for them to agree. Do not invent a date, time, place or phone number: leave out what the user has not said.

## Find and read

- `status_list_events`: the upcoming plans and past events the user hosts or has joined (shown under "My diary" in the app), with `eventId`, date, place, whether they are host, and RSVP and guest counts. Read-only.
- `status_get_event` with `eventId`: guests and RSVPs, date poll options and votes, the itinerary, costs and net settlements, recent comments, photos and files, and the guest `inviteUrl`. Read-only.

## Create and edit

`status_create_event` with a `title`, plus any of `date`, `endDate`, `time` (24-hour `HH:mm`), `timeZone` (IANA, default `Europe/London`), `location`, `details`, `info`, `theme`, `allowPlusOnes`, `privateInvites`, or `dateOptions` to start with a date poll. Only `title` is required. `invites` takes phone numbers and sends invites, so only pass it when the user asked.

The result has the `eventId`, the guest `inviteUrl` (ready to share), the `eventUrl` and the full event state. Give the user the `inviteUrl`.

`status_update_event` with the `eventId` and only the fields to change. `delete: true` soft-deletes the event, so ask first. The invite link stays the same.

## Manage an event

Each of these takes an `eventId` and an `action`:

- `status_manage_guests`: `invite` (by phone), `invite_contact`, `list_contacts`, `join` (with an invite link or token), `rsvp` (`confirmed`, `maybe` or `pass`, and `plusOne`), `remove`, `leave`.
- `status_manage_dates`: `add_option`, `remove_option`, `vote`, `unvote`, `choose` (the host locks the date and guests are told), `unchoose`.
- `status_manage_itinerary`: `list`, `add`, `update`, `archive` an itinerary item (place, activity, stay, travel, food or other) on an existing plan, shown on the Itinerary tab.
- `status_manage_costs`: `add`, `remove` (`costId`), `mark_paid`, `revert_paid`. Amounts are in GBP. It returns who owes whom. Shown on the Costs tab.
- `status_manage_comments`: `list`, `post`, `edit`, `delete`. `notify` is `none`, `everyone` or `members`.
- `status_manage_media`: `list`, `add_photo`, `delete_photo`, `add_attachment` (host only), `delete_attachment`.

Report RSVPs in plain words: coming (`confirmed`), `maybe`, not coming (`pass`) or not yet replied (`pending`).

## Support

`status_contact_support` sends a bug report, question or feedback to Status Social support. It works signed in or signed out.

## Limits

Status Social is not a calendar or a ticketing platform. Account deletion is never allowed through OAuth. Errors come back as `{ "ok": false, "error", "code", "retryable" }`; `error` says what to change. If a call returns an authentication error, ask the user to reconnect Status Social and sign in again.
