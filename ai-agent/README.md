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

Read-only tools run without a confirmation. In Claude's Manual mode, Claude asks before a tool that changes the agent, its knowledge or the AI switch; in Auto mode it may not (see below).

## Good to know

- An agent in **Test** mode answers only the phone numbers you list. In **Live** mode it answers every customer on that number.
- AI replies use AI credit from your Wabot wallet unless your account uses its own AI key. Adding knowledge is free. Claude shows you the replies left whenever it changes the setup.
- Workflows that match a customer's message answer first; the AI answers the rest.
- When a team member replies to a customer by hand, the AI pauses for that contact until you turn it back on in the Wabot inbox.
- The agent may repeat anything in its knowledge to any customer. Keep private details out of it.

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

Open the Claude directory, find "WhatsApp AI Agent by Wabot", add it, and sign in to Wabot when Claude asks. It works in claude.ai, Claude Desktop, Cowork and Claude Code. The full guide is in the [Wabot documentation](https://docs.wabot.shop/integrations/claude).

## Sign in

The first time Claude uses a Wabot tool, a Wabot sign-in page opens on `api.wabot.shop`. Sign in with your Wabot account, pick the workspace Claude may use, and approve. Claude gets access to that workspace only, and your Wabot login details are never shared with Claude or Anthropic. You can disconnect at any time in Claude.

## Works with the other Wabot plugins

All Wabot plugins use the same connector, so adding more than one gives Claude one set of Wabot tools, not several copies. See also WhatsApp Inbox by Wabot and WhatsApp Campaigns by Wabot in this repository, and the main [Wabot plugin](https://github.com/PinetechITSolutions/wabot-claude-plugin).

## Data handling and privacy

- The plugin contains no code that runs on your machine. It declares one remote MCP server, `https://api.wabot.shop/mcp`, operated by Pinetech IT Solutions, and three skills written in plain Markdown.
- Claude sends tool calls to that server: the arguments you ask for (agent instructions, knowledge text, web addresses, phone numbers for Test mode) together with the access you approved for your Wabot workspace. The server answers with data from your own Wabot account. Web addresses you add as knowledge are fetched by Wabot's servers.
- Wabot stores agents and knowledge as part of your account, as described in the [Wabot privacy policy](https://wabot.shop/privacy-policy-2/). To write a reply, the customer's message and the relevant knowledge are processed by the AI model provider configured for your account. WhatsApp delivery is performed by Meta's WhatsApp Cloud API.
- Wabot keeps an audit log of tool calls (tool name, account, time) for security. It does not store your Claude conversation.
- Terms: [https://wabot.shop/terms-conditions/](https://wabot.shop/terms-conditions/).

## Privacy Policy

This plugin is governed by the Wabot privacy policy at [https://wabot.shop/privacy-policy-2/](https://wabot.shop/privacy-policy-2/). Data collected: the tool arguments you ask Claude to send and the results returned from your Wabot account. Use and storage: processed by the Wabot API to perform the requested action; agents and knowledge are stored in your Wabot account. Third-party sharing: WhatsApp messages are delivered through Meta's WhatsApp Cloud API, and AI replies are generated by the AI model provider configured for your account; no other third parties receive data. Retention: as set by your Wabot account and plan; Claude's access to your workspace lasts one hour at a time and is renewed for up to 60 days, or until you disconnect. Contact: hello@wabot.shop.

## Support

Email [hello@wabot.shop](mailto:hello@wabot.shop) or read the [Wabot help center](https://docs.wabot.shop). Issues with this plugin can be opened in this repository.

## License

MIT. See [LICENSE](./LICENSE).
