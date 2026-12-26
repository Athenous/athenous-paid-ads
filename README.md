# Athenous for Paid Ads

Paid ads across channels: channel mix, budget split, pacing, tracking check and weekly review. Paste your exports and get a short answer first, then the evidence behind it. No account is needed.

## What you can ask

- "Which ad channels should we use with 5,000 euros a month?"
- "Move my budget between Google, Meta and LinkedIn."
- "Will we go over budget this month?"
- "Why do the platforms report more sales than my shop?"
- "Write this week's ads review."

## Skills

| Skill | What you get |
| --- | --- |
| `paid-ads-channel-mix` | Which channels to use, why, and which to leave out |
| `paid-ads-budget-split` | How much to move, from where to where |
| `paid-ads-pacing` | Month end forecast and new daily budgets |
| `paid-ads-tracking-check` | Why the numbers disagree and which one to use |
| `paid-ads-weekly-review` | One page: what changed, why and what to do |

## What you need

Budget, goals and exports from any ad platform. Each skill lists the columns it uses. Remove names, emails and phone numbers of people before you paste a file.

The skills read and write text. They do not change your ads, budgets or website.

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-paid-ads
/plugin install athenous-paid-ads@athenous-paid-ads
```

## Connect Athenous (optional)

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read the campaigns and results already synced to your workspace instead of an export. This needs an API, Pro, Agency or Enterprise plan.
- **Does not read:** site analytics, CRM sales, product margins. For these you still need an export.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/skills/?utm_source=github&utm_medium=repository&utm_campaign=athenous-paid-ads)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.
