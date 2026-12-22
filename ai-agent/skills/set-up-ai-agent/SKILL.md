---
name: set-up-ai-agent
description: "Set up an AI agent in Wabot that answers customers on a WhatsApp Business number: identity, instructions, tone, Test mode and going live. Use when the user wants a WhatsApp chatbot or AI auto-reply, wants to create or change an AI agent, or wants the AI to answer in a certain way or language."
---

# Set up a WhatsApp AI agent

An AI agent answers customers on one WhatsApp number. It replies only while AI replies are switched on for that number, and it answers general questions from the knowledge the business has added (see the `teach-ai-agent` skill).

## 1. Look before changing anything

Call `get_ai_setup`. For each WhatsApp number it shows whether AI replies are on, the number's identity and reply language, its agents, how many knowledge entries exist, the AI credit left, and `blockers`: what still stops the AI from answering. If the account has no connected number, `connect_whatsapp_number` returns a link for the user.

If the account has several numbers, ask which one the agent is for and pass its `whatsappPhoneId` in every call.

## 2. Ask the user what the agent should do

Get these before writing anything. Do not invent facts about the business.

- What the business does and who writes to it
- What the agent may answer, and what it must not (prices, discounts, medical or legal advice, refunds)
- When to hand over to a person, and what to tell the customer then
- The name customers should see and the tone

## 3. Set the number's identity

`set_ai_replies` sets what the AI always knows about the business on that number:

- `company_name`, `agent_name`, `role` (for example "customer support"), `tone`
- `business_details`: short fixed facts such as opening hours, address and services, up to 4,000 characters
- `language`: a language name such as "Portuguese" to always reply in it. Leave it empty and the AI answers in the customer's own language, which suits most businesses.

Leave `ai_replies` unchanged at this step; switch it on last.

## 4. Create the agent

`create_ai_bot` fields:

- `name`: the name customers may see.
- `department`: one of Customer Support, Onboarding, Feedback Management, Marketing, Sales.
- `behaviour`: one of Professional, Friendly, Empathetic, Efficient and Results-Oriented, Analytical.
- `instructions`: what the agent does and how, up to 6,000 characters.
- `mode`: `Test` or `Live`. **Start in Test** with `test_phones` set to the user's own number (with country code). A Test agent answers only those numbers.
- `fallback_message`: what the customer gets when the agent cannot answer, for example "A colleague will reply shortly."

By default the new agent becomes the number's answering agent.

### Writing good instructions

Write them as plain rules, in this order:

1. Who the agent is and which business it speaks for.
2. What it helps with.
3. What it must never do or promise. Be specific: "Never quote a price that is not in the knowledge."
4. When to hand over, and the exact sentence to use.
5. Style: short WhatsApp-length replies, one question at a time, the customer's language.

Show the instructions to the user and get agreement before creating the agent.

## 5. Test, then go live

1. Turn AI replies on for the number: `set_ai_replies` with `ai_replies: true`. Tell the user this switches the AI on for that number.
2. Ask the user to message the business number from a test phone and try real questions, including ones the agent should refuse.
3. Adjust with `update_ai_bot` (only the fields given change) or add knowledge.
4. When the user is happy, `update_ai_bot` with `mode: "Live"`. From then on the agent answers every customer on that number. Confirm with the user before this step.

## Things to tell the user

- AI replies use AI credit from the account's wallet unless the account uses its own AI key. Every answer from these tools includes `ai_credit` with the replies left; when it runs out the AI sends customers nothing. `get_billing_link` returns a link to add credit. Report what `ai_credit` says; do not quote prices from memory.
- Workflows that match a customer's message answer first; the AI answers the rest.
- When a team member replies to a customer by hand, the AI pauses for that contact until someone turns it back on in the Wabot inbox.
