# 🚩 Fable Agents

**Six specialist agents. One unstoppable growth team.**

Fable Agents is a Claude plugin that turns Claude into a full client-acquisition department. Each agent is a focused skill that triggers automatically when you describe the work — and they all read one shared brain (`CLIENT_CONTEXT.md`) so every email, post, and script stays on-message.

| # | Agent | Role | What it does |
|---|-------|------|--------------|
| 01 | **Cold Email** | The Closer | Inboxes opened, replies earned |
| 02 | **Content Creator** | The Storyteller | Ideas into scroll-stopping posts |
| 03 | **Brand Positioner** | The Strategist | Owns your category and message |
| 04 | **LinkedIn Operator** | The Connector | Grows your network on autopilot |
| 05 | **Designer** | The Maker | Pixel-perfect, always on brand |
| 06 | **CMO** | The Commander | Orchestrates the whole campaign |

## The shared brain

Every agent reads `CLIENT_CONTEXT.md` — your offer, ICP, positioning, voice, proof, and CTA in one file. Change that file and all six agents adapt instantly. The **Brand Positioner** creates and maintains it; the **CMO** coordinates the squad around it.

**Start here:** run the Brand Positioner first to generate your `CLIENT_CONTEXT.md`. Then point any other agent at the work and it inherits the strategy.

## Install

```bash
# Add the marketplace, then install the plugin
/plugin marketplace add <your-username>/fable-agents
/plugin install fable-agents
```

Or drop the `skills/` folder into any Claude Code / Cowork skills directory.

## How they work together

```
                 ┌─────────────────┐
                 │       CMO        │  orchestrates
                 │  (The Commander) │
                 └────────┬────────┘
                          │ reads + directs
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
 ┌────────────────┐  CLIENT_CONTEXT.md   ┌────────────────┐
 │ Brand Positioner│◄──── the brain ────►│    Designer    │
 │ (The Strategist)│                     │  (The Maker)   │
 └────────────────┘                     └────────────────┘
          ▲               ▲               ▲
          │               │               │
 ┌────────┴───┐  ┌────────┴───────┐  ┌────┴───────────┐
 │ Cold Email │  │ Content Creator │  │ LinkedIn       │
 │(The Closer)│  │(The Storyteller)│  │ Operator       │
 └────────────┘  └────────────────┘  └────────────────┘
```

## Usage examples

- *"Write a cold email sequence to this list"* → **Cold Email**
- *"Script me 5 reels for this week"* → **Content Creator**
- *"Fix my positioning / who should I target"* → **Brand Positioner**
- *"Get me clients on LinkedIn"* → **LinkedIn Operator**
- *"Design a one-pager / give me creative direction for this post"* → **Designer**
- *"Run a 30-day client-acquisition campaign"* → **CMO**

## License

MIT — see [LICENSE](LICENSE).
