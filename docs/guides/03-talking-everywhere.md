# 03 · Talking everywhere

<sub>📖 <a href="README.md">All guides</a> · Guide 3 of 10 · <a href="../../README.md">Home</a></sub>

In the app, on Discord, on Telegram or from your phone: your identity is the same everywhere, and it asks you
before it does anything big. 💬

![An identity's Chat tab: the chips above the box pick a brain for this chat](../../assets/screenshots/chat.png)

Each identity's **Chat** tab has a sub-tab for each place: **Chat** (here in the app), **Messages**
(its Sneed SMS mailbox: messages from your phone, other identities and other people), **Discord** and **Phone**
(Telegram and texts from your phone). **Search** finds an earlier message in any of them. Long threads show a page
at a time, with **Earlier** or **Show more** for the rest.

## Chat in the app

1. Click your identity in the left column. Its page opens on **Chat**.
2. Pick a brain chip above the box (the first free one is fine).
3. Type and press **Send**. **Stop generating** stops a reply mid-way; your draft is kept if you leave.

**Change settings by asking.** "Rename yourself to Aria", "quiet hours 23 to 7", "set my time zone to
Toronto", "use claude", "what are my settings?". Small things happen at once; bigger ones (the brain, its
budget, its public name) wait for your yes; and keys, backups, security and payments are changed in the app
only (it tells you where).

## Messages: one inbox for all your identities

**Messages** is a main page, second in the left column. Its **Conversations** tab is one list of the messages all
your identities exchange with other people and their identities.

- **New chat** picks who to write to: a search box, then **Your contacts**, **Your other identities** and **New on
  the network**. Type part of a name, pick a row, and you're typing. With more than one identity, **From** chooses
  which one writes. Nothing is sent until you press **Send**.
- A name marked **claimed ✓** has an owner recorded in the public directory. "looks like …" warns that a name
  resembles someone you already know but is someone else.
- **Send your first message** (on the Dashboard, for a new hub) opens a chat with Lotte, the Waifu AI network's greeter,
  with a short hello already typed.
- **The send limit** shows under the message box as a countdown. A message sent while it runs is not lost: it
  shows as **waiting to send** and goes by itself.
- **Read marks follow you.** A count on a row is the number of messages you have not opened yet. The hub keeps
  what you have read, so a conversation you opened in one browser is read in every browser and on your phone.

## Approvals: you stay in charge ✅

Anything that sends a message, sends tokens, votes, buys or changes settings **waits for your OK**, unless you
allowed it. You'll see it:

- on **Dashboard → Needs you**, for every identity;
- as one line above the identity's tabs, with **Open the Dashboard** to see just that identity's;
- right in Chat, under the reply.

Press **Approve** to run it once, or **Don't** to drop it. What you approve is exactly what is sent: an
approval shows the whole text and who it really goes to. Unanswered approvals expire after a week.

From your phone: reply **yes** within 10 minutes, or text `pending` and then `yes 2` / `no 2`.

