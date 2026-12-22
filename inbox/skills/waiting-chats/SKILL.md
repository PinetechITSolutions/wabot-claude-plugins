---
name: waiting-chats
description: "Find the WhatsApp conversations in Wabot that are waiting for a reply and summarise what each customer wants. Use when the user asks who is waiting, what needs a reply, to catch up on their WhatsApp inbox, or what a customer said."
---

# Find the WhatsApp chats that need a reply

The conversations belong to the signed-in Wabot workspace. If the login has more than one workspace, check `list_workspaces` and confirm which one the user means before reading chats (`select_workspace` switches).

## Steps

1. Call `list_recent_chats`. It returns the most recent conversations, each with the contact, the last activity and the business number (`whatsappPhoneId`) the last message went through. Use `page` and `pageSize` for more.
2. A chat is **waiting** when `last_sender` is `customer`: the last message came from the customer and nobody has answered it. Chats whose last message came from the business are not waiting. One page holds up to 50 chats; read further pages when the user wants the whole inbox.
3. For each waiting chat the user cares about, call `get_messages` with the `contactId` (or `phone`) and read the latest customer messages. Use `since` to read only what is new.
4. From `lastCustomerMessageTime`, work out whether the 24-hour reply window is still open and when it closes.

## How to present it

Give a short list, longest wait first. One line per customer:

- who (name, or the number when there is no name)
- how long they have waited
- what they want, in a few words
- whether the 24-hour window is open, and until when

Do not paste long raw chat histories. Quote a customer's own words only where the wording matters.

Then offer the next step: draft replies for the waiting chats (see the `reply-to-customer` skill).

## Details that matter

- A contact who hides their number behind a WhatsApp username has no phone number but a `whatsapp_user_id`. Refer to them by name and use `contactId` for every later call.
- An account can have several WhatsApp numbers. Say which business number each chat is on when the account has more than one (`list_channels` names them).
- Message content is the customer's personal data. Read only the chats the user asked about, and do not infer sensitive facts about customers.
