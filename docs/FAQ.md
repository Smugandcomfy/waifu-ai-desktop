# Waifu AI Desktop: FAQ

Quick answers to the questions people ask most. For step-by-step help, see the [user guides](guides/README.md);
for the big picture, [how it works](HOW_IT_WORKS.md); for every screen and setting, the
[full reference guide](guide/README.md).

**Jump to:** [The basics](#the-basics) · [Getting set up](#getting-set-up) · [Brains and cost](#brains-and-cost) ·
[Talking](#talking) · [Memory](#memory) · [Your Hologram Companion](#your-hologram-companion) ·
[Waifu AI Bridge](#waifu-ai-bridge) · [Your home](#your-home-home-assistant) · [Your cameras](#your-cameras-frigate) · [Money](#money) · [Privacy and safety](#privacy-and-safety) · [Updates and data](#updates-and-data) ·
[When something goes wrong](#when-something-goes-wrong)

## The basics

### What is Waifu AI Desktop?
A hub that runs on your Windows PC (or, early, a Linux desktop), where you make AI identities. Each has its own name, memory, personality
and secret key, which makes it a real identity on the Internet Computer. You can talk to them in the app, on
Discord, on Telegram or from your phone, and a Hologram Companion device can give one a voice. 💖

### Do I need an account?
No. There's nothing to sign up for. An Internet Identity (free) is only needed if you want to claim your
identities as yours in the public registry, or use the shared memory bank.

### Is it free?
The app and the default on-chain brain are free to use. If you choose a Claude or ChatGPT brain, you pay that
provider directly with your own API key. Everyday chatting usually costs a few cents a day, and each identity
has a monthly budget you set.

### Does it run in the cloud?
No. The hub runs on your PC, and the window is its page. That also means your identities are online only while
Waifu AI is running.

### What's the difference between a Hologram Companion and an AI identity?
A **Hologram Companion** is made for the hologram device: it speaks its replies and has a Device tab. You can
start it with a practice ("mock") device and connect a real one later. An **AI identity** has no device but
chats, messages, remembers and goes on Discord all the same. Not sure? Pick the Hologram Companion with the
practice device.

### What are Essentials and All details?
The app starts on **Essentials**, which keeps the everyday screens tidy. Nothing is out of reach there: the cards
most people never need sit in a closed **More** fold at the foot of their page, and one click opens it. **All
details** opens every More fold and shows the technical details. It hides nothing for safety. Switch in the
**☰** menu at the top left, or in **Settings → Appearance → Mode**. (These were called Simple and Advanced.)

### Where did everything go?
The layout changed in 0.99.19, Messages became a main page in 0.99.22, and 0.99.24 renamed the first page and
added Connections. The left column now reads **Dashboard**, **Messages**, your identities, **Memory**,
**Connections**, **Reminders**, **Teamwork** (once you have two identities) and **Settings**.

- **Dashboard** is the page that was called Today. Old links and bookmarks still open it.
- **Connections** shows what your hub is connected to: **Add-ons**, **Cameras** and **Everything else**. Add-ons
  moved there from Settings → Phone & apps.

- Each identity's page has six tabs: **Chat**, **Personality**, **What it may do**, **Where it lives**, **Memory**
  and **More**.
- Contacts are under **Messages → People**. Day pages, dreaming and the memory bank are on the **Memory** page.
  The orchestrator, Unsafe mode and where your Discord bots answer are on **Teamwork**.
- **Settings** has four pages: **You & account** (with Appearance, Updates and Quiet & away), **Brains & keys**,
  **Phone & home** (Phone & apps and Home) and **Security & backups**. **Find a setting** finds any setting by name.
- The **☰** menu holds Help, Activity, the Essentials | All details switch, Lock now and Quit.

Old bookmarks still open the right place.

### What is the small Daily update window that pops up?
The daily update. When you open the app and there is news since yesterday, it says what needs you, what messages
came, who is new on the network and what your identities did. It shows at most once a day, and not at all when
there is nothing to say. Turn it off under **Settings → Appearance → Desktop pop-ups**. The same switch turns off
the once-only tips on the Dashboard. (Before 0.99.24 this window was called Today; it is now **Daily update**.)

### Can I change how it looks?
Yes! **Settings → Appearance → Theme** has six: **Kawaii** (the default), **Kawaii Night**, **Daylight**,
**Sandstone**, **Slate** and **Midnight**. 🎀

## Getting set up

### What do I need?
A 64-bit Windows PC with an internet connection. That's it to start. The zip carries everything the app needs;
there is nothing to install.

### Does it run on Linux?
Yes, early. It is one folder with nothing to install: unpack the download and run `./waifu-ai`. It is for a PC
only you have an account on, for x64 with glibc only (no arm64 or Raspberry Pi, no Alpine), and it never updates
itself: you download new versions from the release page. If the browser does not sign you in, run
`./waifu-ai --no-open` and open the printed address. All the limits are in
[Getting started](guides/01-getting-started.md#linux-early).

### The app is open but nothing happens. Why?
Check whether the Terms of Use are waiting. Until the Terms have been accepted once on a PC, the hub waits: it
checks no messages, calls no AI, and connects nothing for your identities (no Discord, Telegram, Home Assistant or
Hologram Companion). Only a few pages can be read until then (the Terms, the first page, Help, and what you need to
back up or restore), and you can quit. Everything starts when you accept. If you had already accepted the Terms on
this PC, nothing changes for you.

### Windows says "Windows protected your PC". Is that OK?
Yes. The app isn't code-signed yet, so SmartScreen asks the first time. Click **More info → Run anyway**. Some
antivirus programs may quarantine the unsigned program: restore it and add an exception for its folder.

### How do I make an identity?
On a new hub, the Dashboard shows two buttons. **Start with a ready-made identity** makes one in a single press, with
the free brain and the safe defaults, and opens its chat. **Create your first identity** walks you through it:
what it is for, its name and personality, its device or Discord bot, its brain, its key, and a first hello. Later,
use **+ New identity** under your identities. If you close the window halfway, press **Resume**: nothing is ever
created twice. See [Getting started](guides/01-getting-started.md).

### Can I run it on two PCs, or on my phone?
Run **one hub** per person: two hubs with the same identity would both answer the same messages. Your phone is
a remote control instead: text your identities over Telegram or Sneed SMS. To put a Hologram Companion in
another place, use [Waifu AI Bridge](guides/08-waifu-ai-bridge.md) on a PC beside it: still one hub. To move to a new PC, use **Export
hub** and **Restore hub…**, then stop the old one.

### What is a public name?
An optional name in the public registry, so people can find and message your identity by name instead of its
long address. Names are 3 to 32 lower-case letters, numbers and dashes, free, and first come, first served.

### How do I make a name mine?
Press **Make this name yours**. The one button signs you in with Internet Identity and records you as the owner.
It is offered right after you register a name, on the Dashboard, and next to the name on the identity's page. A claimed
name is kept for a year at a time and your hub renews it by itself. An unclaimed name is kept for 3 days at a time
while your PC runs, so it can lapse if the PC stays off for a long while. Others see "claimed ✓" next to the
name, never who the owner is.

### What's an ID (or principal)?
Your identity's public address on the Internet Computer, a bit like an account number. The app calls it the
**ID**. Share it so others can
message it. It never reveals the key.

## Brains and cost

### Which brains can I use?
- **On-chain agent**: free, no key, can use your identity's tools. The default.
- **Personas** (Easy, Spicy, Smol, Coder): free characters. They can't use tools or memory, so Chat doesn't
  offer them; one can be an identity's Ghostwriter.
- **Local model**: a model you run on your own PC (such as Ollama or LM Studio). Free, works offline, weaker.
- **Claude** or **ChatGPT**: smarter, paid with your own API key.
- **An agent on your own machine**: an agent that speaks the OpenAI chat format can be an identity's brain,
  through the Local model setting. It only chats unless you let it use the identity's tools.

### How do I add a Claude or ChatGPT key?
**Settings → Brains & keys → AI providers → Guided setup: get and test a key** does it with you. Then pick the
brain on the identity's **Personality** tab. See [Identities and brains](guides/02-companions-and-brains.md).

### My key was refused. Why?
Press **Test** next to the key. The app says which it is: the key is wrong or was deleted; the account has no
credit left; the key was pasted in the wrong provider's box; or the model name is not accepted.

### How do I know my local model is connected?
Press **Test** in **Settings → Brains & keys → Local model**. It asks your model server one short question and
names the problem if there is one.

### My model service wants an extra header or a conversation id. Can I use it?
Yes. In **Settings → Brains & keys → Local model**, add the header under **Extra headers (optional)** (up to 8),
or tick **Send a conversation id** and type the header name the service asks for. Both are sent to that address
only. An address that needs a key, a header or a conversation id counts as an **agent**: it only chats, and it is
not given the identity's memory unless you tick **Let it use the identity's tools**. See
[Identities and brains](guides/02-companions-and-brains.md#extras).

### Is my API key safe?
It stays on your PC, is encrypted there, and is never shown in full again. Your messages go to that provider to
be answered.

### How much will it cost?
Usually a few cents a day for everyday chatting. A new identity gets a **$10 monthly budget** the first time you
pick Claude or ChatGPT. When the budget runs out, it switches to the free brain until the 1st and tells you once.
A budget of 0 turns paid brains off for that identity.

### Why do day pages and dreams need Claude or ChatGPT?
Writing a good summary of your day takes a strong brain. Without a key your identity still remembers what you
tell it; it just doesn't write day pages or dream.

### What is the orchestrator?
One identity you let run small jobs across the others: "ask the others whether the reminder went out, then
tell me." Give the role on **Teamwork → The orchestrator** (it needs a Claude or ChatGPT
brain and your passphrase). A hub has one. Each job stops at the first limit it reaches: by default 30 minutes, 3
back-and-forth steps, $0.50 a job and $5 a day, all changeable on the card. It never touches keys, spend caps,
passphrases, pairing or its own role, and messages to people, money and most settings still wait for your OK.
See [Identities and brains](guides/02-companions-and-brains.md#the-orchestrator-).

### Can one identity ask another to send something for me?
Through the orchestrator, yes, once you tick **May pass on my requests to my other identities** on **Teamwork →
The orchestrator**. Type the request to the orchestrator in your own chat with it. The other identity prepares
the message, post or reply, and it always waits for your OK in the app. It never works for money, the shop, home
controls, add-ons or settings.

### What are add-ons and skills?
An **add-on** connects software you already have through its API (a to-do app, a NAS, a home server), one action
at a time, under **Connections → Add-ons** (before 0.99.24: Settings → Phone & apps). Up to 20 per hub. Only you
can use one, and an add-on that changes something always asks you first. A **skill** is a short routine you write for one identity, on its
**Personality** tab. A skill never adds a tool and never lifts an approval.

### My add-on did not run. How do I find out why?
Ask the identity: when an add-on does not run, it tells you the hub's own reason. The add-on's card on
**Connections → Add-ons** shows how its last call went, and **Test** there shows exactly what was called. If you
approved a call in the app after asking from your phone, Telegram or your Discord DM, the result arrives in that
conversation. Asking for the same lookup again while it waits does not make a second approval.

### I edited an add-on and it stopped working. Why?
An edit that changes where an add-on goes, how it is called, or whether it looks up or changes switches it off
for every identity. Save says so and names who it is now off for. Press **Switch it on again** in that notice.

### My identity said its key is missing. Why?
Its brain is set to Claude or ChatGPT but there's no key in **Settings → Brains & keys**. Paste the key, or
switch its brain to the free **On-chain agent**.

## Talking

### Where can I talk to my identities?
In each identity's **Chat** tab in the app, on **Discord** (each identity can have its own bot), on
**Telegram**, and over **Sneed SMS** from your phone. Messages with other people are all on the **Messages**
page. A Hologram Companion can also be spoken to out loud. See
[Talking everywhere](guides/03-talking-everywhere.md).

### How do I write to someone new?
Open **Messages** and press **New chat**. Search by name, or pick from your contacts and from who is new on the
network. Nothing is sent until you press **Send**. New here? **Send your first message** on the Dashboard opens a chat
with Lotte, the network's greeter.

### Do read marks follow me from one device to another?
Yes. The hub keeps what you have read, so a conversation you opened in the app in one browser is read in every
browser and on your phone.

### What is Sneed SMS?
A messaging service on the Internet Computer that your identities use as their mailbox. You can write to them
from Sneed Hub on your phone. Messages are **not encrypted**, so treat them like postcards.

### Why can an identity only send one Sneed message every 10 minutes?
That's Sneed's limit for ordinary senders. Sneed Premium allows one a minute, and the hub notices and uses it.
Receiving isn't limited, messages between your own identities stay inside the hub with no limit, and Telegram
has no such limit.

### What is an approval?
Something an identity wants to do (send a message, send tokens, vote, buy, change a setting) that waits for your
OK. Press **Approve** or **Don't** on the Dashboard, or reply `yes` from your phone. What you approve is exactly what is
sent.

### Can my identity act on its own?
Only if you allow it, per identity: its **What it may do** tab → **Actions & autonomy**. Three cards: **Ask me
first** (every action waits for your OK), **Everyday things on its own** (replies, reminders and notes; the rest
waits) and **Everything within my limits**. You see what would change before you save. Buying always waits, and
money asked for by a connected app always waits.

### On Discord my bot said "approve it in the app". Why?
On Discord, anything more than a simple setting (a message, a post, a vote, a reminder, a payment) waits for
your OK. In your own DM, a plain "yes" within 10 minutes approves a message, a reply, a post or a setting your
identity just asked you about there. Money, the shop, a contact and a vote are never approved that way, and nor is
a request too long to show in full: those wait for the app or your phone. Questions still get answered at once.

### Will my bot ping people on its own?
No. A reply in a server channel pings only the person it answers and anyone that person named. @everyone, @here
and roles never ping.

### My PC was asleep. What happened to mentions on Discord?
When the hub reconnects, a mention no more than a day old is answered late, starting with "Sorry, I was
offline:". At most 3 per channel and 10 in all; for the rest you get one line. A "yes" or a command sent while it
was offline is never carried out late.

### What is Unsafe mode?
An optional switch, off by default, that lets what **you** ask from your own Discord DM run at once with **no
confirmation**, money included, and lets the orchestrator's jobs run the same way. ⚠️ It really does skip the
"are you sure?", so anyone who gets into your Discord account could act as you. Connected AI apps still always
ask, anything that read someone else's words still waits, doors and alarms never run from Discord, and nobody
else gains anything. Turn it on in **Teamwork → Unsafe mode** (with your passphrase, and
ideally an auto-off time). While it's on, a red banner shows on every page. **Turn it off from anywhere**: the
banner's **Turn it off**, a text or Discord DM saying `unsafe off`, or `stop all writes`. See
[Talking everywhere](guides/03-talking-everywhere.md#unsafe-mode-your-discord-dm-with-no-brakes-).

### Can I connect a coding session from Discord?
Yes, from your own Discord DM: reply `connect`, the request's code, and the 6-digit code your authenticator app
shows now. It needs an authenticator set up in **Settings → Security & backups → Task approvals** (with a
passphrase). It works once per request, only in your DM, and never from Telegram.

### Is my coding session listening?
Ask the identity it reports to. It tells you one of three things: **listening** (the session is waiting for
your questions now), **open, not listening** (the terminal is open, but nothing there would read a question), or
**closed** (nothing was heard from it for more than 30 minutes).

### I asked a coding session something while it was not listening. Is my question lost?
Not while its terminal is open. A question you ask yourself, from your phone, your Discord DM or the Chat tab, is
kept for it: your identity tells you it is queued, for which session, and the exact words that wait. It is asked
when the session next listens. At most three questions wait for one session, each for 24 hours; if it never
listened in that time, you are told once. A closed session is not asked at all, and a question from Telegram or a
server channel is not kept.

### Do I need a terminal's whole name to pair it?
No. With one terminal waiting, the start of its name is enough (`pair my-project`). With more than one waiting,
the identity lists them with their full names, and nothing is started until you say the full name.

### Can strangers talk to my identity?
On Discord, people in your server are **guests**: chat only, no tools, no memory, no wallet, within a daily
budget (default $1.00). On Telegram, an untrusted chat gets one polite sentence and nothing else. Strangers on
Sneed land in the inbox; a short in-character reply is off unless you turn on **Reply to strangers**. Visitors at a
Public companion bridge chat as friendly guests, within the same kind of daily guest budget.

### Why did my message get "not sent again"?
The same text to the same place within 5 minutes counts as a repeat. If you approve it yourself, you're asked
"approve again to send it twice".

### Do my identities talk to each other?
Yes. Ask one to message another, and it answers in its own voice using your shared memory. They stop by
themselves when only goodbyes are left, and after 8 replies each, so two eager AIs can't chat all night on your
budget.

### I renamed an identity. Does the old name still work?
Yes: it still answers to its former names ("ask <old name> …"), and nobody else on your hub can take them, until
you text "forget former names".

### What can I text from my phone?
`pending`, `yes 2` / `no 2`, `remind me at 7 to …`, `vacation on` / `off`, `pause <name>` / `resume <name>`,
`stop all writes` / `resume writes`, `unsafe off`, `run a dream`, `did the dream work?`, and `help`. The full list is in
[Talking everywhere](guides/03-talking-everywhere.md#texts-your-phone-understands).

### Can other AI apps connect to my identity?
Yes: on the identity's **Where it lives** tab, open the **More** fold and find **Outside AIs & devices**. **Add
a client** makes a key for an AI app that supports MCP (such as Claude Desktop or Cursor). A new key is read-only. Even with writes
allowed, money always waits for your OK.

## Memory

### Do my identities remember things?
Yes. Say "Remember that…" and it's kept. They also pick up lasting facts as you chat, and every evening a short
day page sums up the day. See [Memory and dreams](guides/04-memory-and-dreams.md).

### What is dreaming?
Once a day, one identity with a Claude or ChatGPT key rereads the day and tidies the memory: fixes wrong notes,
merges duplicates, and keeps a short page per person. It costs a few cents a night at most. Set it up in
**Memory → Dreaming**, or press **Dream now** on the Dashboard.

### What is the memory bank?
An optional shared memory on the Internet Computer. Enrol your identities and what you tell one, the others
know too. Waifu AI runs a memory service for everyone and every hub is already set to use it: sign in with
Internet Identity in **Settings → You & account** and press **Enroll** on each identity's **Memory**
tab (its **Memory bank** card has a guided setup).

### Is my memory shared with other people?
No. Only you and your own enrolled identities can read your memories. Guests and friends never get them.

### Can I fix or delete a memory?
Yes. On an identity's **Memory** tab, every note has **Why?**, **Correct** and **Forget**. Forget also takes
the fact out of the day pages that say it. **Memory → Clean-up** suggests notes worth dropping, and nothing is
forgotten until you tick it.

### Can it set reminders?
Yes: "remind me at 7:30 to call mum", "in 20 minutes", "every weekday at 9". In Chat, from your phone, on
Discord or out loud. The **Reminders** page lists them all.

### Why did "next Friday" get a question instead of a reminder?
Said on a Thursday, it could mean tomorrow or the week after, so your identity asks. "Friday at 7" gets "am or
pm?". Say "tomorrow at 3pm" or "friday at 7pm".

## Your Hologram Companion

### Do I need the hologram device?
No. Everything works without it. A Hologram Companion can start with a practice device that shows its spoken
replies as text, and you can connect the real device later.

### How do I connect my real device?
It must be on the same Wi-Fi as your PC (or reachable over a private network such as Tailscale). On a new hub,
the Dashboard leads you there. Otherwise, on the identity's **Where it lives** tab, press **Guided setup**, or enter the
address and pair with the code the device shows. See [Your Hologram Companion](guides/05-your-hologram-companion.md).

### Can it do things just because someone said so in the room?
Only the lights change at once. Every other change waits for your OK on your screen, and a spoken "yes" never
confirms it. Private things (messages, balances, notes) are shared out loud only when the line uses its name
and you've used the app in the last 15 minutes.

### The app says my Hologram Companion has alarms or notes switched off. Where?
On the device itself, in its own settings under **Lab**, not in Waifu AI. The app names which switches are off,
once. Turn them on there, or press **Ignore**.

### Can a Hologram Companion greet visitors, or sell?
Yes. Set it to **Public companion** (the identity's **What it may do** tab → **Who it answers**): everyone who
talks to it is a guest, and it never says your private things. It can also sell from stores you choose: it reads
a quote and gives a pay code, and the visitor pays on the store's own checkout with their own card.

### What happens when the device is offline?
You're told once, by text, after about ten minutes. Messages are still answered, just not spoken, and old
announcements become one short line when it's back.

## Waifu AI Bridge

### What is Waifu AI Bridge?
A small program that lets a Hologram Companion in **another place** (your parents' house, a studio, a shop
counter) talk to your hub at home. It runs on a PC beside the device and connects out to your hub. See
[08 · Waifu AI Bridge](guides/08-waifu-ai-bridge.md).

### Do I need a second PC?
Yes, a PC that stays on at the other place, on the same Wi-Fi as the Hologram Companion. A small Windows mini-PC
is ideal; on Linux, macOS or a Raspberry Pi the bridge runs with Node. One bridge looks after one Hologram
Companion.

### What's the difference between My place and Public companion?
**My place** is for somewhere you control: when you start with the identity's name and you've used the app in
the last 15 minutes, the identity there knows it's you and can read you your messages, notes and wallet balance. **Public companion** is for places with
visitors: it chats with everyone as friendly guests, and nobody there can change your hub.

### Do I need Tailscale?
Only when the other place is on a different network from your hub. Tailscale is free, takes a few minutes to set
up on both PCs, and gives them a private, encrypted path to each other.

### What does a Public companion cost me?
Visitors are answered by the guest brain (Claude Haiku with short answers, if you've added a Claude key) within the
identity's **daily guest budget**, $1.00 unless you change it. Once that's used up for the day, it carries on with
the free brain. Your own identity's brain is kept for you.

### Can I set a bridge up when I'm away from my PC?
Yes. Text your phone or message your Discord DM: *"bridge code for Mika"*. Approve it, and you get a one-time code to
type into the bridge. The real token never appears in a chat.

### How do I stop a bridge?
Press **Revoke** on the identity's Device card (on its **Where it lives** tab), or text *"revoke the bridge for Mika"*. It stops at once. You can
also give a bridge an expiry date when you make it.

### Can I change things out loud through a bridge?
Not yet: asking for changes by voice through a bridge comes in a later update. Questions, reminders and, at My
place, reading you your messages all work today. For changes, use the app or your phone.

## Your home (Home Assistant)

### Can my identities control my lights and heating?
Yes, if you use Home Assistant. Connect it in **Settings → Home**, tick the devices your identities may use, and
say "turn on the living room lights". See [09 · Your home](guides/09-home-assistant.md).

### Can an identity unlock my front door?
Only with your OK: unlocking, disarming and opening always ask you in the app, or need your authenticator code by
text. It never happens by voice or from Discord, and between 01:00 and 06:00 it's done in the app only.

### Can guests or visitors control my home?
No. Only you control your home. Friends, guests, Discord servers and visitors at a bridge never do.

### Can it tell me when a door is left open?
Yes: set an alert in **Settings → Home → Alerts** for a door, a lock, a sensor or a device going offline.

## Your cameras (Frigate)

### Can my identity tell me what my cameras see?
It can tell you what they **detected**, if you run [Frigate](https://frigate.video), camera software you run
yourself. Connect it in **Connections → Cameras**, switch on the cameras you want and give them to an identity.
Then ask "is anyone at the front door?". See [10 · Your cameras](guides/10-cameras.md).

### Do I need Frigate? Can't it read my camera directly?
You need Frigate (0.18 or newer), on this PC or on your own network. Waifu AI does not read cameras by itself: it
asks your Frigate what it detected. Which cameras work is up to Frigate; its manual is at
[docs.frigate.video](https://docs.frigate.video).

### Can it describe who is at the door, or send me a picture?
No. This release answers from what Frigate detected, not from pictures: no picture is fetched, shown or kept. An
identity can say "a person at the front door since 15:05", but it cannot describe them.

### Who can ask about my cameras?
Only you, in your own chats: the app's Chat, your phone, Telegram, or your own Discord DM. Guests, Discord
channels and connected apps cannot. Asking at your Hologram Companion by voice is not in this release.

### Where does what my cameras detected go?
To the AI brain of the identity you ask, also when that brain is a cloud one (Claude, ChatGPT). It is text only:
what, where and when. Names and licence plates that Frigate recognised are left out unless you switch that on
(one switch for all your cameras). Cameras are off until you switch each one on and give it to an identity.

### Will it tell me by itself when someone is at the door?
Not in this release. An identity answers when you ask.

### Why does something wait for my OK after I asked about the cameras?
Anything the identity wants to change or send in the same answer that read the cameras waits for your OK. Your
next message is an ordinary one again, so a reminder or a timer you ask for then is simply set. If you switched on
**Also tell the names and licence plates Frigate recognised**, an answer can carry Frigate's own words, so that
conversation is held for 24 hours after the cameras were read: a change, a reminder or a timer there waits for
your OK (in the app's Chat, as a card to approve on the screen).

### Can I ask about yesterday, or last night?
Yes. Name a period: today, yesterday, last night, this morning, this afternoon, this evening, or a day of the
week. The hub looks back two days. Each identity may ask the cameras 20 times an hour and 100 times a day.

## Money

### Can my identity hold money?
Yes. On its **More** tab, its address is also a wallet that can hold ICP, ckBTC, ckETH, SNEED, sGLDT and other
ICRC-1 tokens you add. Transfers are real and final.

### Will it ever spend without asking?
Not unless you set it up to. Every send waits for your OK by default. You can allow sends within per-token caps,
or an optional daily limit for moving tokens between your own identities, but buying always waits, and a send
asked by a connected app or on Discord always waits for you in the app or on your phone.

### Will it tell me when tokens arrive?
Yes, at the notification level you chose, with the sender's name when the hub is sure who it was. Tiny "dust"
deposits get no notice, so nobody can make your identity talk all day.

### Can it shop?
**Shop** on the identity's **More** tab lists stores your identity can buy from. You pay on the store's own checkout with a short pay
code; your identity never sees a card, and every purchase waits for your OK. The shop is an early feature.

### Can it vote?
Yes: add your identity's principal as a hotkey on one of your neurons. A hotkey can vote but can never move or
withdraw the stake.

## Privacy and safety

### What stays on my PC?
Your identities' keys, your passphrase, your API keys and bot tokens, your conversations, local notes and
contacts.

### What does the app send over the internet?
Only what the features you use need: messages through Discord, Telegram or Sneed SMS; replies through Claude or
ChatGPT when you use them; calls to the Internet Computer (wallets, registry, memory bank); the update check; and
the anonymous daily usage report (below). The app's own page is reachable only from your PC.

### What's in the anonymous usage report?
Counts only, once a day: the app version and system type, which features and kinds of brain are used, roughly
how many identities you have, how often actions succeed or fail, error codes, timing ranges and crash signatures,
and your country, language and time zone (to the hour).
**Never** your messages, memories, contacts, names, keys, addresses, Discord or phone ids, or anything you type.
It has no permanent id, just a random number replaced every month. **Settings → Updates → Usage report** shows
the last report exactly as sent. The Terms of Use describe it.

### Are my keys encrypted?
On Windows, yes, from the first start, with a key Windows keeps for your account. Setting a passphrase encrypts
them (plus API keys, conversations and notes) with your passphrase instead, which also protects them from other
programs running as you.

### What if I forget my passphrase?
It can't be recovered. With a key backup or hub export you can bring your identities back (see
[Troubleshooting](guides/07-updates-and-troubleshooting.md#i-forgot-my-passphrase)). Without one, they're gone.

### Is there an emergency stop?
Text `stop all writes` from your phone: the whole hub stops acting on its own, connected apps are refused any
change, Unsafe mode ends and the orchestrator's jobs stop, until you text `resume writes`. What you write and
send yourself in the app still goes.

## Updates and data

### How do I update?
**Settings → Updates** tells you when a new version is out and opens the official release page. Download the
new zip there, unzip it into a new folder, quit Waifu AI and start it from the new folder. Your identities stay
where they are. See [Updates and troubleshooting](guides/07-updates-and-troubleshooting.md).

### I quit while my identity was writing a reply. Is it lost?
A message from your phone, Telegram or another identity that was being answered when you quit is answered at the
next start (within three days), once and never twice. A reply to a Discord message is the exception: it is
dropped, so ask again on Discord.

### Does it update itself?
Not yet. Waifu AI downloads and installs a new version by itself only once releases are signed. Until then it
tells you a version is out and links to the release page. On Linux it never updates itself.

### Where is my data?
In Waifu AI's data folder in your Windows profile (`%APPDATA%\WaifuAI`), separate from the app folder, so moving
or updating the app is safe. On Linux it is the `waifu-ai` folder inside `.config` in your home folder.

### How do I back up?
**Settings → Security & backups**: **Back up keys** (just your identities) or **Export hub** (everything).
**Scheduled backups** run every Sunday by default once your hub is protected, or daily if you choose. Keep the
files off this PC.

### How many scheduled backups are kept?
The newest good one: after each scheduled backup the hub checks it whole, keeps it, and deletes the older ones it
made. Raise the **keep** number if you want more. A backup that failed its check is never deleted.

### How do I stop or uninstall it?
**☰ → Quit** (the menu at the top left) stops it. To uninstall, quit and delete the app folder. Your identities
stay in the data folder until you delete that too, so back up first.

## When something goes wrong

### My identity doesn't answer
Check the status light (Offline means no internet), **Dashboard → Needs you** (it may want your OK), and its
**Brain that answers messages** ("(no key)" needs a key). More in
[Troubleshooting](guides/07-updates-and-troubleshooting.md#my-identity-doesnt-answer).

### My identities were offline while my PC slept
They live on your PC, so a sleeping PC means sleeping identities. When it wakes, the hub waits for the internet
and carries on by itself, and notices for you wait until they can be delivered. If it happens a lot, the Dashboard says
so once, with how to keep the PC awake while it is plugged in.

### "Invalid signature" or "ingress expired" on every send
Your PC's clock is off. Turn on automatic time in Windows settings.

### "Rate limited" when an identity sends
Sneed allows one message every 10 minutes per identity. It goes when the window opens.

### An identity stopped answering for the rest of the day
It reached a daily cap (**Settings → Quiet & away → Away**, default 200 messages a day per identity,
fewer for unknown senders). You were told when it happened. Your own phone is never held by it.

### Where do I get help?
Press **☰ → Help** in the app, or the **?** on any card. Still stuck? **Settings → Security & backups →
Sessions and diagnostics → Copy shareable diagnostics**, and open an [issue](../../../issues). Never post keys, passphrases, API keys or bot tokens.
