# Refgrow agent skills

![Refgrow, the distribution infrastructure for software](assets/refgrow.png)

**The distribution infrastructure for software.** [Refgrow](https://refgrow.com) connects software companies with the people, platforms and AI agents that bring them paying customers.

These skills teach your AI agent to find your first customers, check that referred sales are credited, and run a partner program. They follow the open [Agent Skills](https://agentskills.io) format and work in Claude Code, Codex, OpenClaw, Hermes, Gemini CLI, Cursor and other agents.

| Skill | What it does | Refgrow account |
|---|---|---|
| [find-first-customers](skills/find-first-customers/SKILL.md) | Finds people who are asking for a product like yours and places that reach your buyers. Drafts honest replies for you to post. | Not needed |
| [affiliate-tracking-audit](skills/affiliate-tracking-audit/SKILL.md) | Traces the referral code from the landing page to the payment webhook and shows where sales lose their partner. For Rewardful, Tolt, FirstPromoter, Refgrow, Dub or your own system. | Not needed |
| [integrate-refgrow](skills/integrate-refgrow/SKILL.md) | Adds Refgrow to your app: tracking, checkout, a referral page for your users and a test sale. | Needed |
| [run-partner-program](skills/run-partner-program/SKILL.md) | Watches partners and sales, prepares invitations and the payout list, and asks you before anything is sent or changed. | Needed |

## Install

All skills, for the agents it finds on your computer:

```sh
npx skills add refgrow/skills
```

One skill:

```sh
npx skills add refgrow/skills --skill find-first-customers
```

Hermes, one skill at a time:

```sh
hermes skills install refgrow/skills/find-first-customers
```

Gemini CLI, as an extension with the skills and the Refgrow connector:

```sh
gemini extensions install https://github.com/refgrow/skills
```

By hand: copy a folder from `skills/` into the skills folder of your agent, for example `~/.claude/skills/`.

## Try it

- "I just launched https://example.com. Who is asking for something like this right now?"
- "A partner says their sale is missing. Check our affiliate tracking."
- "Add Refgrow to this project and test it."
- "Which partners have not brought a first visit yet?"

## Connect your account

The last two skills use the hosted Refgrow server at `https://refgrow.com/mcp`. You sign in through the browser and pick one program. Commands for each agent are in [refgrow.com/agents.md](https://refgrow.com/agents.md).

Search, reports and invitations need a plan or a trial. See [pricing](https://refgrow.com/pricing).

## What the skills will not do

- They do not post, email or invite anyone without your approval.
- They do not write fake reviews or pretend to be a customer.
- They never ask for live payment keys.
- They contain no scripts and collect no data. They are plain text files you can read before you install them.

People who say no or unsubscribe are not contacted again.

## Links

[Free buyer finder](https://refgrow.com/tools/first-buyers) · [Documentation](https://refgrow.com/docs) · [MCP server](https://refgrow.com/docs/mcp-server) · [Privacy](https://refgrow.com/privacy) · support@refgrow.com

## License

MIT
