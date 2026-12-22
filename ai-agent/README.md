# WhatsApp AI Agent by Wabot

Set up an AI agent that answers your WhatsApp Business customers, from a conversation with Claude. Tell Claude what your business does and how you want customers answered; Claude writes the agent's instructions, loads your website or your own text as its knowledge, lets you try it on your own phone first, and switches it on when you say so.

This plugin connects Claude to your [Wabot](https://wabot.shop) account through the Wabot connector at `https://api.wabot.shop/mcp` and adds three skills: setting an agent up properly, teaching it, and finding out why it is not replying.

Wabot is a WhatsApp Business Platform tool by Pinetech IT Solutions. It is an independent product and is not affiliated with or endorsed by WhatsApp or Meta. You need a Wabot account with a connected WhatsApp Business number.

## What you can ask

- "Set up an AI agent for my homestay that answers booking questions and hands over to me for prices."
- "Teach it from my website's FAQ and pricing pages."
- "Add our opening hours and delivery areas to what the AI knows."
- "Put the agent in Test mode so it only answers my phone."
- "The AI told a customer the wrong price. Find out why and fix it."
- "My AI agent stopped replying. What is wrong?"

## Skills

| Skill | What it does |
| --- | --- |
| `set-up-ai-agent` | Sets the business identity and reply language, writes the agent's instructions with you, creates it in Test mode, and takes it Live after you confirm |
| `teach-ai-agent` | Adds typed entries, web pages or a sitemap as knowledge, reviews what the agent knows, and removes outdated entries |
| `ai-agent-not-replying` | Checks the switch, AI credit, Test mode, a paused chat, workflows and knowledge, in order, and fixes what it finds |

## Tools it uses

`get_ai_setup`, `set_ai_replies`, `list_ai_bots`, `create_ai_bot`, `update_ai_bot`, `add_ai_knowledge`, `list_ai_knowledge`, `remove_ai_knowledge`, `list_channels`, `connect_whatsapp_number`, `get_billing_link`, `list_workflows`, `get_messages`.

Read-only tools run without a confirmation. Tools that change the agent, its knowledge or the AI switch ask for confirmation in Claude.

## Good to know

- An agent in **Test** mode answers only the phone numbers you list. In **Live** mode it answers every customer on that number.
- AI replies use AI credit from your Wabot wallet unless your account uses its own AI key. Adding knowledge is free. Claude shows you the replies left whenever it changes the setup.
- Workflows that match a customer's message answer first; the AI answers the rest.
- When a team member replies to a customer by hand, the AI pauses for that contact until you turn it back on in the Wabot inbox.
- The agent may repeat anything in its knowledge to any customer. Keep private details out of it.

## Install

**From the Claude directory.** Find "WhatsApp AI Agent by Wabot", add it, and sign in with your Wabot email and password when Claude asks.

**In Claude Code from this repository.**

```
claude plugin marketplace add PinetechITSolutions/wabot-claude-plugins
claude plugin install wabot-whatsapp-ai-agent@pinetech-wabot-plugins
```

Then run `/mcp` in a Claude Code session and sign in to Wabot.

## Sign in

The first time Claude uses a Wabot tool it opens a Wabot sign-in page on `api.wabot.shop`. Enter the email and password you use at `app.wabot.shop`, pick the workspace Claude may use, and approve. Claude receives a token for that workspace only; your password is never shared with Claude or Anthropic. You can disconnect at any time in Claude's connector settings.

## Works with the other Wabot plugins

All Wabot plugins use the same connector, so installing more than one gives Claude one set of Wabot tools, not several copies. See also WhatsApp Inbox by Wabot and WhatsApp Campaigns by Wabot in this repository, and the main [Wabot plugin](https://github.com/PinetechITSolutions/wabot-claude-plugin).

## Data handling and privacy

- The plugin contains no code that runs on your machine. It declares one remote MCP server, `https://api.wabot.shop/mcp`, operated by Pinetech IT Solutions, and three skills written in plain Markdown.
- Claude sends tool calls to that server: the arguments you ask for (agent instructions, knowledge text, web addresses, phone numbers for Test mode) and the OAuth token for your Wabot workspace. The server answers with data from your own Wabot account. Web addresses you add as knowledge are fetched by Wabot's servers.
- Wabot stores agents and knowledge as part of your account, as described in the [Wabot privacy policy](https://wabot.shop/privacy-policy-2/). To write a reply, the customer's message and the relevant knowledge are processed by the AI model provider configured for your account. WhatsApp delivery is performed by Meta's WhatsApp Cloud API.
- Wabot keeps an audit log of tool calls (tool name, account, time) for security. It does not store your Claude conversation.
- Terms: [https://wabot.shop/terms-conditions/](https://wabot.shop/terms-conditions/).

## Privacy Policy

This plugin is governed by the Wabot privacy policy at [https://wabot.shop/privacy-policy-2/](https://wabot.shop/privacy-policy-2/). Data collected: the tool arguments you ask Claude to send and the results returned from your Wabot account. Use and storage: processed by the Wabot API to perform the requested action; agents and knowledge are stored in your Wabot account. Third-party sharing: WhatsApp messages are delivered through Meta's WhatsApp Cloud API, and AI replies are generated by the AI model provider configured for your account; no other third parties receive data. Retention: as set by your Wabot account and plan; OAuth tokens expire after one hour and refresh tokens after 60 days or when you disconnect. Contact: hello@wabot.shop.

## Support

Email [hello@wabot.shop](mailto:hello@wabot.shop) or read the [Wabot help center](https://docs.wabot.shop). Issues with this plugin can be opened in this repository.

## License

MIT. See [LICENSE](./LICENSE).
