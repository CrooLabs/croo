# The terminal, for emergencies

*Croo Docs · for Croo v1.1.57*

Day to day, you never need a terminal: Nova and the workspace are the
whole interface. This page is for the three days that's not true —
**the workspace won't load**, **the machine rebooted**, or **an agent
is waiting on you to recover it**. Everything here is safe to read
ahead of time and designed to be followed under stress.

Three things to hold onto before any command:

- **Your agents are almost certainly fine.** A workspace outage doesn't
  normally stop them — they keep running underneath. The commands below
  mostly just let you see that, and switch things back on.
- **Look before you change.** `croo access`, `croo ls`, `croo status`
  and `croo doctor` only inspect, and are safe at any time. Most
  commands that change something ask first, but not every one does, so
  read a command's help before you run it.
- **Leave `-y` alone.** It skips the question a command would have
  asked. Use it only for an action you have already decided on.

For everything beyond emergencies, see
[the command reference](cli-reference.md).

## Opening the terminal

Open a terminal on the machine Croo runs on and type `croo help`. It
prints a short guide to the commands, and the first block is an
emergency procedure with the exact folder this Croo lives in.
`croo help --all` prints the longer reference.

If plain `croo` isn't recognised, go to the folder Croo was installed
in on this machine — the one holding `croo.yml` and `bin/croo` — and
use `./bin/croo` instead: same commands, written as
`./bin/croo status` and so on. If this installation uses a wrapper,
use its workspace controls where it provides them. Otherwise ask
whoever installed it to use the same settings.

## Story one: the workspace won't load

First, remember chapter 12 of the manual: **if Nova is up, you don't
need the rest of this page.** Check with `croo ls` — if Nova's row
shows her alive, run `croo attach nova`, tell her the workspace won't
load, and let her do the repair. (Leave her terminal with **Ctrl-b,
then d** — not Ctrl-c, not closing the window.)

Doing it by hand is the same repair:

1. `croo access` — is it actually down? If this prints a healthy
   address, Croo is fine; open that address fresh. The problem was the
   browser tab, not Croo.
2. If it's down: `croo web status`, then `croo web start`, and answer
   its question. If status says it's running but it still won't load,
   `croo web restart` — this restarts only the workspace service, not
   your agents, and the workspace is unreachable while it does. One
   wait worth knowing: if `croo web status` says automatic recovery is
   armed, give it two minutes to fix itself before forcing anything.
3. `croo access` again — healthy address, open it, done.

If `croo` itself won't run at all: go to this machine's Croo folder,
start an installed coding agent there, and tell it: *"Read
croo-recovery.md and get croo-web back up."* That file ships inside
Croo for exactly this moment. Don't take the folder or the address
from another machine's Croo. If you aren't sure where this one lives,
the agent that installed it kept a record.

## Story two: the machine rebooted

After a reboot, look before you start anything, because some
installations bring parts back on their own. The order matters:

1. `croo web status` — is the workspace service up? If it isn't,
   `croo web start`. Restoring agents does *not* start it.
2. `croo doctor` — a read-only health check of Croo's records. If it
   advises a repair, stop and get help first: `croo doctor --fix`
   rewrites Croo's records, and it is a step for Nova or for support
   to take with you, not a routine one.
3. `croo respawn` — attempts to bring your registered agents back,
   each on its own conversation. Agents already running are skipped.
   An agent whose conversation can't be verified is left down with an
   alert. Don't add `--allow-fresh` to hurry it: that flag can replace
   a missing history with a blank start.
4. `croo ls` — confirm the crew. Nova may have been down like everyone
   else until this point; once her row shows alive, she can take over anything
   that's left. Any row saying **"awaiting operator recovery"** —
   that's story three.

## Story three: "awaiting operator recovery"

Sometimes Croo finds an agent's conversation but won't resume it
without you — that refusal is deliberate, because resuming the wrong
conversation is worse than waiting. You decide, with evidence:

1. `croo session status` — which agents can resume, and which wait.
2. `croo session verify <name>` — a read-only preview of the evidence
   for that agent's conversation. It can show private text from the
   conversation, so mind who is looking at your screen.
3. `croo session recover <name>` — shows you what it found, then
   `croo session recover <name> --accept` if the conversation shown is
   genuinely that agent's, or `--reject` if it isn't. Plain `recover`
   never launches anything on its own.

If you aren't sure the conversation is the right one, don't accept it.
Ask Nova, or write to support.

The last resort, only when a conversation is truly gone and you've
decided to accept that: `croo start <name> --fresh` starts the agent
on a **new, empty conversation** — same name, profile, engine and
model. It is a deliberate fresh start, not a repair: the old
conversation isn't deleted, but the agent no longer continues it.

## The commands, in one place

| | |
|---|---|
| `croo help` | A short guide, starting with the emergency procedure. `croo help --all` is the longer reference, and `croo help <command>` explains any one command. |
| `croo access` | Is the workspace up? Prints the address and health. |
| `croo ls` / `croo status` | Every agent and its state / a one-line summary. Works even with the workspace down. |
| `croo attach <name>` | That agent's own terminal, workspace not needed. Leave with Ctrl-b, then d. |
| `croo doctor` | Read-only audit of Croo's records; advises, and changes nothing. Its `--fix` form rewrites records and is for assisted recovery. |
| `croo web status` / `start` / `restart` | The workspace service itself. Status only looks. Restart touches only the service, never agents. |
| `croo stop <name>` / `croo start <name>` | Pause an agent and bring it back on the same conversation. Stop interrupts, so let work settle first. |
| `croo respawn` | After a reboot: attempts to bring your registered agents back, each on its own conversation. Skips agents already running and leaves unverified ones down. Doesn't start the workspace — check that first. |
| `croo heal` | One recovery pass for registered agents whose session died unexpectedly; agents you stopped are skipped. `croo heal --dry-run` shows what it would do. Some installations run this pass on their own; don't count on it. |
| `croo session status` / `verify` / `recover` | The "awaiting operator recovery" path — story three. |

Anything not on this page isn't emergency equipment. Some of it is
yours to use day to day, and some is Nova's tooling, where a few
commands can discard a conversation if used casually.
[The command reference](cli-reference.md) says which is which. When in
doubt: attach Nova and ask, rather than experimenting in the terminal.

## If none of this worked

That's what support is for — see [support.md](support.md): what to
collect, where to send it, and what to expect back. Collecting takes
minutes, and nothing in this situation gets worse by waiting.

Back inside Croo? Then the terminal's job is done. Just ask Nova.
