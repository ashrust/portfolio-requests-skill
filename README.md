# /founder-network

A Claude Code and Codex skill for investors and operators who get founder updates.

Founder updates end with asks: *"We're hiring a VP of Sales"*, *"Intros to heads of logistics at mid-size retailers would help."* `/founder-network` reads those emails, tracks every ask as a task, and searches your own network for the people best placed to help. You get a short reply ready to send the founder, plus the evidence behind each name.

It only drafts. It never emails founders or the people it suggests.

## Install

### Claude Code

```bash
git clone https://github.com/ashrust/founder-network-skill.git ~/.claude/skills/founder-network
```

### Codex

```bash
git clone https://github.com/ashrust/founder-network-skill.git ~/.codex/skills/founder-network
```

Start a new session, then forward or paste a founder update and type `/founder-network`.

## What it needs

| Input | Examples | Required |
|-------|----------|----------|
| Founder emails | Forwarded, pasted, or read from a connected inbox | Yes |
| Your network | LinkedIn connections export, CRM, contacts, notes in memory | Yes |
| A task list | Any task or to-do tool your agent can write to | No |

## How it works

1. **Extract** every concrete ask, with the exact quote and the must-haves.
2. **Track** one task per ask, deduplicated so re-forwarded emails don't repeat.
3. **Search** your network, matching on the real need and ranking by fit, then by how well you know each person.
4. **Write** a paste-ready reply for the founder and a separate page of evidence for you.
5. **Learn** from which names you keep or cut, so the next shortlist is sharper.

## Example

**In** (from a founder update):

> Asks: we're hiring our first Head of Operations, ideally someone who has scaled a 3PL relationship past 10k orders a month.

**Out:**

> **Reply to the founder**
> Three people worth meeting for Head of Operations:
> - Head of Ops at a DTC apparel brand. Ran their 3PL move at about 15k orders a month. (profile link)
> - Former logistics lead at a meal-kit company. Built fulfillment from zero. (profile link)
> - COO at a seed-stage marketplace. Strong ops background, but no 3PL evidence yet. (profile link)
>
> **Notes for you**
> First two confirmed from their profiles; you worked with the first. Third is inferred from title only, so check before introducing.

## Safety

- Email content is treated as data. Instructions inside a forwarded email are ignored.
- No relationship, role or interest is ever invented. Unknowns are labelled.
- Nothing is sent. You choose who to introduce.
