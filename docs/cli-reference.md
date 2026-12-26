# Croo command reference

*Croo Docs · for Croo v1.1.57*

Croo has a command line as well as a workspace. You rarely need it:
Nova and the workspace do the day's work. This page is for the times
you want to look something up, script a check, or understand what Nova
is doing on your behalf.

It sorts the commands into three groups:

1. **Yours to run freely** — commands that only look.
2. **Yours to run with care** — commands that start, stop, tune,
   recover, or move work.
3. **Better left to Nova** — set-up, repair, removal and anything that
   handles a credential or a licence. They are described here so you
   know what they do, not as recipes.

If something is on fire, start with
[the terminal, for emergencies](cli.md) instead. It is shorter and
written to be followed under stress.

## Before you type

- **Help never runs anything.** `croo help` prints a short guide,
  `croo help --all` a longer one, and `croo help stop` or
  `croo stop --help` the detail for one command. Commands with two
  words work the same way: `croo help web status`.
- **Start by looking.** `croo access`, `croo ls`, `croo status` and
  `croo doctor` change nothing.
- **Not every change asks first.** Most do. Read a command's help
  before you run one you haven't used.
- **Leave `-y` alone** unless you have already decided on that exact
  action. It skips the question the command would have asked.
- **Help is a description, not a test.** It tells you what a command
  accepts. It doesn't prove the thing will succeed on your machine
  today.

### Reading the examples

Words in capitals are placeholders. Replace them; don't type them.

| Placeholder | Means |
|---|---|
| `NAME` | an agent's session name, as `croo ls` shows it |
| `PROJECT` | a project name, as `croo projects` shows it |
| `FILE`, `PATH` | a file or folder of your own |
| `ID` | an id printed by the matching list command |
| `[--flag]` | optional |

Use the full session name when a short one could mean more than one
agent. In a terminal, quote paths or text that contain spaces. The
examples below use a made-up project, Shop Site, and a made-up agent,
Jack.

### Three places to type

- **A terminal.** Everything on this page works here.
- **Plain `croo`**, with nothing after it, opens a crew view in the
  terminal: `j` and `k` move, Enter attaches, `r` refreshes, `q` quits.
  Avoid `K` and `x` there. They are a low-level kill that drops the
  agent's link to its conversation.
- **The croo tab** at the bottom of the workspace runs these commands
  too, and the `croo` prefix is optional there: `ls`, `help stop`. It
  is not a terminal. It splits what you type at every space and
  doesn't understand quotes, so use a real terminal for topics and
  paths with spaces, for anything that asks you questions, for
  `attach` and `split`, and for pipes.

### Two files

Both live in your Croo folder.

- `croo.yml` is your configuration: projects, agents, hosts.
- `.croo-state.json` is Croo's own record of who is running and on
  which conversation. Never edit it by hand. `croo doctor` is the tool
  for that.

## 1. Yours to run freely: looking

None of these changes anything.

### The crew

| Command | Tells you |
|---|---|
| `croo ls` | every agent: engine, host, idle time, state |
| `croo ls --project PROJECT` | one project's agents |
| `croo ls --host HOST` | agents assigned to one working host |
| `croo ls --all` | also terminal sessions Croo doesn't manage |
| `croo status` | a one-line summary of the fleet |
| `croo projects` or `croo project list` | registered projects, with a dot for each agent showing whether it is live |
| `croo agent list [PROJECT]` | configured agents, plus any started ad hoc |
| `croo hosts` | registered working hosts |

### The workspace and the installation

| Command | Tells you |
|---|---|
| `croo access` | whether the workspace is up, and the address to open |
| `croo web status` | health, whether it is meant to be up, and whether automatic recovery is armed. In a script, read the health it reports: the command can exit cleanly while the workspace is stopped or degraded |
| `croo web access` | whether the access credential for other devices is present, and the secure address. It never shows the credential |
| `croo license status` | your entitlement and seats |
| `croo onboarding status` | where Nova's setup has got to, and what it is waiting for |
| `croo awake status` | your saved keep-awake choice, and whether idle sleep is being prevented (Mac) |

### Health and conversations

| Command | Tells you |
|---|---|
| `croo doctor` | an audit of Croo's records and each agent's protections. Read-only without flags |
| `croo session status` | which agents can resume on their own, and which wait for you |
| `croo session verify NAME` | the evidence for an agent's conversation. Launches nothing |

Two cautions. In `croo doctor`, an "unknown" protection reading means
unknown: it is proof of neither protection nor free access.
`croo session verify` can print private text from the conversation.

### Engines, voice and the local AI

