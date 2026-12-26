# 11 · Keeping Croo current

*Croo Operator's Manual · for Croo v1.1.57*

**The one thing to know: Croo asks before it applies an update.** It
checks for engine updates once a day, tells you if a check fails, and
asks before applying anything through the Updates view. Engines can
also change independently of Croo, through their own updaters, which
is one more reason to look at the view now and then.

**Current is the healthy state.** The engines move quickly — new
models, new features, new behaviour, sometimes week to week — and
each Croo release is built and tested against the engines *as they
are now*. When an engine changes how it works, Croo changes with it;
applying what Croo offers promptly is what keeps that pairing smooth. Fall
a few versions behind and things will mostly still work — but the
newest models won't be in your menus, features Croo already supports
sit unused, and you're running a combination nobody is testing
anymore. So when the Updates view shows something, plan to apply it
at the next natural pause — this sitting or the next, not next month.

## The Updates view

One place in the menu shows what could be newer: Croo itself first,
then the engines your agents run on. When something has an update,
you'll see it there — what it is, and what applying it involves. No
nagging, and no countdown.

For engines, Croo offers the versions it has been verified against. An
engine that is already on something newer stays usable. Newer is not
the same as verified.

It helps to keep three versions apart in your head: the one installed
on the machine, the one a running agent started with, and the one Croo
has been verified against. They can all differ for a while, and the
next section is about bringing them together.

## Updating an engine

Each engine publishes its own updates, and Croo manages the awkward
part for you: a running agent keeps the engine version it started with,
so an engine update only fully lands when the agent restarts. Croo
handles that safely. Agents are brought to the new version when they're
idle, never mid-job, and each resumes its own conversation where Croo
can confirm it. The view shows progress as it goes, and when an agent
is waiting it says why. You confirm; Croo sequences.

If an update is interrupted, the agents can be recovered without
reinstalling the engine. An agent whose conversation can't be safely
found is left stopped for you to decide. It is never restarted blank.

Sometimes an engine wants something from you first, such as a notice
to dismiss. The Updates view tells you when that is what it is waiting
for.

If an agent is mid-way through something long, there's no urgency:
"restart to finish the update" can wait until the work doesn't.

## Updating Croo

When the Updates view shows a new Croo release, that is the place to
start, or ask Nova: applying a release is a job she does with you,
with your confirmation at the step that matters, and a health check at
the end. While it runs you can open Nova's pane straight from Updates
and follow along. If an update is ever interrupted, start with Nova,
and then [support](../docs/support.md).

## Habits that pay

- **Update between pieces of work, not during.** The Updates view
  will wait; a half-reviewed build shouldn't.
- **Engines move faster than Croo.** A weekly glance at the Updates
  view keeps the crew on current engines without making a hobby
  of it.
- **Unhurried, not postponed.** Croo doesn't apply an update without
  asking, and there's never a countdown. But "between pieces of
  work" means today's gap, not someday — prompt is the habit; rushed
  is what Croo makes sure you never have to be.

Inside Croo? Just ask Nova.
