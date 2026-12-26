# 8 · Usage and engines

*Croo Operator's Manual · for Croo v1.1.57*

**The one thing to know: you're managing two kinds of fuel — each
agent's conversation, and each engine's allowance — and Croo shows you
what the engines report about both.** Nothing here needs arithmetic.

## The two fuels

**Conversations fill.** An agent's conversation has a token limit —
the more it holds, the fuller it gets. Croo shows each agent's usage
as a ring that fills as the agent works.

**Allowances run down.** A subscription plan comes with allowances —
typically one that renews within the day, and a weekly one. Croo shows
a gauge for each engine that reports one. These renew on your plan's
clock; the gauges just tell you where you stand.

One habit covers both: the glance you already do each time you sit
down (chapter 2). Set the usage meters to Detailed, Compact or Off, to
taste.

## What the readings rest on

Rings, gauges, model, effort and reset times show what each engine or
provider reports, and engines report different things:

- **Unknown is not zero.** When an engine reports nothing, Croo shows
  the reading as unknown. It doesn't guess, and an empty-looking gauge
  is not a promise of a full allowance.
- **Partial readings exist.** A gauge can show part of a reading, such
  as a partial weekly figure. Croo shows what it has.
- **Counts and credits.** Some plans report a remaining count or a
  credit balance instead of a percentage. Croo shows it as reported.
- **Old readings say so.** Tap a meter and it tells you why a reading
  is old.

## Compacting

A full conversation has to be tidied before an agent can go on. That is
compacting: the agent condenses its own conversation, keeping what
matters and making room to continue. Engines differ in when they do
this for themselves, so don't count on it happening at a convenient
moment.

Croo gives you the manual option where the engine supports it:

- **Claude, Codex and Grok.**
- **AGY**, when the agent is running version 1.3.5 or later. A newer
  version installed on disk isn't enough until the agent has restarted
  onto it (chapter 11).
- **OpenCode**, which compacts at its next step boundary, and may
  refuse if the linked conversation can't be verified.

Croo offers the one-click compact when an agent's ring is at 90% or
more, its session is active and supported, it has been idle for a
short while, and no prompt is waiting. The compacting state
(chapter 2) shows while it works. Pressing the button is a request.
It is not a guarantee that the engine will do it.

Why press it yourself? Timing. Compacting on your schedule — before
the next big run — beats a conversation filling up in the middle of
one.

Compacting is normal housekeeping, not an emergency, and it is not an
undo. Long-lived agents compact many times in their lives; the identity
file (chapter 3) is why the things you taught them deliberately never
depend on it.

## Model and effort, per agent

Each agent runs the model and effort level you choose for it, from its
own menu. The practical pattern:

- **Heavy model, high effort** for the work that earns it — planning,
  review, the hard build.
- **Lighter settings** for the routine — summaries, housekeeping,
  first drafts.

Matching the setting to the job is the single biggest lever you have
on how far an allowance goes.

What the menus offer depends on the engine underneath:

- **The list is Croo's supported list**, checked against your engine
  and account where that is possible. A model in the menu is not proof
  that your account may use it.
- **Effort differs by engine, and by model.** Claude, Codex and Grok
  have effort levels, and a given model may offer only some of them.
  On AGY the effort is part of the model's name. On OpenCode it
  depends on the model you picked.
- **Speed, on Codex.** When a model offers a faster tier, a Speed
  choice appears in the agent's menu.
- **Not mid-turn.** In the workspace, Croo holds back a Codex model,
  effort or speed change while the agent is in the middle of a turn.
- **Workflow is not model.** Where AGY offers a workflow such as
  Orchestrator, Croo shows the workflow you asked for separately from
  the model and effort AGY reports.
- **Croo shows what the engine did.** When Claude reports that it has
  switched model, the agent's header shows the new one.

## OpenCode (Preview)

OpenCode works differently from the other four. Instead of one
subscription it runs on a model provider you connect, or on a model
served on your own machine, for example through Ollama. Its model list
is searchable and sortable, with effort controls where a model has
them, and it tells you where the current selection came from.

Things to keep in mind while it is in Preview:

- **Choosing a model doesn't prove access.** A model can appear in the
  list and still be refused by your provider account.
- **Croo can't see a provider's remaining credit** unless the provider
  reports it.
- **Not every model handles an agent's tools.** One that answers a
  question may still fail at the work.
- **A refusal is not a decline.** Croo tells a provider's refusal apart
  from a request you turned down yourself, and an approval you sent
  apart from one the engine has confirmed.

Ollama is a place models run, not a sixth engine. The local AI in
chapter 10 uses it too, and that is a separate choice from an agent's
engine.

## Pacing a day

- **Know which fuel you're burning.** A subscription allowance renews
  on its clock. A paid provider account, as OpenCode can use, bills for
  what you use. A model on your own machine costs nothing per message.
  What is thrifty on one is wasteful on another.
- **Put the heavy jobs early in a session**, when the allowance is
  fresh, and let the routine ride on what's left.
- **Watch the week, not just the day.** A Thursday glance at the
  weekly gauges tells you whether Friday can afford the big refactor —
  before you brief it.
- **Who pays for what, plainly:** the engines run on your own
  subscriptions and provider accounts (chapter 1). Croo spends nothing
  on its own — it shows you what your plans are doing.

Inside Croo? Just ask Nova.
