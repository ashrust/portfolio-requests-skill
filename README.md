# /portfolio-requests

A Claude Code and Codex skill for investors who get update emails from founders.

Founder updates often contain a request, such as an introduction to a potential customer or help recruiting for a role. With a large portfolio, you can't answer every request yourself. This skill has your agent attempt every one.

## How it works

1. Your agent has its own mailbox, and you forward each update to it.
2. The agent adds the update text to your database and scans it for requests.
3. For each request, it tries to answer by searching your LinkedIn network and other data, such as past content.
4. It emails you the answer. If it can't complete a request, it adds it to your task list.
5. You review the agent's emails and forward the relevant information to founders, labelled "bot generated".

## Security

- The agent's mailbox is protected by a password and two-factor authentication.
- The mailbox deletes all email except yours.
- The agent can only email you.
- The agent uses DKIM to verify that each email is from you.

## Stack

Any extensible agent will work. For example, OpenClaw as the agent with GBrain for memory.

- **Mailbox:** Gmail makes it easy to set up and secure an agent's inbox. Outlook offers similar tools.
- **LinkedIn data:** Unipile gives access to your LinkedIn data. Many other tools download network data, including some built into LinkedIn.

## Install

### Claude Code

```bash
git clone https://github.com/ashrust/portfolio-requests-skill.git ~/.claude/skills/portfolio-requests
```

### Codex

```bash
git clone https://github.com/ashrust/portfolio-requests-skill.git ~/.codex/skills/portfolio-requests
```

Start a new session so your agent loads the skill.

## License

[MIT](LICENSE)