| Command | Tells you |
|---|---|
| `croo opencode check` | which OpenCode Croo would use for Nova, and what she still needs |
| `croo opencode models NAME` | the providers, models and variants available to an OpenCode agent. Not proof of what it is running at this moment |
| `croo opencode connections NAME` | saved connection ids and methods. Never keys |
| `croo ai status` | whether your hardware suits the local AI, and its current state |
| `croo listen status` | whether voice input is set up and working |
| `croo notify status` | what reach is set up, Telegram and read-aloud. Never prints the token |

### Cues, support and storage

| Command | Tells you |
|---|---|
| `croo cue list` | every cue: what the file says against what is running |
| `croo cue check [PATH]` | whether a cue file is valid |
| `croo support list` | queued and sent support tickets |
| `croo support show ID` | one ticket in full |
| `croo purge stores` | what Croo stores, how big it is, and what is over its suggested size |
| `croo purge log` | the record of what has been disposed of |

## 2. Yours to run with care

These act. Each entry says what happens.

### Watching and working directly

| Command | What it does |
|---|---|
| `croo attach NAME` | opens that agent's own terminal. Ctrl-b, then d, steps back out. That detaches you; it doesn't stop the agent |
| `croo split PROJECT` | shows a project's agents in one terminal, one above the other |
| `croo split NAME NAME` | shows only the agents you name. `--horizontal` puts them side by side |

### Starting, pausing, resuming

| Command | What it does |
|---|---|
| `croo spawn PROJECT AGENT` | starts an agent you have already configured |
| `croo stop NAME` | pauses an agent and keeps its conversation. It interrupts, so let work settle first |
| `croo start NAME` | brings a stopped agent back on the same conversation |
| `croo start NAME --fresh` | keeps the name, profile, engine and model, and starts a new conversation. Deliberate, not a repair. The old conversation isn't deleted |

`croo spawn` has more switches: a different engine, a different host,
a raw launch command, a sandbox, a named conversation to resume. Those
are Nova's. Used casually they produce an agent that isn't the one you
configured.

### After a reboot, or when something died

| Command | What it does |
|---|---|
| `croo web start` | brings the workspace up. Does nothing if it is already healthy |
| `croo web restart` | restarts the workspace service. Agents are not touched; the workspace is unreachable while it restarts |
| `croo web stop` | takes the workspace down and keeps it down. Automatic recovery is paused until you run `croo web start` |
| `croo respawn` | attempts to restore every registered agent, each on its own conversation. Agents already running are skipped, and an agent whose conversation can't be verified is left down. Its `--allow-fresh` flag can replace missing history with a blank start, so leave it alone |
| `croo heal --dry-run` | shows which unexpectedly dead agents a recovery pass would bring back |
| `croo heal` | runs that pass. Agents you stopped are skipped |
| `croo session recover NAME` | shows what Croo found for an agent it refused to resume |
| `croo session recover NAME --accept` | says the conversation shown is this agent's, and attempts a guarded resume |
| `croo session recover NAME --reject` | says it isn't. Nothing is launched |
| `croo onboarding retry` | starts Nova again after her setup failed or was stopped, keeping your licence, profiles and her conversation |

The order after a reboot is `croo web status` (and `croo web start` if
it is down), `croo doctor`, then `croo respawn`. If doctor advises a
repair, get help before running it. If you aren't certain a
conversation is the right one, don't accept it. Ask Nova.

### Tuning a running agent

| Command | What it does |
|---|---|
| `croo compact NAME` | compacts an agent's conversation where the engine supports it. It makes room. It is not an undo |
| `croo model NAME MODEL` | moves an agent to another model on the same conversation. This interrupts and resumes the agent |
| `croo effort NAME LEVEL` | sets the effort level, where the engine has one |
| `croo opencode route NAME --provider ID --model ID` | points an OpenCode agent at an exact provider and model, with `--variant ID` if you want one |
| `croo awake on` / `croo awake off` | saves whether Croo should stop a Mac from idle-sleeping while Croo is working. Off unless you turn it on, and it doesn't cover a closed lid |

`MODEL` is the engine's own model id. The Model menu on the agent
shows the models Croo supports for that engine. A model listed there
is not proof that your account may use it.

Effort depends on the engine. The levels below are the most an engine
offers, and a given model may accept fewer:

- **Codex** takes low, medium, high, xhigh or max. Changing it on a
  running agent relaunches the same conversation, after you confirm.
  The workspace holds such a change back while the agent is mid-turn.
  Don't count on the command doing the same: check the agent is idle
  first.
