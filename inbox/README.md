# WhatsApp Inbox by Wabot

Work your WhatsApp Business inbox from Claude. Ask who is waiting for a reply, read what each customer asked, answer them, tag the contact for follow-up, and see how fast your team responds.

This plugin connects Claude to your [Wabot](https://wabot.shop) account through the Wabot connector at `https://api.wabot.shop/mcp` and adds three skills that teach Claude how a WhatsApp inbox works: who counts as waiting, the 24-hour reply window, when an approved template is needed, and how to read response-time reports.

Wabot is a WhatsApp Business Platform tool by Pinetech IT Solutions. It is an independent product and is not affiliated with or endorsed by WhatsApp or Meta. You need a Wabot account with a connected WhatsApp Business number.

## What you can ask

- "Who is waiting for a reply on WhatsApp?"
- "What did the customer from Blue Lagoon Homestay ask this morning?"
- "Draft a reply to Anita about her booking and show it to me before sending."
- "The window is closed for this customer. Which approved template can I send?"
- "Tag everyone I replied to today as `quote sent`."
- "How fast did the team answer last week, and who has chats still waiting?"

## Skills

| Skill | What it does |
| --- | --- |
| `waiting-chats` | Lists the conversations whose last message came from the customer, with how long they have waited and what they want |
| `reply-to-customer` | Checks the 24-hour window, chooses free text or an approved template, shows you the message, sends after your yes, and tags the contact |
| `team-response-report` | Reports first response time, the share answered within 15 minutes, per-member figures and waits inside and outside working hours |

## Tools it uses

`list_recent_chats`, `get_messages`, `find_contact`, `search_contacts`, `send_session_message`, `send_template_message`, `list_templates`, `get_template`, `wait_for_reply`, `subscribe_replies`, `list_tags`, `tag_contacts`, `get_team_performance`, `get_team_waiting_report`, `list_channels`, `list_workspaces`, `select_workspace`.

Read-only tools run without a confirmation. Tools that send a message or change data ask for confirmation in Claude, and the skills tell Claude to show you the recipient and the exact text first. A sent WhatsApp message cannot be unsent.

## Install

**From the Claude directory.** Find "WhatsApp Inbox by Wabot", add it, and sign in with your Wabot email and password when Claude asks.

**In Claude Code from this repository.**

```
claude plugin marketplace add PinetechITSolutions/wabot-claude-plugins
claude plugin install wabot-whatsapp-inbox@pinetech-wabot-plugins
```

Then run `/mcp` in a Claude Code session and sign in to Wabot.

## Sign in

The first time Claude uses a Wabot tool it opens a Wabot sign-in page on `api.wabot.shop`. Enter the email and password you use at `app.wabot.shop`, pick the workspace Claude may use, and approve. Claude receives a token for that workspace only; your password is never shared with Claude or Anthropic. You can disconnect at any time in Claude's connector settings.

## Works with the other Wabot plugins

All Wabot plugins use the same connector, so installing more than one gives Claude one set of Wabot tools, not several copies. See also WhatsApp Campaigns by Wabot and WhatsApp AI Agent by Wabot in this repository, and the main [Wabot plugin](https://github.com/PinetechITSolutions/wabot-claude-plugin).

## Data handling and privacy

- The plugin contains no code that runs on your machine. It declares one remote MCP server, `https://api.wabot.shop/mcp`, operated by Pinetech IT Solutions, and three skills written in plain Markdown.
- Claude sends tool calls to that server: the arguments you ask for (phone numbers, message text, tag names, dates) and the OAuth token for your Wabot workspace. The server answers with data from your own Wabot account. Nothing is sent anywhere else.
- Wabot stores messages, contacts and tags as part of your account, as described in the [Wabot privacy policy](https://wabot.shop/privacy-policy-2/). WhatsApp delivery is performed by Meta's WhatsApp Cloud API.
- Wabot keeps an audit log of tool calls (tool name, account, time) for security. It does not store your Claude conversation.
- Terms: [https://wabot.shop/terms-conditions/](https://wabot.shop/terms-conditions/).

## Privacy Policy

This plugin is governed by the Wabot privacy policy at [https://wabot.shop/privacy-policy-2/](https://wabot.shop/privacy-policy-2/). Data collected: the tool arguments you ask Claude to send and the results returned from your Wabot account. Use and storage: processed by the Wabot API to perform the requested action; messages, contacts and tags are stored in your Wabot account. Third-party sharing: WhatsApp messages are delivered through Meta's WhatsApp Cloud API; no other third parties receive data. Retention: as set by your Wabot account and plan; OAuth tokens expire after one hour and refresh tokens after 60 days or when you disconnect. Contact: hello@wabot.shop.

## Support

Email [hello@wabot.shop](mailto:hello@wabot.shop) or read the [Wabot help center](https://docs.wabot.shop). Issues with this plugin can be opened in this repository.

## License

MIT. See [LICENSE](./LICENSE).
