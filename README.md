# Akaitto skills

Agent skills for [Akaitto](https://akaitto.com).

| Skill | Purpose |
| --- | --- |
| [`akaitto`](skills/akaitto/SKILL.md) | Build on Akaitto from an AI coding tool through its CLI: agents, knowledge bases, workflows and deployments. The CLI never shows what a run processed or personal data |

## Install

Install the CLI (Node.js 22 or later) and the skill:

```bash
npm install -g @akaitto/cli
npx skills add akaitto/skills --skill akaitto
```

Or copy the `skills/akaitto` directory into your coding tool's skills folder.

The Home screen of Akaitto has a button that copies a setup prompt for your coding tool; it
installs both and connects them to your organization.

## License

[MIT](LICENSE)