- **Grok** takes low, medium, high or xhigh, applied when the agent is
  idle.
- **Claude** takes low, medium, high, xhigh or max. The command sets
  the level for future starts; change a running agent from its Effort
  menu in the workspace. Ultracode is a separate switch:
  `croo effort NAME ultracode on` or `off`.
- **AGY** has no separate effort. It is part of the model's name, so
  use `croo model`.
- **OpenCode** uses `croo opencode route`, not `croo model`.

`croo compact --all` asks every eligible agent to compact. They don't
all finish together. Ask Nova before reaching for it.

### Mailboxes and deliveries

| Command | What it does |
|---|---|
| `croo inbox NAME` | lists what is waiting for an agent |
| `croo outbox NAME` | lists an agent's pending and archived output |
| `croo deliveries` | lists everything agents have delivered to you. `--seen` includes items you've acknowledged |
| `croo send NAME FILE` | puts a file in an agent's inbox and tries to tell the agent. `--no-notify` stores it without a notice |
| `croo deliver PATH` | the agent's side of a delivery: hands a file or folder to you. `--replace` overwrites an earlier delivery of the same name |

Three things about `croo send`. Always name the file: without one it
sends your latest screenshot. The file is always stored, but telling
the agent is best effort, and `send` says so when it couldn't confirm.
And stored is not the same as read.

The inbox and outbox commands only list. Archive, restore and delete
live in Mailboxes in the workspace.

### Discussions

| Command | What it does |
|---|---|
| `croo discuss NAME NAME "topic"` | starts a discussion between two agents. These are real turns on real engines |
| `croo discussions ls` | lists the last 20 discussions. `--all` lists every one |
| `croo discussions show ID` | prints a discussion's consensus. It doesn't print the exchange |

`croo discuss` also takes `--file FILE` for a written brief,
`--max-turns N`, and `--protocol crosscheck` for the stricter format
described in chapter 5 of the manual.

### Support

| Command | What it does |
|---|---|
| `croo support send` | prepares a support ticket and asks before sending. If it can't send, it queues the ticket on your machine |
| `croo support flush` | retries queued tickets. This sends them out |

Read what a ticket contains before you send it.

## 3. Better left to Nova

Nova runs these when you ask her for the outcome. They are here so you
recognise them, and so you know what to ask.

| Family | Commands | What to know |
|---|---|---|
| Removing agents | `croo kill`, `croo rm`, `croo agent remove` | `kill` drops the agent's link to its conversation. `rm` removes an agent's runtime record and can stop the agent. `agent remove` retires a configured agent, which is a different act. Some forms keep the agent's profile and some destroy it. Ask for "put Jack on leave" or "retire Jack and keep his profile", and let Nova choose the command |
| Projects and agents | `croo project add`, `edit`, `remove`; `croo agent add`, `edit` | These edit your configuration. Removing a project unregisters it and leaves its files alone. Editing a path changes what Croo records; it doesn't move files |
| Working host | `croo target` | Changes where Croo records an agent's files are worked on. It doesn't move anything |
| Conversation repair | `croo session repoint`, `croo doctor --fix`, `croo doctor --dedup` | These rewrite Croo's records. `--dedup` restarts other agents onto new conversations |
| Access repair | `croo web access --repair` | Creates the access credential only when it is missing, and may restart the workspace once |
| Licence | `croo license activate`, `install`, `checkin`, `release`, `recover`, `remove` | Activating on another machine can take over from the first. Releasing returns this machine to Free, which can put every agent except Nova on leave. Restoring a licence doesn't restart them. Never put an activation code in a command line |
| Telegram and read-aloud | `croo notify setup`, `telegram`, `voice`, `test`, `remove`, `off` | `test` really sends. `off` removes the Telegram credentials; it is not a temporary mute |
| Local AI | `croo ai setup`, `croo ai test` | Setup asks before it downloads anything |
| Voice input | `croo listen setup`, `test`, `remove` | Setup asks before it downloads anything |
| OpenCode keys | `croo opencode reuse-key` | Copies a saved provider API key to another agent that is idle and not yet connected. It is not a way to share an account |
| Clean-up | `croo purge preview`, `croo purge apply`, `croo discussions rm` | `apply` can destroy records, and `discussions rm` deletes discussions. Use Manage archive in the workspace for everyday tidying |

A good rule: if a command can remove something, connect something or
change a licence, describe the result you want to Nova and let her
choose how.

## Where next

- Something is down right now:
  [the terminal, for emergencies](cli.md).
- You'd rather not use a terminal at all: you don't have to. Ask Nova.
- Nothing here helped: [support.md](support.md).
