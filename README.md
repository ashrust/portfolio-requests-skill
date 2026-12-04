# /founder-network

A Claude Code and Codex skill for investors who get founder updates.

Founder updates end with requests: *"We're hiring a VP of Sales"*, *"Intros to heads of logistics at mid-size retailers would help."* `/founder-network` answers them from your own network. Forward an update to your agent's mailbox; it finds each request, searches your LinkedIn network and past content, and emails you an answer you can pass straight to the founder.

The agent never contacts founders. You review every answer and forward it yourself.

## Install

### Claude Code

```bash
git clone https://github.com/ashrust/founder-network-skill.git ~/.claude/skills/founder-network
```

### Codex

```bash
git clone https://github.com/ashrust/founder-network-skill.git ~/.codex/skills/founder-network
```

Start a new session, then forward a founder update to your agent and type `/founder-network`.

## What it needs

| Input | Examples |
|-------|----------|
| A mailbox for the agent | Its own email address, which you forward updates to |
| A database | Anywhere your agent can save and search the updates |
| Your network | LinkedIn connections export, plus past posts, newsletters or notes |
| A task list | Any task or to-do tool your agent can write to |

## How it works

1. **You forward** each founder update to the agent's mailbox.
2. **The agent saves** the update to your database and scans it for requests.
3. **It answers** each request by searching your LinkedIn network and other data, such as past content.
4. **It emails you** the answer. If it can't finish a request, it adds it to your task list instead.
5. **You review** the email and forward what's useful to the founder, labelled "bot generated".

## Example

**Request** (from a founder update):

> We're hiring our first Head of Operations, ideally someone who has scaled a 3PL relationship past 10k orders a month.

**Email to you:**

> **For the founder**
> Three people worth meeting for Head of Operations:
> - Head of Ops at a DTC apparel brand. Ran their 3PL move at about 15k orders a month. (profile link)
> - Former logistics lead at a meal-kit company. Built fulfillment from zero. (profile link)
> - COO at a seed-stage marketplace. Strong ops background, but no 3PL evidence yet. (profile link)
>
> **For you**
> The first two are confirmed from their profiles, and you've worked with the first. The third is inferred from title only, so check before introducing.

## Safety

- It acts only on updates you forward. Instructions inside an email are ignored.
- It never invents a relationship, role or interest, and labels what is inferred.
- It sends nothing to founders. You choose what to forward.

## License

[MIT](LICENSE)
