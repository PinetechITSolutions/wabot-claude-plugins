---
name: campaign-results
description: "Read and explain the results of WhatsApp campaigns sent from Wabot: sent, delivered, read, replies and failures. Use when the user asks how a campaign did, for a campaign report, which campaign worked best, or why messages failed."
---

# Read campaign results

## Tools

- `list_campaigns` lists campaigns, newest first, with status, template, audience size and sent count (`limit` up to 50).
- `get_campaign_results` gives one campaign's numbers: `audience`, `sent`, `delivered`, `read`, `read_rate_pct`, `replies` and `failed`, plus a link to the campaign report in Wabot.

`replies` counts messages from the campaign's recipients within 48 hours of the send. Treat it as a good signal of response, not an exact count of replies to that campaign: a recipient who wrote for another reason in that time is counted too.

## How to report one campaign

1. One sentence: what was sent, to how many, and when.
2. The funnel as counts and percentages of sent: delivered, read, replied, failed.
3. What stands out, in plain words.
4. One or two next steps the numbers support.

## How to read the numbers

- **Delivered well below sent**: numbers that are wrong, not on WhatsApp, or have blocked the business. Suggest cleaning the list.
- **Many failed**: open the campaign report link for the failure reasons. Common causes are invalid numbers, a paused or rejected template, and the number's messaging limit being reached for the day.
- **Delivered but few read**: read counts only include people who have read receipts switched on, so the true figure is higher. Compare with the account's other campaigns, not with an outside benchmark.
- **Read but few replies**: the message may not ask for anything. A clear question or a reply button gets more answers.
- **Sent is 0 on a recent campaign**: it may be scheduled or still sending; check the status.

## Comparing campaigns

For "which campaign worked best", call `get_campaign_results` for each campaign in the period and show a small table: name, date, template, sent, read rate, replies. Compare like with like: the same kind of audience and the same kind of message.

Do not quote industry-average rates. Use only this account's own numbers.

## Follow up

- To continue the conversation with people who answered, read the chats with `list_recent_chats` and `get_messages`.
- To message the same audience again, reuse its tag in a new draft (see the `launch-campaign` skill), and leave a few days between sends.
- Agencies with client accounts can see every client's latest campaigns in one answer with `list_client_campaigns`.
