# The orchestrator

[All topics](README.md) · [Glossary](glossary.md)

_Let one identity manage the others for you, in jobs you start, with limits you set._

The [orchestrator](glossary.md#orchestrator) is one identity you pick to manage the hub for you. You give it a job ("ask the others whether
the reminder went out, then tell me"), and it checks on your other identities, asks them things and passes the
answers back. It works under you: it is not a second owner.

## The Teamwork page

**Teamwork** is on the left column once you have two identities (a link opens it before then too). It has
four sections:

- **Teamwork → The team**: every identity, with what it is (a Hologram Companion or an AI identity), its brain,
  whether it has a Discord bot and how it is now. Click a name to open its page.
- **Teamwork → The orchestrator**: who holds the role, its limits and its jobs (below).
- **Teamwork → Unsafe mode**: see [Unsafe mode](07-unsafe-mode.md).
- **Teamwork → Places**: every Discord server and channel your bots are in, and where each
  identity answers there (see [Channels (Put your identity on Discord)](08-put-your-identity-on-discord.md#channels)).

## You'll need

- An identity with a Claude or ChatGPT brain. The free brains and the personas cannot use tools well enough, so
  the role is refused for them.
- Your passphrase, if the hub has one. Without one, a Yes/No window opens on this PC.

## Make an identity the orchestrator

1. Open **Teamwork → The orchestrator** and pick the identity. (The identity's
   **What it may do** tab points there.)
2. Press **Make … the orchestrator…** and type your passphrase (or answer the window on this PC).
3. Set its limits on the same card if you want them tighter.

A hub has one orchestrator. Making another identity the orchestrator moves the role, and the old one's open jobs
end.

## Start a job

Ask the orchestrator in the Chat tab, from your phone, or on Telegram. Each request is one job. On Discord a job
can start only while [Unsafe mode](glossary.md#unsafe-mode) is on.

## What it can do, may only ask for, and never does

- **Does at once:** reads the hub's status, asks your other identities and your coding sessions, notes things in
  memory, and changes a few simple settings.
- **Asks you first:** messages to other people, Discord posts, most settings, and anything after it read someone
  else's words (a web page, an email, a quoted message) or your private notes, including a question for a coding
  session. These are approvals like any other.
  Each one says which job asked for it: when you started the job (with the day, if it was not today) and where.
- **Never:** keys, spend caps, the allow list, passphrases, pairing, restores, or its own role. Money moves are not
  offered to it unless Unsafe mode is on.

## Passing on your requests to your other identities

When you ask one identity to have another one do something ("Nova, ask Mia to message Sam that dinner is at 8"),
the other identity normally answers that it only acts on what you ask it directly. It will answer a question that
is passed on, but it will not send or post anything.

The orchestrator can be allowed to pass on a request so that the other identity prepares it. On
**Teamwork → The orchestrator**, on the orchestrator's own card, tick **May pass on my
requests to my other identities**. It is off until you turn it on. Turning it on asks for your passphrase (or opens
a Yes/No window on this PC); turning it off asks nothing.

With the switch on:

- You type the request to the orchestrator in your own chat with it: your phone, Telegram, or your Discord DM.
- The other identity prepares the action and it **waits for your OK in the app**, on that identity's approvals.
  Nothing is sent before you approve it, also when that identity is set to act on its own. A "yes" by text does
  not approve it; the app does, or "pending" and then "yes N" from your phone.
- The approval and that identity's Activity say **asked by Nova (orchestrator)**, with the name of your
  orchestrator.
- What can be asked this way is what that identity could do for you in a chat, apart from the list below: a
  message, a reply, a Discord post or DM, a vote or a follow, adding or removing a contact, adding a token or a DAO
  to its list. Every one of them waits for your OK.
- When you approve or decline it in the app (or it is withdrawn, or nobody answers it in time), the orchestrator
  tells you in one short line where you asked, for example "Mia sent it." or "Mia did not send it: you declined."
  That line is only a notice: answering "yes" to it does nothing.

It never works:

- for money (sending tokens, allowances, a purchase), the shop, home controls, bridge codes, add-ons or settings: ask
  that identity directly. Changes on a Hologram Companion (alarms, notes, lights), removing a memory, registering a name and
  clearing the order history count as settings here and are not passed on either;
- from an identity that is not the orchestrator, or while the role is suspended;
- from a guest, a server channel, a line said aloud at a Hologram Companion, a connected app or an outside AI;
- from a message you forwarded, quoted or sent with a picture, an edited message or a reply on Discord, or a chat
  that has just read someone else's words (an inbox, a web page): the request is then passed on as a question only;
- from one identity on to a third: the identity that was asked never passes the request further;
- to remove a contact that is paired as your own phone or account: remove that one yourself;
- after another identity's answer that drew on someone else's words came back through the orchestrator ("Mia
  says: …" after she read an inbox or a web page): the next request from that chat is passed on as a question only;
- because a message says so. "Nova asked me to…" written by anyone changes nothing: the hub decides from who sent
  the message and how it arrived, never from its words.

### When the other identity read someone else's words

The rules above are about your chat with the orchestrator. The identity that prepares the action may itself read
something while it works: its inbox, the Activity, a web page. Its action then still waits for your OK, and the
approval starts with a warning in the hub's own words, before the action, for example: "Mia read your inbox before
preparing this. Check who it goes to and what it says." The same warning is in that identity's Activity and in the
answer you get where you asked. Read who the message goes to and what it says before you approve: what the identity
read may have steered it. From your phone such an approval can be answered only from the numbered list ("pending",
then "yes N"), and only when the list shows the warning and the whole action; a long one is approved in the app.

The one line that tells you how it ended ("Mia sent it.") is not sent in your quiet hours: it is kept and said when
they are over (for a day at most; a restart of the hub forgets it).

Turning the switch off, removing or moving the role, or deleting the orchestrator withdraws what is still waiting,
and Activity says why. If the role is suspended (its brain was switched to one that cannot use tools), the switch is
turned off too and stays off when the role resumes: turn it on again yourself. A contact saved this way is saved
as a friend, and the approval says so. If the identity asks for one more action after you approved the first, that
one waits for its own OK and is withdrawn with the switch like the first. A request that was on its way when you turned the switch off is answered as a question
only.

## Limits

Each job has a longest time, a number of back-and-forth steps, a cost per job and a cost per day. A job stops at
the first limit it reaches and you get one line saying so. The identity's own monthly budget still applies.
Raising a limit asks for your passphrase again; lowering one does not.

However a job ends (a limit, "stop all writes", **End this job**, removing the role), whatever it asked you to
approve and you have not approved yet is withdrawn, and Activity says why. An approval of a job that has ended can
no longer be approved, from the app, your phone or Discord ("that job has ended"); you can still decline it. A job
that is waiting for your answer to one of its approvals stays open until you answer or it runs out of time.

## Jobs

The card lists the jobs: when and where each started, its steps, its cost, and how it ended. **End this job** stops
a running job; whatever it proposed and you have not approved is withdrawn.

## Suspended

If you switch the orchestrator's brain to one that cannot use tools well, the role is suspended and its jobs stop.
The card says why. Switch the brain back to Claude or ChatGPT and the role works again.

## Remove the role

Press **Remove the role** on the card. Every open job ends at once and what it proposed is withdrawn. Deleting the
identity also removes the role, and a restored backup brings it back switched off.

## Details

Every step of a job is in Activity, named by the job and never by the words of a message. Your other identities
and your coding sessions see that a request came from the orchestrator for a job you started, never "your owner
asked".

A job never makes another identity act: what a job asks an identity is a question. Only your own typed request,
passed on with the switch above, does.
