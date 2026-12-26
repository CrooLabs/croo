# 2 · The workspace

*Croo Operator's Manual · for Croo v1.1.57*

**The one thing to know: you can see the state of your whole crew
without opening anything.** The workspace is built so a glance answers
"who needs me?" — and everything else is one click deeper.

Croo runs as a local web service on your machine; the workspace is the
page it serves in your browser. (Getting it onto your phone and other
devices is its own short doc:
[Reach Croo from anywhere](../docs/reach.md).)

## The fleet at a glance

The fleet grid shows one tile per agent, each wearing its state. The
states are worth learning early, because they're the same everywhere in
Croo — grid, agent list, panes:

- **Working** — the agent is on the job; leave it be.
- **Waiting for you** — it needs an answer from you before it can
  continue. This is the state to answer first: a waiting agent is
  making no progress.
- **In a discussion** — it's in a Discuss with another agent.
- **Compacting** — tidying its own conversation; back in a moment.
- **Resting** — idle, ready for work.
- **Stopped** — not running. Often that is leave you chose, but not
  always: the status shows the reason.

You can sort the agent list by state, so the agents that need you rise
to the top.

In the Classic fleet style, a ring and a few small counts sum the
fleet up: how many agents are active out of the total, how many are
waiting, and how many have Power-Through on. Hover, tap or focus for
the labels. Other fleet styles show this differently.

A long roster can be thinned. The Fleet menu can hide agents that have
been idle a long time. That filter is off by default, and hiding is
only a view: a hidden agent stays on the roster, exactly as it was.

## Read the room

Hover over an agent and you get a one-line summary of what it's doing
right now, written by the local AI on your own machine, once that is
set up (chapter 10). It's the
fastest answer to "do I need to look at this?" — no pane opened, no
context lost. The same summaries can sit in the sidebar if you want
them always in view.

## Panes

Open an agent and you get its pane: the conversation, the input box,
and the agent's controls. You can watch up to three agents at once,
split across or down — and that's per browser window: open another
window on another monitor and repeat the process. Any pane pops out
into its own window too.

Drag the divider between panes to resize them, with the mouse or by
touch. The input box can sit at the bottom of a pane or at the top,
just under the agent's header. Croo remembers that choice in this
browser.

Two pop-outs earn their keep early. A conversation on a second screen,
for work you're deep in. And the left column — the fleet at a glance —
popped out small in a corner while you're busy with something else in
the foreground: one glance tells you who's working, who's finished and
who needs your attention, without switching away from what you're doing.

How much raw terminal you see is up to you. Gamma is the conversation
view: every agent reads as the same clean chat whatever its engine.
Echo is the engine's own terminal. Both show the same agent session, so
switching between them never changes what the agent is doing.

## Search

Search, in the header, looks across files, mail, discussions, consensus
documents, Work Map tickets and your notes at once. Narrow it by
project, agent, source or date. Open a match, and Back returns you to
your results.

## Files, in place

Files open inside Croo: code with highlighting and line numbers,
Markdown as a rendered page, and PDFs, images and other supported media
in a viewer. Close the viewer and you are back where you were. When an
agent's reply names a file or folder in the project, you can open it
straight from the reply.

## Each time you sit down

Make it a habit — the same four places, every time:

1. **The fleet grid** — who's waiting for you? Answer those first.
2. **The usage rings** — the overall resource check: how full each
   agent's conversation is, and what each engine reports of your
   allowances. This is how you manage the operation's fuel, not just
   its people. (Chapter 8.)
3. **The mailbox** — what did agents deliver or pass to each other
   while you were away? (Chapter 6.)
4. **Read the room** — a hover over anything that looks unusual.

Ten seconds, and you know the state of the operation. That's the
workspace doing its job.

Inside Croo? Just ask Nova.
