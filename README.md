# Quantum Metric for Claude Code and Claude

Analyze funnels, errors, friction and session replays in Quantum Metric to find and fix digital experience issues.

## Install

**Claude Code**

```
/plugin marketplace add https://github.com/quantummetric/qm-plugin-claude.git
/plugin install quantum-metric@quantum-metric
```

**Claude desktop and web:** go to Customize › Connectors, select + Add › Add custom connector, and enter `https://api.quantummetric.com/mcp`.

## Configure

The server uses Quantum Metric sign-in (OAuth). Every call runs as you, with your role, permissions, workspace and timezone. No token is created or stored.

| Setting | Value |
|---|---|
| Endpoint | `https://api.quantummetric.com/mcp` |
| Subscription | Chosen when you sign in |

## Skills

- `getting-started`: confirms the subscription, workspace and timezone, and fixes common connection problems
- `data-analysis`: answers funnel, conversion, error and trend questions with verified numbers
- `session-review`: explains what a user experienced in one or more sessions
- `session-reader` (agent): reads one long session and returns only the answer

## Data and end-user notice

**This plugin does not capture any data.** It connects Claude to the Quantum Metric MCP server, which only reads data that your organization's Quantum Metric subscription has already collected. It adds no tracking, recording, or collection of its own, and it can show only what the signed-in user's role and permissions allow.

Data capture is a separate, existing part of the Quantum Metric platform. Your organization deploys Quantum Metric on its own websites and apps, and it controls what is captured, how it is masked, and how visitors are notified. The visitors in those sessions are your organization's customers, and notifying them and collecting consent where the law requires it is handled through that deployment and your organization's privacy notice, not through this plugin.

When the plugin reads session data (`session-review` skill, `session-reader` agent), use it only to investigate a bug, complaint, or pattern. Do not use it to identify, monitor, or profile an individual. The skills report what a session shows and nothing beyond it.

## Support

support@quantummetric.com, or the [Quantum Metric support portal](https://thequad.quantummetric.com/).

## License

MIT
