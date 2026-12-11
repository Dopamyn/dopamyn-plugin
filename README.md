# Dopamyn plugin

Connects Claude Code (and ChatGPT) to your Dopamyn workspace: search X accounts, find leads from competitors, events and keywords, save lists, launch and report on DM campaigns, and triage replies.

## Requirements

- An active **Dopamyn subscription**. Without one, sign-in works but every tool that reads or changes your workspace is refused with "An active Dopamyn subscription is required to use the MCP connector". Subscribe at https://dopamyn.ai.
- A Dopamyn account to sign in with. There is no API key: the plugin signs in with OAuth the first time you use it.

## Install in Claude Code

```
/plugin marketplace add Dopamyn/dopamyn-plugin
/plugin install dopamyn@dopamyn
```

Then run `/mcp`, select the Dopamyn server that the plugin added, and sign in with your Dopamyn account.

Updates do not run automatically: run `/plugin marketplace update dopamyn`, or turn on auto-update for the marketplace in `/plugin`.

## What you get

The plugin adds the Dopamyn connector (`https://mcp.dopamyn.ai/mcp`) and thirteen skills:

| Skill | Use it to |
|---|---|
| `daily-replies` | Triage replies to your DM campaigns and send approved answers |
| `live-review` | Go through the DM inbox with Claude, one reply at a time: easy threads first, you answer approve, edit, skip or thread, and each approved reply is sent with its CRM tags, stage and note |
| `reply-drafts` | Run on a Claude schedule: for every DM thread that waits for an answer, draft a reply in the account's reply persona (or decide on no reply) and save it on the thread in Dopamyn's inbox. Nothing is sent; you edit and send from the inbox |
| `lead-replies` | Answer one conversation with a lead: read the thread, research the person, estimate how likely they are to convert, pick one move and draft the reply in the sending account's persona |
| `dm-writing` | Write one first DM to one person: check nobody in your workspace has messaged them or has them queued, research them, draft in the sender's persona and self-check; save your corrections as workspace rules |
| `competitor-leads` | Turn a competitor's audience into a list and a DM campaign |
| `keyword-leads` | Reach people posting about a keyword |
| `tweet-keyword-expansion` | Learn the words people really post about a topic or event, test each one on sample posts, and use the strong ones in a tweet search or an agent |
| `icp-builder` | Turn one sentence about your ideal customers into a tested ICP and an Outreach Agent that finds new ones every day |
| `outreach-agents` | Set up an always-on Outreach Agent from a recipe (for example your competitors' audience), add, remove, pause or replace its Intent Streams, suggest new ones, and write and test its lead prompt on its real leads |
| `weekly-report` | Write a weekly outreach report |
| `agent-dms` | Schedule a Claude job that researches each new lead of an Outreach Agent, or each new member of a live list, and writes its DM in the sending account's persona; a Claude-written Auto DM campaign sends them at your daily cap |
| `background-dms` | Set up a campaign Dopamyn researches and writes in the background: for each person it answers your questions from their profile and posts, leaves out people who do not qualify, and writes the DM in the sending account's persona. You tune the brief on sample people first; nothing to schedule in Claude. |

In a chat, and in a Claude-written campaign, Claude writes every DM itself, in the sending account's persona from your workspace profile (the workspace persona fills what it does not cover; a Claude-written campaign needs the account's own `accounts/<x_id>/dm-persona.md`). For 10 people or fewer you approve each exact message before it is sent. More people get a campaign: your own text or variants, or a Claude-written campaign that you approve once as one block (the people, the sending accounts, the daily cap, the start time and 3-5 sample DMs; ask to see every DM if you want). Dopamyn then schedules the DMs and applies the gap, daily cap, cooldown and skips. With `agent-dms`, the scheduled job adds a DM for each new lead or list member without asking per DM, up to the day's room. Every DM spends one credit (your monthly plan credits, then purchased credits), the same as a send from the Dopamyn app. When a campaign does not fit in your credits now, Claude shows you the numbers and the choices and waits for yours.

## Opt-outs and the DM Block list

- **Who gets DMs.** Dopamyn is for business outreach on X: brands and projects message public X accounts, mostly creators, founders and other projects, from their own connected X account. Every DM goes through X's own DM settings: a person who closed their DMs to accounts they do not follow cannot be reached.
- **Opt-outs are honoured everywhere.** When a person replies asking not to be contacted, Dopamyn classifies the reply as an opt-out and adds them to the workspace's DM Block list automatically. Campaigns, sequences, Outreach Agents and single `send_dm` sends all check the Block list before each DM, and a DM already queued to that person is skipped.
- **Claude cannot override or clear opt-outs.** No tool in this plugin sends to a person on the Block list, takes a person off it or turns the check off. Only a person in the Dopamyn app can take someone off the Block list.
- **Every DM needs a person's approval.** Claude shows the exact message, the recipient and the sending account before a send, and a campaign's people, senders and daily cap before launch.

## Layout

| File | Read by |
|---|---|
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code |
| `plugin.json`, `mcp.json`, `assets/` | ChatGPT |
| `skills/*/SKILL.md` | Both |

## Contributing

This repository is a copy. Dopamyn publishes it from its main codebase on every release, so a change made here is overwritten by the next release. Report problems to https://dopamyn.ai.
