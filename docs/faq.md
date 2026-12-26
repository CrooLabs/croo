# Croo FAQ

*Croo Docs · for Croo v1.1.57*

<!-- filters: each section is one filter — basics, getting-in, where,
install, crew, privacy, away, updates, troubleshooting, pricing. A question
belongs to its section's filter unless a comment under its heading says
otherwise, e.g. <!- - filters: pricing, getting-in - -> (without the inner
spaces). Unknown slugs are typos — fail loudly, don't make empty filters. -->

## The basics

**What is Croo?**
Croo is where multi-agent work meets human control. Pick the engines, name
your Croo, and decide what goes ahead at every review.

**What's Nova?**
Nova is your first agent — the one Croo sets up with you once you've
activated. She runs your crew day to day, answers your questions, and
walks you through anything on these pages you'd rather not do by hand. The
Operator's Manual starts with her.

**Which AI engines does Croo work with?**
Claude, Codex, AGY and Grok, on the subscriptions you already have. OpenCode
is also available as a Preview engine: it runs on a model provider you
connect, or on a model served on your own machine. Choosing a model in Croo
doesn't prove your account can use it, so check access with the provider.
Each engine is good at different things; chapter 8 of the manual is the
field guide.

**How many agents can I have?**
A crew, not a swarm: a core of long-lived agents that keep their names,
roles and memory, led by Nova. The Licence readout inside Croo shows your
actual allowance. In practice your engine plans set the pace, or your own
hardware if you run models on your machine.

**Do I need to know the terminal?**
No. Croo's workspace is a browser page, and Nova does the technical parts.
There is a small set of terminal commands, but they're a recovery room, not
a second workspace — see [the emergency page](cli.md) for the handful
worth knowing, and [the command reference](cli-reference.md) if you're
curious about the rest.

**Does Croo work offline?**
Croo itself runs on your machine. Agents on cloud engines need an internet
connection. Agents on a model served on your own machine depend on how
that is set up. Activation and licence checks need a connection too.

**What does it cost?**
The closed beta runs on a complimentary 90-day term per person, starting at
your first activation. You pay your own engine and provider accounts as you
already do; Croo spends nothing on its own.

## Getting in

