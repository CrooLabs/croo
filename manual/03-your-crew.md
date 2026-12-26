# 3 · Your crew

*Croo Operator's Manual · for Croo v1.1.57*

**The one thing to know: hiring is a sentence, and what you build in
an agent is kept until you choose otherwise.** Taking leave keeps the
conversation; firing can keep the profile; and an agent's written
identity stays until you delete it.

## Starting from scratch

A project is a folder of real work. The first time, it needs a name and
a path — tell Nova both:

> "Nova, create a project called Shop Site at ~/code/shop-site."

From then on, it's just Shop Site. Now hire into it — a new agent needs
three things: a name, an engine, and a job:

> "Nova, add Priya on Claude as researcher in Shop Site."

That's a hire. Priya appears in your fleet, resting, ready for her
first brief.

The first time an engine works in a folder, it may ask whether you
trust that folder. Claude, Codex and AGY ask this, and you can answer
in Croo, where the prompt appears.

## What a new agent reads

![An example identity file, for a builder called Jack](../screenshots/agent-identity-file.png)

The moment Priya exists, two documents shape her:

- **Her identity file** — who she is: name, engine, role, and the
  working instructions you'll add. Croo scaffolds it at hire; Nova
  fills it in with you; your words are never overwritten.
- **The Croo awareness primer** — how to live and work under Croo:
  mailboxes, handoffs, how to reach you. A new identity file points
  the agent to it. Use Orient to ask the agent to read the current
  version. You teach the job, not the building.

Identities live in the project's `staff/` folder — one folder per
agent, `staff/priya/IDENTITY.md` — and you can open an agent's identity
straight from its ⋮ menu in the workspace.

The identity file repays attention:

- **Reading it** is how you understand an agent — what it believes its
  job is.
- **Editing it** is how you improve one. When a review teaches you
  something ("always run the tests before handing over"), put it in the
  identity, and ask the agent to reread it. From then on the lesson is
  written where every conversation can find it. Ask Nova: "Nova, add to Jack's identity that changes
  should stay small enough to review in one sitting."

A dot beside Croo awareness means Croo has no record of sending that
agent the current primer, or only a record of an older one. Use Orient
to send the current primer. The dot is about what was sent. It is not proof of
what was read. Changes to an identity aren't tracked this way, so
after you edit one, ask the agent to reread it. Nova carries similar
markers for her own custodian documents.

## Agent Info

Agent Info answers "what exactly is this agent running on?" in one
place. It shows the readings Croo has: the workspace and conversation
the agent is on, its engine build, model and effort, its recent
activity, and the names of the Skills and MCP servers configured for
it. Where it can, it tells apart what is running now, what is
installed, and what the next launch will use. Not every reading is
available for every agent.

## Git guidance, per project

If a project lives in Git, tell your agents how to behave there once,
for the whole project. In Project Settings you choose between a shared
branch and separate workspaces for each agent, and Croo gives the
agents matching instructions, with branch suggestions. An agent that
has acknowledged the guidance isn't asked again in the same
conversation, until the guidance changes.

A Git activity view shows the branches, commits and file changes in the
project, along with the assignments and contributions Croo has
recorded. It is a record of what Croo saw, not proof of who wrote
what. New to this? Ask Nova to walk you through an example.

## Take leave — and come back

**Take leave**, on the agent's ⋮ menu, stops an agent and keeps its
conversation: when you bring it back it resumes the same one. Leave
interrupts whatever the agent is doing, so let work settle first. If Croo can't confirm which
conversation is the agent's, it asks you instead of guessing
(chapter 12).

Leave is also your cold storage. A crew you don't need this month — the
UI pair from the last design round, the migration specialist — parks at
no cost. When the work returns, so do they, on the conversations they
left.

## Switching engines

You can move an agent to a different engine — but ask Nova rather than
reaching for a control, because it's a composite action: the agent is
stopped and re-hired on the new engine, and it's worth saying what you
want to survive. What carries over and what doesn't:

- **Carries over:** the identity file — automatically, with its engine
  line updated. The agent keeps its name, job and written instructions.
- **Doesn't:** the conversation. A different engine starts a fresh
  conversation; the old one belonged to the old engine.

So an engine switch suits a role whose instructions matter more than
its running context. If the conversation is the valuable part, have the
agent finish or hand off first — a Discuss consensus or a mailbox
handoff is a good vehicle for what it knew.

## Fire

When a job is truly done, **Fire** — same ⋮ menu. If the agent has
profile files, Croo asks one question, and it's the one that matters:

- **Keep profile** — the agent leaves, the identity stays on file. Hire
  the same role again later and its written instructions are waiting.
- **Delete profile** — gone for good, along with the notes and
  handoffs kept in that profile.

## Start fresh

Sometimes you want the same agent with a clean slate — same name, same
identity, no conversation. **Start fresh** does exactly that. The
written identity is what makes it safe: everything you taught the agent
deliberately is in the file; only the accumulated conversation is
left behind.

## Four things that are not the same

They sit near each other in the menus, and they do different things:

| You do this | The agent | Its conversation | Its identity |
|---|---|---|---|
| Hide it from the fleet | unchanged | untouched | untouched |
| Take leave | stops | kept, resumed on return | untouched |
| Start fresh | starts again | a new one begins | untouched |
| Fire | leaves the crew | no longer used | kept or deleted, your choice |

## The shape of a healthy crew

A core crew of long-lived agents that keep their names, roles and
memory — plus specialists hired for a piece and stood down when it
ships. One job each. If an agent's job needs "and" twice to describe,
it's probably two agents.

Inside Croo? Just ask Nova.
