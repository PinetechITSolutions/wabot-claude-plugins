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

Read-only tools run without a confirmation. In Claude's Manual mode, Claude asks before a tool that sends a message or changes data; in Auto mode it may not (see below). The skills tell Claude to show you the recipient and the exact text first. A sent WhatsApp message cannot be unsent.

## What the Wabot connector can do in your name

This plugin uses the Wabot connector, and the connector gives Claude every Wabot tool, not only the ones this plugin's skills use. In plain words, Claude can:

- **Send**: send WhatsApp template messages, free-text replies and WhatsApp Flow forms to your customers, and launch or schedule campaigns that send a template to many contacts. Sent messages cannot be unsent, and Meta may charge your account for them.
- **Publish**: create and update message templates, which are submitted to Meta for review, and create and publish WhatsApp Flows.
- **Create and change**: create, import and tag contacts; create campaign drafts; create, change and switch on or off workflows that reply to customers automatically; create and change AI agents, switch AI replies on or off for a number, and add knowledge the AI answers from.
- **Delete**: remove AI knowledge entries, and delete a draft WhatsApp Flow or deprecate a published one. It cannot delete contacts, conversations, templates or your account.
- **Change access**: for agency logins, add a client account and create a connect link that lets a client connect their own WhatsApp number; switch the session between the workspaces your login may use. It cannot add team members, change sign-in details or change permissions.
- **Pay**: nothing. Claude cannot make payments, add wallet credit or change your plan. It can only give you a link to the Wabot billing page.

Reading tools (contacts, conversations, templates, campaign results, team reports) run without a confirmation. Whether Claude asks before a tool that sends messages or changes your Wabot data depends on Claude's permission mode: in Manual mode, Claude asks you first; in Auto mode, a connector tool can run without a prompt. We recommend Manual mode, or setting the sending tools to "Always ask" in the connector's tool settings (that setting isn't shown on every account).

## Add it to Claude

Open the Claude directory, find "WhatsApp Inbox by Wabot", add it, and sign in to Wabot when Claude asks. It works in claude.ai, Claude Desktop, Cowork and Claude Code. The full guide is in the [Wabot documentation](https://docs.wabot.shop/integrations/claude).

## Sign in

The first time Claude uses a Wabot tool, a Wabot sign-in page opens on `api.wabot.shop`. Sign in with your Wabot account, pick the workspace Claude may use, and approve. Claude gets access to that workspace only, and your Wabot login details are never shared with Claude or Anthropic. You can disconnect at any time in Claude.

## Works with the other Wabot plugins

All Wabot plugins use the same connector, so adding more than one gives Claude one set of Wabot tools, not several copies. See also WhatsApp Campaigns by Wabot and WhatsApp AI Agent by Wabot in this repository, and the main [Wabot plugin](https://github.com/PinetechITSolutions/wabot-claude-plugin).

## Data handling and privacy

- The plugin contains no code that runs on your machine. It declares one remote MCP server, `https://api.wabot.shop/mcp`, operated by Pinetech IT Solutions, and three skills written in plain Markdown.
- Claude sends tool calls to that server: the arguments you ask for (phone numbers, message text, tag names, dates) together with the access you approved for your Wabot workspace. The server answers with data from your own Wabot account. Nothing is sent anywhere else.
- Wabot stores messages, contacts and tags as part of your account, as described in the [Wabot privacy policy](https://wabot.shop/privacy-policy-2/). WhatsApp delivery is performed by Meta's WhatsApp Cloud API.
- Wabot keeps an audit log of tool calls (tool name, account, time) for security. It does not store your Claude conversation.
- Terms: [https://wabot.shop/terms-conditions/](https://wabot.shop/terms-conditions/).

## Privacy Policy

This plugin is governed by the Wabot privacy policy at [https://wabot.shop/privacy-policy-2/](https://wabot.shop/privacy-policy-2/). Data collected: the tool arguments you ask Claude to send and the results returned from your Wabot account. Use and storage: processed by the Wabot API to perform the requested action; messages, contacts and tags are stored in your Wabot account. Third-party sharing: WhatsApp messages are delivered through Meta's WhatsApp Cloud API; no other third parties receive data. Retention: as set by your Wabot account and plan; Claude's access to your workspace lasts one hour at a time and is renewed for up to 60 days, or until you disconnect. Contact: hello@wabot.shop.

## Support

Email [hello@wabot.shop](mailto:hello@wabot.shop) or read the [Wabot help center](https://docs.wabot.shop). Issues with this plugin can be opened in this repository.

## License

MIT. See [LICENSE](./LICENSE).
