---
name: teach-ai-agent
description: "Add, review and remove the knowledge a Wabot AI agent answers WhatsApp customers from: typed entries, website pages or a sitemap. Use when the user wants to train or teach the AI agent, add FAQs, prices or opening hours, load their website, or fix a wrong or outdated AI answer."
---

# Teach the AI agent

The AI agent answers general questions from the knowledge entries of its WhatsApp number. If something is not in the knowledge or in the number's business details, the agent should not be expected to know it. Adding knowledge is free; it does not use AI credit.

## See what it knows

`list_ai_knowledge` lists the entries of a number, 20 per page: id, title, web page link, source (User Input, Website or Sitemap) and a short preview. `search` finds entries by title or link. Use it before adding, so the same fact is not stored twice.

## Add knowledge

`add_ai_knowledge` takes one of three things:

| What | Fields | Use for |
| --- | --- | --- |
| A typed entry | `title` + `content` (up to 20,000 characters) | Prices, opening hours, policies, FAQs, text from a document |
| Web pages | `urls` (up to 20 public, secure page addresses) | The pricing page, the FAQ page, a services page |
| A sitemap | `sitemap` (its first 50 pages are read) | A whole small website |

Web pages and sitemaps are read in the background. They appear in `list_ai_knowledge` once indexed, so check again after a minute before telling the user they are in.

Pass `whatsappPhoneId` when the account has more than one number.

### What makes a good entry

- **One topic per entry**, with a title a person would search for: "Delivery areas and charges", not "Info 3".
- **Write the answer the way the agent should give it.** Question-and-answer form works well for FAQs.
- **Say the unit, currency and date for every number**: "Room rate: Rs 3,500 per night, valid until 31 March 2027."
- **Split long documents** into entries by topic instead of pasting everything into one.
- **Prefer a typed entry for anything that must be exact**, such as prices and policies. Web pages often carry menus, footers and marketing text that blur the answer.

If the user pastes a document, extract the facts into clean entries and show them the entries before adding.

## Fix a wrong answer

1. Ask what the customer asked and what the agent answered.
2. `list_ai_knowledge` with `search` to find the entry the answer came from. There may be two entries that disagree; an old page and a new typed entry is the usual cause.
3. `remove_ai_knowledge` with the `knowledge_id` of the outdated entry. This cannot be undone, so confirm with the user which entry goes.
4. Add the corrected entry.
5. If the answer was a matter of behaviour, not facts (too long, wrong tone, promised a discount), change the agent's instructions with `update_ai_bot` instead.

## Keep it current

When prices, hours or policies change, remove the old entry and add the new one in the same sitting. Suggest the user reviews the list after each price change and each season.

## Privacy

Do not add customers' personal details, staff phone numbers that are not public, sign-in details or internal notes to the knowledge. The agent may repeat anything in it to any customer.
