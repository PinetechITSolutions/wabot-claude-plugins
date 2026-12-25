---
name: ai-agent-not-replying
description: "Work out why a Wabot AI agent is not answering WhatsApp customers, or answers \"I don't have information\", and fix it. Use when the user says the AI, bot or chatbot is not replying, stopped replying, replies only to some people, or gives empty or fallback answers."
---

# Why is the AI agent not replying?

Start with `get_ai_setup`. Its `blockers` list names what stops the AI on each number, and `ai_credit` shows the replies left. Most cases are answered there. Then go through the checks in order and stop at the first one that explains it.

## Checks, in order

1. **AI replies are off for the number.** `get_ai_setup` shows the switch per number. Turn on with `set_ai_replies` and `ai_replies: true`, after the user agrees.

2. **No AI credit.** When `ai_credit` shows less than one reply left, the AI sends customers nothing. `get_billing_link` returns a sign-in link to add credit or see plans. Accounts that use their own AI key are not affected. This is the most common cause of an agent that worked and then went quiet.

3. **The agent is in Test mode.** A Test agent answers only its `test_phones`. `list_ai_bots` shows each agent's mode. If the user wants everyone answered, `update_ai_bot` with `mode: "Live"`, after they confirm.

4. **The agent is disabled, or no agent is the default.** `list_ai_bots` shows `enabled` and `default`. Enable it or make it the default with `update_ai_bot`.

5. **A person replied in that chat.** When a team member answers a customer by hand, in the Wabot inbox or in the WhatsApp Business app, the AI pauses for that contact and does not switch itself back on. This explains "the AI answers new customers but not this one". The user turns AI back on for the contact in the Wabot inbox.

6. **A workflow answered instead.** Workflows that match the customer's message reply first, and the AI stays out of it. `list_workflows` shows the active ones. If the customer got a template or a fixed reply, this is why.

7. **The message came to another number.** Each WhatsApp number has its own switch, agent and knowledge. Check the number the customer actually wrote to with `get_messages`.

## The agent replies, but badly

- **"I don't have information on that topic" or the fallback message**: the knowledge does not cover the question. Check with `list_ai_knowledge` and add an entry (see the `teach-ai-agent` skill). Website pages only count once they are indexed.
- **Wrong or outdated facts**: two entries disagree. Remove the old one.
- **Wrong language**: `set_ai_replies` with `language` empty makes the AI answer in the customer's own language; a language name fixes it to one.
- **Too long, wrong tone, promises it should not make**: change `instructions` or `behaviour` with `update_ai_bot`.

## Test after the fix

Ask the user to send a message from a phone that is not a team member's own chat with a manual reply in it, then read the result with `get_messages`. Report what the customer would have seen.

## If nothing explains it

Say plainly what was checked and that it all looks right, and point the user to Wabot support with the customer's number and the time of the unanswered message. The user reaches support from **Help** in the Wabot menu, and the contact details are also in this plugin's README. Do not guess at a cause.