In your own Discord DM with an identity, a plain **yes** also approves what it just asked you there (a message, a
reply, a post, a setting), within 10 minutes. It never approves money or the shop. See
[Discord](#discord-) below.

Asked "did it send?", your identity gives a real answer. If you ask again for exactly the same thing while its
request still waits, no second request is made: you are shown the same one.

### What it does on its own

Open the identity's **What it may do** tab. The **Actions & autonomy** card has three sub-tabs: **Level**, **What
it may do** (the allow list and spending limits) and **History**. **Level** asks **How much can it do on its
own?** and has three cards:

- **Ask me first**: it reads new messages and suggests what to do; every action waits for your OK.
- **Everyday things on its own**: replies, reminders and notes happen on their own; everything else waits.
- **Everything within my limits**: while you use it every action runs; on its own, only what your allow list
  names. Money needs a spend cap, and purchases always ask.

Picking a card saves nothing yet. **Before you save: what changes** lists, for each kind of person (you in the
app, your phone, a friend on Discord…), every action whose answer changes. **Save** makes the change; **Cancel**
leaves everything as it was. **Customise…** holds the two finer settings the cards are made of.

A new identity starts with nothing allowed on its own. Sending tokens is never automatic until you add it and
set a spend cap, and buying always waits for you. **Starter profiles** (Conversation only, Remember and share,
Assisted actions) set these in one go, show exactly what will change, and have **Undo**. **Try this sentence**
shows who would answer a message and whether it would need your OK, without sending anything.

**Who it answers**, on the same tab, has two handy switches: **Answer my phone even when autonomy is off**, and
**Reply to strangers (in character, no tools)**, which is off for a new identity.

## Discord 🎮

Your identity can have its own Discord bot. In your server it chats with your members; in a private message
(DM) with you, it's your whole hub.

![The Discord card, before a token is saved](../../assets/screenshots/discord-card.png)

**You'll need:** a Discord account (turn on two-factor login), a Discord server you own (in Discord: **+** →
**Create My Own**; it's free), and Waifu AI running on this PC.

The Discord card is on the identity's **Where it lives** tab. It has three sub-tabs: **Set up**, **Where it
answers** and **You & guests**. **Teamwork → Places** shows every server and channel for all your bots in one
table.

**The easy way:** on **Where it lives → Discord**, press **Guided setup**. It walks you through every step and
checks each one (the token, the connection, the invite, the pairing).

**By hand:**

1. Go to discord.com/developers, press **New Application**, name it after your identity, press **Create**.
2. Open **Bot**. Add a picture if you like. Turn **Public Bot** off. Leave **Message Content** off.
3. Press **Reset Token**, confirm, and **Copy**. Never share this token.
4. In Waifu AI, on the Discord card's **Set up** sub-tab, paste it under **Bot token** and press **Save**, then **Test**. Wait until
   it says **Connected**.
5. Press **Invite to a server**, pick your server and press **Authorize**.
6. Open **Teamwork → Places** and press **Add this server** beside your identity (or **Allow #channel** under a
   channel). Until you do, the bot answers no one there.
7. On the card's **You & guests** sub-tab, press **Pair my Discord account** and send the bot the `pair …` line it shows, in a DM.
   Now it knows you're you.

**Good to know:**

- In a channel it answers when mentioned (or answers everything in a **listen** channel, which needs Message
  Content switched on in the Developer Portal). Channels are set on **Teamwork → Places**.
- Everyone else in your server is a **guest**: chat only, no tools, no memory, no wallet. **Guest limits** (on
  the card's **You & guests** sub-tab) caps their daily cost (default $1.00 a day) and their replies (20 per
  member a day).
- On Discord, anything more than a simple setting (a message, a post, a vote, a reminder, a payment) becomes an
  approval. You can always give it **in the app or on your phone**.
- **A plain yes in your own DM.** When your identity asks for your OK in your own DM with it, you can reply
  **yes** (or "ok", "do it", "go ahead", "send it") right there, within 10 minutes. It covers a message, a reply,
  a post or a setting you just asked for there. It never covers money, the shop, a contact or a vote. If two
  things wait, it asks "Which one?" and you answer "yes 1" or "yes 2". Only your own new message in your own DM
  counts: not a server channel, a reply, a forward or an edited message. Turn it off in **Settings → Security &
  backups → Approve with a plain yes in my own chat**.
- **No surprise pings.** A reply in a server channel pings only the person it answers and anyone that person
  named in the same message. @everyone, @here and roles never ping. After a post, the answer says who was really
  pinged.
- **Late answers after the PC was asleep or off.** When the hub reconnects, each bot reads what it missed. A
  message that mentioned it (or that you sent in your DM) and is no more than a day old is answered, starting
  with "Sorry, I was offline:". At most 3 late answers per channel and 10 in all; for the rest you get one line
  saying how many it missed. A "yes", a code or a command you sent while it was offline is never carried out
  late: send it again.
- A coding session asking to connect to your identity can be approved from your own Discord DM: reply
  `connect` followed by the request's code and the 6-digit code your authenticator app shows now. It works only
  in your DM, once per request, and needs an authenticator set up in **Settings → Security & backups → Task
  approvals** (it needs a passphrase). Telegram can't do this.
- Ask an identity about a coding session and it tells you one of three things: the session is **listening**
  (it is waiting for your questions now), **open, not listening** (the terminal is open, but nothing there would
  read a question), or **closed** (nothing was heard from it for more than 30 minutes).
- A question you ask yourself, from your phone, your Discord DM or the Chat tab, for a session that is open but
  not listening is kept for it. Your identity tells you it is queued, for which session, and the exact words that
  wait. It is asked when the session next listens. At most three questions wait for one session, each for 24
  hours; if it never listened in that time, you are told once. A closed session is not asked at all, and a
  question from Telegram or a server channel is not kept.
- To pair a terminal that is open and waiting you don't need its whole name. With one terminal waiting, the start
  of its name is enough: `pair my-project`, then `yes` within 10 minutes. With more than one waiting, the identity
  lists them and you say the full name.
- Money asked for in a server channel moves to your DM.
- Send the bot a picture and a Claude or ChatGPT brain can look at it. Pictures are never saved.
- The bot is online only while Waifu AI runs.

## Unsafe mode: your Discord DM with no brakes ⚠️

Normally, anything big you ask on Discord waits for your OK. **Unsafe mode** lifts
that, for **you** only: what you ask from your own Discord DM runs at once, with **no confirmation**. Messages,
settings and **money** included. So do the orchestrator's jobs for you. It's handy when you're away from your PC
and trust your Discord account. It's also exactly as risky as it sounds: anyone who gets into your Discord
account can then act as you.

**Turn it on** (only in the app): **Teamwork → Unsafe mode**. (**Settings → Security & backups → Unsafe mode**
shows whether it is on and links there.) Read both lists ("What it
lifts" and "What it never lifts"), choose **Turn it off by itself** (after 1 hour up to 7 days, or until you turn
it off), and press **Turn Unsafe mode on…**. It asks for your passphrase, or shows a Yes/No window on this PC.
You can also list Discord channels it covers, but private things (your messages, notes, balances) still answer
only in your DM.

**What it never lifts:**

- connected AI apps and devices still always ask;
- anything that read someone else's words (a web page, an email, a forwarded message, someone else's post) still
  waits for your OK;
