---
name: reply-to-customer
description: "Reply to a WhatsApp customer from Wabot: check the 24-hour window, send a free-text reply or an approved template, wait for the answer and tag the contact. Use when the user asks to reply, answer, follow up with or message a specific customer on WhatsApp."
---

# Reply to a WhatsApp customer

Every send is a real WhatsApp message. It goes out at once and cannot be unsent. Always show the user the recipient and the exact text, and get a clear yes, before calling a send tool.

## 1. Find the customer and the window

- `find_contact` by phone, or `search_contacts` by name, gives the `contactId`.
- `get_messages` returns the history plus `lastCustomerMessageTime` and `lastCustomerWhatsappPhoneId`.
- The 24-hour customer-care window is open when the customer's last message is less than 24 hours old. The window is **per business number**: reply from the number the customer last wrote to (`lastCustomerWhatsappPhoneId`).

## 2. Choose the kind of message

| Window | Use | Tool |
| --- | --- | --- |
| Open | A normal free-text reply | `send_session_message` |
| Closed | An approved template | `send_template_message` |

When the window is closed, free text is refused by WhatsApp. Call `list_templates`, pick an approved template that fits, read it with `get_template`, and pass one value per placeholder in `variables`, keyed by the placeholder: for "Dear {{1}}", `{"1": "Anita"}`. If no approved template fits, say so; a new template has to be approved by Meta before it can be sent.

## 3. Draft, confirm, send

1. Draft the reply in the customer's language and the business's tone. Keep it short; answer the question that was asked.
2. Show the user: who it goes to, which business number it goes from, and the exact text. Wait for a yes.
3. Send. Give the customer as `receipentPhone` (the phone number) or `contactId`. A contact with a WhatsApp username and no phone number needs `contactId`.
4. If the user wants to know the answer, `wait_for_reply` waits up to 30 seconds. For a longer watch, `subscribe_replies` tells this session when the customer writes back.

## 4. Tag the contact

After the reply, offer to tag the contact so the team can find them again: for example `hot lead`, `quote sent`, `call back`. `tag_contacts` with `contact_ids` adds a tag and creates it if it is new. `list_tags` shows the tags already in use; reuse them before inventing a new one.

## Things to know

- When a team member replies to a customer by hand, Wabot pauses the AI agent for that contact. If the account uses an AI agent, tell the user this after a manual reply so they can turn it back on in the Wabot inbox when they step away.
- If a send fails, report the reason the tool gives in plain words. Do not retry the same message repeatedly.
- Only message people who agreed to hear from the business on WhatsApp.
