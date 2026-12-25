---
name: launch-campaign
description: "Draft and send a WhatsApp campaign (broadcast) from Wabot on an approved template, now or scheduled. Use when the user wants to send a bulk WhatsApp message, broadcast an offer or announcement, schedule a campaign, or message everyone with a tag."
---

# Draft and launch a WhatsApp campaign

A campaign sends one approved template to many contacts. Launching sends real WhatsApp messages, Meta charges the account for them, and they cannot be called back. Nothing is launched without the user's explicit confirmation in this conversation.

## 1. Check the account is ready

`get_setup_status` shows whether a WhatsApp number is connected and whether templates and contacts exist. If no number is connected, `connect_whatsapp_number` returns a link for the user to connect one.

## 2. Choose an approved template

- `list_templates` shows the templates and their status. Only an **approved** template can be used.
- `get_template` shows the body, its variables, and whether it has a media header or a link button.
- If no approved template fits, a new one has to be created with `create_template` and approved by Meta first. Approval usually takes minutes but can take longer; check with `get_template_status`. Do not promise a send time before approval.

## 3. Choose the audience

The audience is a tag, a list of `contact_ids`, or both. If the user has not got a tag yet, use the `build-audience` skill. Confirm the count with `list_tags` or `search_contacts`.

## 4. Create the draft

`create_campaign_draft` creates a **draft**. Nothing is sent.

- `name`: a clear name the user will recognise later.
- `template_name`: the approved template.
- `tag` and/or `contact_ids`: the audience.
- `body_values`: one value per variable in the template body, in order: each contact's own name, their number, or fixed text such as `"20%"`. The tool's description gives the exact placeholder for the name and for the number.
- `name_fallback`: what to use for the name placeholder when a contact has no name, for example `"there"`. Always set it when the body uses the name.
- `media_url`: a public, secure link, needed when the template has an image, video or document header.
- `button_link`: a public, secure link for the template's link button; leave out to use the template's own link.
- `whatsappPhoneId`: the number to send from when the account has several (`list_channels`).

The answer says `ready_to_launch`, or lists what is `still_needed`. If something is still needed, make a new draft with it filled in.

## 5. Confirm with the user

Before launching, show the user all of this and wait for a clear yes:

- the template name and the message as one recipient will see it, with the values filled in
- the number of recipients
- the number it is sent from
- when: now, or the date, time and time zone
- that Meta bills each message to the account and that sent messages cannot be recalled

## 6. Launch or schedule

`launch_campaign` with the `campaign_id` and `expected_recipients` set to the number the user confirmed. If the real audience differs from that number, the launch is refused; re-check the audience and confirm again.

To schedule, pass `send_at` with a time zone, such as `2026-12-01T10:00:00+05:30`. It must be at least 10 minutes and at most 30 days ahead.

The user can also review and launch the draft themselves in Wabot; the draft answer includes the link.

## Good practice to suggest

- Send to a small tagged test group (the user's own team) before the full audience.
- Marketing templates are for offers and news; utility templates are for updates about something the customer already did. Do not put an offer in a utility template.
- Avoid sending the same audience several campaigns in a few days; people block numbers that message too often, which lowers the number's quality rating.
