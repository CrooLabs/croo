# 7 · Staying in control

*Croo Operator's Manual · for Croo v1.1.57*

**The one thing to know: each engine decides when to ask for your
permission, and Croo's job is to make sure you see the ask and can
answer it cheaply.** This chapter is about the controls Croo adds on
top, and about exactly how far each one reaches.

## Approvals — what agents wait for

An engine pauses its agent before certain actions: a command it wants
to run, a file it wants to change, a choice with options. When it asks,
and how often, depends on the engine and on the permissions you have
already given it there. When Croo recognises the ask, it arrives as a
card with one-click buttons in the chat (chapter 4), the agent's tile
turns to **Waiting for you**, and the agent holds until you answer.
Some prompts get no card and need the agent's pane.

The waiting state is loud on purpose — it's the one state you should
never discover late. A soft chime sounds when an agent starts waiting,
and an alert follows if it's still waiting a minute later.

## Power-Through — routine yeses, handled

Some stretches of work are nothing but routine approvals: twenty small
file changes, a chain of harmless commands. For those, switch on
Power-Through: for a time window you choose, Croo answers an agent's
permission prompts for you, so the work keeps moving while you watch
the output instead of pressing yes. In a new browser the window starts
at seven minutes; set it to what suits you. (Telegram's own
`/powerthrough` runs for five minutes: chapter 9.)

Use it like cruise control: on for the straight road, off the moment
the road gets interesting. The window expires on its own — it's a
stretch, not a policy.

Power-Through doesn't answer everything. When a prompt needs you, its
ring turns amber and a short message says why — for instance when
Croo can only show part of a file the agent wants to overwrite. Those
prompts wait for you, as they should.

## The red button

One red button in the header ends every active Power-Through window
at once. Be precise about what it does and doesn't do. It stops Croo's
*automatic yeses*. It does not stop work, undo a choice, or take back
a permission you have already granted inside an engine. Agents keep
doing what they were doing, and what prompts you next depends on each
engine and its settings. It's "hands back on the wheel," not an
emergency stop.

To actually halt an agent, you act on the agent: tell it to stop in
chat, redirect it, or put it on leave from its ⋮ menu (chapter 3).

## Alerts

Agents and tools can raise alerts at four levels of urgency. On your
desk, an alert is spoken aloud or shown as a pop-up — your standing
choice — and one button mutes the lot when you need quiet. You choose
where on the screen pop-ups appear. (When you're away from the desk,
alerts can reach your phone instead: chapter 9.)

## The Work Map

Approvals are control over the next step. The Work Map is control over
the whole job: one map per project of what is being worked on, by
whom, and how far along it is. Open it from the project header.

- **Streams and tickets.** Work is laid out as streams, each holding
  the tickets inside it, nested as deep as the work goes. Every ticket
  has a status and a rough percentage, and can carry the agent it
  belongs to and the key findings so far.
- **Agents keep their own tickets current** as they work, and the map
  updates while you have it open. If a ticket has any children that
  aren't retired, its progress is their average, with each child
  counting equally. Otherwise it shows its own estimate.
- **Four ways to look.** Stream Bands, Root Territories, Ticket Desk
  and Bullseye show the same map from different angles. Filter it down
  to what you care about; Croo remembers the stream you last chose in
  each project.
- **Assignments in the sidebar.** Keep one or more assignment notes
  against an agent and read them by hovering over the agent, without
  switching panes. Hide or show the markers whenever you like; your
  notes are kept either way.
- **Retire, don't delete.** A finished stream is retired, which greys
  it out, and can be restored. Before you retire or restore a stream,
  Croo shows how many tickets it will affect. Deleting is a separate
  act and asks for a second click.

## The control ladder

Put together, you have a ladder, from lightest touch to firmest:

1. **Answer the ask** — one click, the normal case.
2. **Power-Through** — stop being asked, for a window, where asking is
   noise.
3. **Red button** — every Power-Through window ended at once.
4. **Stop or redirect the agent** — in chat, or ⋮ → Take leave.

Most days you live on rungs 1 and 2. Knowing 3 and 4 are there is what
makes 2 comfortable.

Inside Croo? Just ask Nova.
