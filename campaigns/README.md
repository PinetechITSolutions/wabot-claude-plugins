# WhatsApp Campaigns by Wabot

Plan, send and measure WhatsApp Business campaigns from Claude. Describe who should get a message and what it should say; Claude builds the audience, drafts the campaign on one of your approved templates, launches or schedules it after you confirm, and reports what happened.

This plugin connects Claude to your [Wabot](https://wabot.shop) account through the Wabot connector at `https://api.wabot.shop/mcp` and adds three skills that teach Claude how WhatsApp campaigns work: audiences built from tags, approved templates and their variables, the confirmation a real send needs, and how to read delivery numbers honestly.

Wabot is a WhatsApp Business Platform tool by Pinetech IT Solutions. It is an independent product and is not affiliated with or endorsed by WhatsApp or Meta. You need a Wabot account with a connected WhatsApp Business number and at least one approved template.

## What you can ask

- "How many contacts have not heard from us since January? Tag them `winback`."
- "Import these 150 contacts and tag them `expo-leads`."
- "Draft a campaign with the `festive_offer` template to everyone tagged `customer`, using each person's name."
- "Schedule it for Friday at 10 am India time."
- "How did last week's campaigns do? Which one got the most replies?"

## Skills

| Skill | What it does |
| --- | --- |
| `build-audience` | Finds contacts by tag, country code, date added or last message, tags up to 20,000 in one call, and imports lists |
| `launch-campaign` | Picks an approved template, fills its variables, creates a draft, shows you exactly what will be sent to how many people, and launches or schedules after your yes |
| `campaign-results` | Reports sent, delivered, read, replies and failures, and explains what the numbers mean |

## Tools it uses

`get_setup_status`, `list_channels`, `list_tags`, `search_contacts`, `tag_contacts`, `import_contacts`, `list_templates`, `get_template`, `create_template`, `get_template_status`, `create_campaign_draft`, `launch_campaign`, `list_campaigns`, `get_campaign_results`, `list_recent_chats`, `get_messages`, `list_client_campaigns`.

## A campaign is a real send

`create_campaign_draft` sends nothing. `launch_campaign` sends real WhatsApp messages to every recipient; Meta charges your account for them and they cannot be recalled. In Claude's Manual mode, Claude asks before running it (in Auto mode it may not; see below). The skill tells Claude to show you the template, the number of recipients and the time first, and Wabot refuses the launch if the audience size is not the one you confirmed.

Message only people who agreed to hear from your business on WhatsApp.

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

Open the Claude directory, find "WhatsApp Campaigns by Wabot", add it, and sign in to Wabot when Claude asks. It works in claude.ai, Claude Desktop, Cowork and Claude Code. The full guide is in the [Wabot documentation](https://docs.wabot.shop/integrations/claude).

## Sign in

The first time Claude uses a Wabot tool, a Wabot sign-in page opens on `api.wabot.shop`. Sign in with your Wabot account, pick the workspace Claude may use, and approve. Claude gets access to that workspace only, and your Wabot login details are never shared with Claude or Anthropic. You can disconnect at any time in Claude.

## Works with the other Wabot plugins

All Wabot plugins use the same connector, so adding more than one gives Claude one set of Wabot tools, not several copies. See also WhatsApp Inbox by Wabot and WhatsApp AI Agent by Wabot in this repository, and the main [Wabot plugin](https://github.com/PinetechITSolutions/wabot-claude-plugin).

## Data handling and privacy

- The plugin contains no code that runs on your machine. It declares one remote MCP server, `https://api.wabot.shop/mcp`, operated by Pinetech IT Solutions, and three skills written in plain Markdown.
- Claude sends tool calls to that server: the arguments you ask for (contact details you import, filters, tag names, template values, send times) together with the access you approved for your Wabot workspace. The server answers with data from your own Wabot account. Nothing is sent anywhere else.
- Wabot stores contacts, tags, templates and campaigns as part of your account, as described in the [Wabot privacy policy](https://wabot.shop/privacy-policy-2/). WhatsApp delivery is performed by Meta's WhatsApp Cloud API.
- Wabot keeps an audit log of tool calls (tool name, account, time) for security. It does not store your Claude conversation.
- Terms: [https://wabot.shop/terms-conditions/](https://wabot.shop/terms-conditions/).

## Privacy Policy

This plugin is governed by the Wabot privacy policy at [https://wabot.shop/privacy-policy-2/](https://wabot.shop/privacy-policy-2/). Data collected: the tool arguments you ask Claude to send and the results returned from your Wabot account. Use and storage: processed by the Wabot API to perform the requested action; contacts, tags, templates and campaigns are stored in your Wabot account. Third-party sharing: WhatsApp messages are delivered through Meta's WhatsApp Cloud API; no other third parties receive data. Retention: as set by your Wabot account and plan; Claude's access to your workspace lasts one hour at a time and is renewed for up to 60 days, or until you disconnect. Contact: hello@wabot.shop.

## Support

Email [hello@wabot.shop](mailto:hello@wabot.shop) or read the [Wabot help center](https://docs.wabot.shop). Issues with this plugin can be opened in this repository.

## License

MIT. See [LICENSE](./LICENSE).