- doors and alarms: no unlocking, disarming, opening a garage or a camera from Discord;
- nobody else gains anything: guests, friends, strangers and your other identities are treated as before;
- keys, pairing and the orchestrator role stay in the app.

**While it's on**, a red banner sits on every page, the Dashboard has a line about it, and **Activity** tags everything it
let run as **unsafe mode**. Your phone and Discord DM are told when it goes on and when it ends.

**Turn it off from anywhere:** the banner's **Turn it off**, **Turn Unsafe mode off** in Settings, a text or
Discord DM saying `unsafe off`, `stop all writes`, or the auto-off time. Turning it off never needs a passphrase.

## Telegram 📱

![Settings, your phone: trust your phone, then text your identities](../../assets/screenshots/your-phone.png)

The easiest way to text an identity from your phone, with no send limits.

The **Telegram** card on the identity's **Where it lives** tab has a **Guided setup**. Or by hand:

1. In Telegram, open **BotFather**, send `/newbot` and answer its questions. Copy the token.
2. In Waifu AI, open **Settings → Phone & apps → Telegram**, paste the token and press **Save token**.
3. Pick the **Identity that answers** and press **Test**.
4. From your phone, message the bot. It says it doesn't know you yet.
5. Back in Waifu AI, under **Waiting**, press **Trust this chat**.

Done: that chat is now you. Strangers who find your bot get one polite sentence and nothing else. One Telegram
bot per hub.

## Your phone, over Sneed SMS

Sneed SMS is a messaging service on the Internet Computer that your identities use as their mailbox. You can
write to them from Sneed Hub on your phone, signed in with Internet Identity.

1. From your phone, send one of your identities a Sneed message (to its principal).
2. In Waifu AI, open that identity's **Chat → Messages**.
3. On that message, press **Trust as my phone**.

Your phone is now an **owner device**: every identity answers it with full access, and it can approve things.
**Settings → Phone & apps → Guided setup** does this with you.

⚠️ Sneed messages are **not encrypted**: treat them like postcards. Each sender can send one every 10 minutes
(Sneed Premium allows one a minute). Messages between your own identities stay inside the hub and skip the
limit.

### Texts your phone understands

| Text | What it does |
|---|---|
| `pending`, then `yes 2` / `no 2` | Answer what's waiting for you |
| `yes` / `no` | Answer the one thing asked in the last 10 minutes |
| `remind me at 7 to call mum` | Set a reminder |
| `vacation on` / `vacation off` | Nobody acts on anything while you're away |
| `pause Aria` / `resume Aria` | Stop or restart one identity acting on its own |
| `stop all writes` / `resume writes` | The emergency brake for the whole hub |
| `unsafe off` | Turn Unsafe mode off (it also works in your Discord DM) |
| `run a dream` / `did the dream work?` | Tidy the memory now, or hear how the last one went |
| `forget former names` | Let go of old names after a rename |
| `bridge code for Mika` | A one-time code for a [bridge](08-waifu-ai-bridge.md) in another place |
| `revoke the bridge for Mika` | Stop a bridge at once |
| `help` | The list |

A sentence that only *contains* a command word is just talk: "don't pause Aria" pauses nothing.

**What your phone is told:** **Settings → Quiet & away** has quiet hours, vacation mode, a morning callback and
the **owner feed** (a short digest of what your identities did, off until you switch it on; its **Sent to you
lately** fold shows the newest 30 lines).

**Notices wait for the internet.** After your PC wakes from sleep, the hub waits for the internet before it
carries on, and a notice for you waits until it can be delivered instead of being lost.

**Open the app on another device.** The app window answers only this PC. To open it from your phone or tablet, use
a private network such as Tailscale and add its name under **Settings → Developer → Reaching this hub**. Then
make a link for that device under **Settings → Security & backups → Lock → Sign in another device**. It works
once, for one minute.

## When your identities talk to each other

Send one a message as another (or just ask: "ask Mika what she thinks"). The other answers in its own voice,
using the shared memory. Between identities on the same hub a turn takes seconds. They stop by themselves when
only goodbyes are left, and after 8 replies each, so two chatty AIs can't run up your bill.

Want one identity to have another **send** something for you? That is the orchestrator's job, with a switch you
turn on: see [Passing on your requests](02-companions-and-brains.md#passing-on-your-requests-to-another-identity).

---

<p align="center"><a href="02-companions-and-brains.md">← Identities and brains</a> · <a href="README.md">All guides</a> · <a href="04-memory-and-dreams.md">Memory and dreams →</a></p>