**How do I join?**
The beta is invitation-only. Ask to join at
[croolabs.com/join](https://croolabs.com/join/); if you're approved, you'll
hear from us by email — and that approved email is what later activates
your installation.

## Pricing and plans

**What's included during the closed beta?**
The full features of the beta release you install. It doesn't include
things still in development, or any credit with the engine providers. See
the [full list of features](https://croolabs.com/what/).

**When will paid plans be available?**
At full launch. Croo Pro is the first paid plan. Plans and prices aren't
set yet — we're building them with you in mind, and we'll ask for your
feedback before we settle anything. Whatever lands, it lands on this page
first.

**What happens after my 90 days?**
<!-- filters: pricing, getting-in -->
Your term is 90 days from first activation, not from approval or install.
Nothing is charged automatically when it ends. If a successor plan has been
scheduled for you, it applies from its effective date. Otherwise your
access reverts to Croo Free: Nova plus up to two agents active at a time.
If you are over that when the term ends, all of your agents except Nova go
on leave, and you choose up to two to start. If you are at or under it,
nobody is put on leave. Agents on leave keep their identities and
conversations. If your allowance is restored later, they don't restart on
their own; you bring them back. The Licence readout inside Croo shows your
allowance and its dates.

**What if I'm buying for a whole company?**
[Tell us about your team](https://croolabs.com/demo/) and we'll talk
it through.

**Who pays for the AI models?**
You do. Claude, Codex, AGY and Grok run on your own subscriptions. OpenCode
(Preview) uses the provider account you connect, or a model on your own
machine.

## Where Croo should live

**Which machine should I install Croo on?**
One that stays on. Your crew works while you're away, answers on your
phone, and keeps its memory — none of that happens on a machine that's
asleep in a bag. The ideal is a spare Mac mini or a small Linux box in a
corner: install once, and reach it from anywhere (see [reach.md](reach.md)).
The beta packages are for Apple silicon Macs, and for Ubuntu on 64-bit
Intel or AMD machines.

**Can I just put it on my laptop?**
You can, and it's a fine way to try Croo. But close the lid and the crew
stops with it — agents mid-task pause, your phone goes quiet, and they pick
up again only when the laptop wakes. If you find yourself wanting Croo
*there* while you're *here*, that's the moment for an always-on machine.
Moving later is possible (see "Can I move Croo to another machine?").

**Does it need to be a powerful machine?**
No. Croo itself is light — the thinking happens on your agents' engines,
not on the box. A modest machine that stays on beats a fast one that
sleeps. What matters more: plenty of disk for your projects, and a reliable
connection. The exception is a model you choose to run on the machine
itself, which needs the hardware that model asks for.

**I'm on Windows.**
Croo doesn't run on Windows itself. The Linux package is built for Ubuntu
on 64-bit Intel or AMD hardware, so a suitable PC with Ubuntu installed on
it qualifies, and the coding agent you trust handles the install there the
same way. We can't confirm Ubuntu under WSL2 for this release; ask us
before relying on it.

**Anything to set on the machine itself?**
Only that it doesn't sleep. Ask Nova once you're set up — "make sure this
machine stays awake" — and she'll check the energy settings with you.

## Installing and activating

**How do I install Croo?**
Give a coding agent you already trust your personal installation link:
"Install Croo from <your installation link>." The agent fetches, verifies,
and sets up the right release — you never type a version number or
checksum. [The install page](install.md) covers the whole journey,
including the few moments that are yours.

**Is downloading Croo the same as having a licence?**
No. Anyone can hold the installer; it proves nothing. A fresh install
opens in Activation required — no agents yet, not even Nova — and you
activate inside Croo with a code sent to your approved email. That code
is what ties the installation to you. Your 90 days start at first
successful activation, and reinstalling never resets them.

**Can I move Croo to another machine?**
Yes. Install from your installation link and activate with your approved
email — your licence carries over and your original dates are preserved.
The beta licence covers one active installation at a time, so activating
on the new machine can take over from the old one. Ask Nova to write a
handoff of your crew's state before you move.

**Do I need accounts with the engines?**
Yes, for each engine you use. Croo runs your agents on them; it doesn't
resell them. With OpenCode (Preview) the account is with the model provider
you connect, unless the model runs on your own machine. The usage view
(chapter 8) shows what each engine reports.

## Working with your crew

**Can I step in when an agent gets it wrong?**
Stop or redirect an agent at any time. One red button ends every
Power-Through window at once.

**What's Power-Through?**
A window of time in which Croo answers an agent's routine permission
prompts for you, so you aren't pressing yes twenty times in a row. It ends
on its own, or when you press the red button. It doesn't stop work, and it
doesn't change permissions you have granted inside an engine. Chapter 7.

**Can my agents check each other's work?**
Yes. Hand one agent's output to another for review, or put them in a
discussion and read the exchange. Files they hand over go through
mailboxes you can inspect, and a discussion keeps its own transcript.

**Can I bring an agent I already have?**
Yes. There's a careful hand-over procedure — config first, a structured
handoff, then verification before the old session retires — and Nova walks
you through it. Don't improvise this one; ask her.

**Can I talk to Croo — actual voice?**
Both ways. On your phone, tap the microphone and speak, and have replies
read out if you choose. Driving mode cuts the taps down; it doesn't remove
them. Chapters 4 and 9.

**What's the Playground?**
A menu of small single-page apps inside Croo. A few games ship with it, and
pages you add appear there too. An app can also put a question to one of
your agents: you switch that on per app in Project Settings, review what
will be sent, and read the answer in the app. Passage Reader is the example
that ships. Chapter 10.

## Privacy

**Where does my code go? Is it private?**
Your projects, your agents' files, and Croo's own logs and settings are on
your machine. What leaves is the work you give an agent: its prompts, and
what it reads to do the job, go to the engine you chose for that agent and
to the model provider behind it. Each engine and provider handles that under
its own terms. The exception is a model you run on your own machine.

**What else leaves my machine?**
Examples of what may leave, depending on what you switch on:

- **Telegram**, if you set it up, carries the messages and files you send
  through it, including voice notes, and any alerts you have Croo send
  there.
- **An online voice** sends the words to be spoken to the voice service. A
  local voice doesn't. Speech you dictate in Croo is turned into text on
  your own Croo machine.
- **Your location**, if you switch that on, goes with your messages to
  the agent you are talking to.
- **Playground questions** go to the agent you choose, with the snapshot
  you reviewed, and so to that agent's engine and provider.
- **Support reports** go to us when you send one, with their
  diagnostics, after you have read both.
- **Local AI output** stays on your machine until you send it somewhere:
  to an agent, to Telegram, or to an online voice.
- **Reaching Croo from another device** carries the workspace over your
  private network.
- **Croo itself** goes out to download what you install, to check and
  recover your licence, and to check for updates.

These are examples, not a complete list. What an engine or a provider does
with what it receives is under its own terms.

**What happens to my data if I uninstall?**
Your projects are your own files in your own folders. Beyond that, be
deliberate, because four things that sound alike are different: removing
the software, retiring an agent, deleting an agent's profile, and
releasing your licence. Back up anything you need, and ask Nova what a
step will remove before you take it.

## Away from the desk

**Can I use Croo from my phone?**
Two honest ways. Telegram needs no network setup at all and puts your crew
in your pocket — Nova sets it up with you. For the full workspace on
another device, Croo supports Tailscale, a private network between your own
devices. Both are in [reach.md](reach.md).

**Is Tailscale required?**
No. It's only for opening the full workspace from another device. Telegram
needs nothing opened up at all, and at the desk Croo is complete as it is.

**Can my crew keep working while I'm away?**
Yes — agents carry on with what's in front of them, queue what needs you,
and your cues can reach your phone when something genuinely shouldn't wait.
Chapter 9.

**Is Croo exposed to the internet?**
Not in its standard configuration. The workspace is served on your machine
only (`127.0.0.1` — this computer, no other). Reaching it from your other
devices uses your own private network, and that network's access rules
decide which devices get in — see [reach.md](reach.md).

## Keeping Croo current

**How do updates work?**
Croo checks for engine updates once a day and asks before applying an
update through the Updates view. Engines can also change independently,
through their own updaters. When the Updates view shows something, plan to
apply it at the next natural pause; current is the healthy state. Chapter 11 of the manual has the why.

## When something's off

**My computer rebooted. Did I lose my crew?**
No. After a reboot, check whether the workspace is up (`croo access`) and
start it if it isn't. Once the workspace is up, run `croo doctor`. If it
advises a repair, get help before continuing. Otherwise `croo respawn`
attempts to restore your registered agents, each on its own conversation.
If Croo can't verify which conversation is an agent's, it leaves that agent
down and asks you. The full order is in chapter 12 and on
[the emergency page](cli.md).

**The workspace won't load. Is everything lost?**
Almost certainly not — the workspace being down doesn't normally take Nova
with it. `croo attach nova` in a terminal puts you in front of her
directly; from there she can usually fix the rest. The ladder is in
chapter 12 of the manual and on [the emergency page](cli.md).

**How do I report a problem?**
Easiest: ask Nova — "write up a report of what just happened, for Croo
support" — read it, and send it. She can send it from inside Croo, or you
can email it to support@croolabs.com. The by-hand checklist is in
[support.md](support.md).

**What's safe to include in a support report?**
Never passwords, tokens or key files. Send
excerpts, not whole transcripts; the exact error beats a description of it.
[support.md](support.md) has the full rules.

**Something else?**
On the website, ask Nina — the chat in the corner; she answers from what
we've published. Inside Croo, ask Nova. Otherwise: support@croolabs.com.
