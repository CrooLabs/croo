# 9 · Croo away from the desk

*Croo Operator's Manual · for Croo v1.1.57*

**The one thing to know: the crew keeps working when you leave — and
your word can still reach them.** Croo follows you two independent
ways, and they're worth telling apart from the start.

## Your phone, two ways

- **The Croo web client** — the workspace itself, in a layout built
  for phones. The full check-in: see your agents, read replies, speak,
  listen, answer. Because your phone is talking to your machine, this
  branch needs your machine reachable first — that's its own short
  doc, [Reach Croo from anywhere](../docs/reach.md), and it's worth
  doing early.
- **Telegram** — a lightweight line to your crew through the Telegram
  app you already have. No network setup at all: the connection goes
  outward from your machine to Telegram, so it works from anywhere
  the moment it's set up.

Use either, or both: the web client when you want the workspace in
your pocket, Telegram when you want your crew in your messages.

## The web client

Croo's phone layout: an agent picker, the chat, a message bar with
quick actions for attachments and drafts, and question cards you can
answer with a tap. Open it in the phone's browser and add it to your
home screen — it behaves like an app from then on. It's deliberately
simpler than the desktop: on the phone you're checking in and giving
your word, not conducting the whole operation.

When you do want everything, switch between Mobile and Full with one
tap under Display. Reset puts it back to automatic. The agent menu on
the phone keeps to the essentials — Mailboxes, Model and Effort, the
agent's voice, Macros — and the rest stays in the Full interface.

What the web client does on the phone:

- **Talk instead of type.** Tap the microphone and speak. The recording
  goes to your Croo machine and is turned into text there, once voice
  input is set up. It isn't sent to a transcription service. The text
  comes back as a draft: you read it, then send it. English only for
  now. If transcription isn't available at that moment, the recording
  is kept and retried, with Retry and Discard beside the microphone.
- **Hear the reply.** A button reads out an agent's latest reply.
  Ordinary prose is read as written; long or structured replies may be
  shortened or prepared for speech, and some can't be read at all. You
  choose each agent's voice: one of Microsoft's online voices, or a
  local voice on supported Macs. An online voice sends the words to be
  spoken to the voice service; a local voice keeps them on your
  machine.
- **Driving mode.** A setting for when your eyes are busy. Tap to
  record, and tap again to finish. Once your words appear, the message
  sends after three seconds unless you tap the microphone during the
  countdown to cancel. Replies are read out if you choose. It still
  takes taps, so think of it as fewer glances, not none.
- **Share where you are, if you want to.** You can send your phone's
  location with your messages to the agent you're talking to. It is
  off by default, and it goes only while you have it switched on.

Two things worth knowing on a patchy connection: the pane you have
open loads first and offers Retry if it stalls, and a draft you were
typing survives a reload of the same tab.

The same caution applies as at the desk (chapter 4): a card appears
only for a question Croo recognises, and a sent answer is not a
confirmed one.

## Telegram

Ask Nova to set it up — she walks you through it step by step, until
the first message lands on your phone.

From then on, your Telegram chat is a line to the crew:

- **`/bind jack`** — talk to Jack directly: ask for status, send the
  next instruction, answer his questions. Names aren't case-sensitive.
  **`/unbind`** stops your ordinary messages going to an agent. They
  are still Telegram messages, kept by Telegram like any others.
- **`/status`** — the agent list at a glance. **`/pending`** — the
  requests still waiting.
- **Answering a question.** When Croo can offer a live choice it
  recognises, the question arrives with its choices: tap one, or use
  **`/answer`** with its number. Not every prompt can be answered
  here. Some are shown for your information only, and forms with
  several questions need the agent's pane.
- **`/cancel`** stops Croo waiting for the agent's reply to a request
  you sent. It does not stop the agent's work.
- **`/voice on`**, **`off`** or **`auto`** — spoken replies. You can
  send a voice note too: it travels through Telegram and is turned
  into text on your Croo machine.
- **`/powerthrough`** — routine approvals handled for five minutes,
  from wherever you are. **`/powerthrough off`** ends it early.
- **`/help`** — the full list.

Approving from the phone comes by two separate routes:

- **Inside a request you sent.** In your Telegram conversation with a
  Claude agent, when Croo can match an approval to your request, it
  offers Allow once or Deny as part of that request. There is nothing
  extra to switch on.
- **Blocked-agent alerts.** A separate switch, off by default.
  Telegram can tell you when an agent is blocked and waiting: switch
  alerts on for everything, for one project, or for one agent. An
  alert by itself only tells you. It never answers or approves
  anything. If you also enable phone actions, and the chat is a
  verified private one, a notice for an OpenCode request can be
  answered Allow once or Decline.

A request you answer in Croo closes on the phone. Every other blocker
stays in Croo and waits for you there.

Files you send as one album arrive together, in order, and you are
told if only part of a delivery got through.

And the part that changes your day: when you're away, your agents and
your cues reach you here. A question that would have sat in **Waiting
for you** until evening can often be answered from the lunch queue,
and the crew keeps moving.

## What reaches you, and how to quiet it

Away from the desk, the traffic is yours to shape: which alerts follow
you, what Telegram carries, and when everything stays quiet. The mute
button silences the desk; put your phone on do-not-disturb and Croo
doesn't fight it. On the phone you can also hide the voice input and
spoken-reply controls if you never use them. The crew works either
way — what you're choosing is when to be told, not whether they
continue.

Inside Croo? Just ask Nova.
