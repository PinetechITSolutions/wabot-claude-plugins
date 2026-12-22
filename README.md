# Wabot plugins for Claude

Plugins that let Claude do WhatsApp Business work on your [Wabot](https://wabot.shop) account. Each plugin is a set of skills for one job; all of them use the same Wabot connector at `https://api.wabot.shop/mcp`, so installing several gives Claude one set of Wabot tools.

| Plugin | Folder | For |
| --- | --- | --- |
| WhatsApp Inbox by Wabot | [`inbox`](./inbox) | Finding the chats that need a reply, answering them, tagging contacts, team response times |
| WhatsApp Campaigns by Wabot | [`campaigns`](./campaigns) | Building an audience, drafting and launching campaigns, reading results |
| WhatsApp AI Agent by Wabot | [`ai-agent`](./ai-agent) | Setting up, teaching, testing and troubleshooting an AI agent that answers customers |

The main Wabot plugin, with templates, sending and contacts, lives at [PinetechITSolutions/wabot-claude-plugin](https://github.com/PinetechITSolutions/wabot-claude-plugin).

## Install in Claude Code

```
claude plugin marketplace add PinetechITSolutions/wabot-claude-plugins
claude plugin install wabot-whatsapp-inbox@pinetech-wabot-plugins
claude plugin install wabot-whatsapp-campaigns@pinetech-wabot-plugins
claude plugin install wabot-whatsapp-ai-agent@pinetech-wabot-plugins
```

Then run `/mcp` and sign in to Wabot. You need a Wabot account with a connected WhatsApp Business number.

## About

Wabot is a WhatsApp Business Platform tool by Pinetech IT Solutions. It is an independent product and is not affiliated with or endorsed by WhatsApp or Meta. The plugins contain no code that runs on your machine: each declares the remote Wabot MCP server and skills written in plain Markdown.

Privacy policy: [https://wabot.shop/privacy-policy-2/](https://wabot.shop/privacy-policy-2/). Terms: [https://wabot.shop/terms-conditions/](https://wabot.shop/terms-conditions/). Support: [hello@wabot.shop](mailto:hello@wabot.shop).

## License

MIT. See [LICENSE](./LICENSE).
