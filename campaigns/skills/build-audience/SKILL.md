---
name: build-audience
description: "Build the audience for a WhatsApp campaign in Wabot: find contacts with filters, tag them in bulk, or import a list. Use when the user wants to choose who gets a campaign, segment or tag contacts, find inactive or new contacts, or import contacts for a broadcast."
---

# Build a campaign audience

In Wabot a campaign picks its audience by **tag** (or by a list of contact ids). So building an audience means: find the right contacts, then give them one tag.

Only include people who agreed to hear from the business on WhatsApp. If the user is unsure a list has consent, say that messaging people who did not opt in gets numbers reported and lowers the number's quality rating.

## 1. See what exists

- `list_tags` lists every tag with how many contacts carry it. An existing tag may already be the audience.
- `search_contacts` counts and lists contacts. It returns `total` and up to 200 contacts per page.

## 2. Filter

`search_contacts` and `tag_contacts` share these filters:

| Filter | Meaning |
| --- | --- |
| `search` | Name, phone or email contains this text |
| `tag` | Carries this tag |
| `country_code` | Phone country code, such as `91` or `+55` |
| `never_messaged` | No messages at all with this contact |
| `no_messages_since` | No message sent or received since this date (`YYYY-MM-DD`) |
| `created_after`, `created_before` | When the contact was added (`YYYY-MM-DD`) |

Typical audiences:

- **New this month**: `created_after` the first of the month.
- **Gone quiet**: `no_messages_since` a date 60 or 90 days back.
- **Never contacted**: `never_messaged: true`.
- **One country**: `country_code`. Numbers saved without a country code will not match; say so if the count looks low.

Run `search_contacts` with `limit: 1` first to get `total`, and tell the user the count before tagging.

## 3. Tag in one call

Do not page through contacts to tag them. Pass the same filters to `tag_contacts` as `match`. For example, the tag `winback-march` with `no_messages_since` 2026-01-01 in `match` tags everyone with no messages since that day.

One call tags up to 20,000 matching contacts and creates the tag if it is new. If more match, narrow with `created_after` / `created_before` and tag in parts. `match` with `all` set to true tags every contact; confirm with the user before using it.

Use a clear, dated tag name for a one-off audience (`diwali-offer-2026`) so it is easy to find and does not mix with standing tags such as `customer`.

## 4. Import a list

`import_contacts` takes up to 200 contacts per call as `[{name, phone, email, tags}]`. Phones need the country code. Existing numbers are updated (missing name or email filled in, tags added) and new ones created; the answer reports `created`, `updated` and `skipped`. For a longer list, import in batches of 200 and give every batch the same tag.

## 5. Hand over

Report the tag name and the final count (`list_tags`, or the `contacts_with_tag` in the tagging answer). That tag is what the `launch-campaign` skill needs.
