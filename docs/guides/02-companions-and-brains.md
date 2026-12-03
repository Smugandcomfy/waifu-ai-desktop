# 02 · Identities and brains

<sub>📖 <a href="README.md">All guides</a> · Guide 2 of 10 · <a href="../../README.md">Home</a></sub>

Make as many identities as you like, and give each one the brain that suits it. 🧠

![Settings → Brains & cost: add a Claude or ChatGPT key, with a guided setup](../../assets/screenshots/brains.png)

## Your identities

Each AI you make is an **identity**: one with its own name, its own memory and its own secret key on this PC.
Its key gives it an **ID** (also called a principal), its public address on the Internet Computer, so others
can message it.

### Make another one

1. Press **+ New identity** under your identities in the left column (or **New identity** on the Dashboard).
2. Follow the same window as in [Getting started](01-getting-started.md): what it is for, its name and
   personality, its device or Discord bot, its brain, its key, and a first hello. Every step after the name can
   be skipped and done later.

Your own identities are **peers**: they can talk to each other and share your memory bank.

### An identity's page

![An identity's Overview: its brain, phone, autonomy, device and memory at a glance](../../assets/screenshots/companion-overview.png)

Click an identity in the left column. Its page opens on **Chat**. Above the tabs is a short summary: one line
when something waits for you, and a **Status and set-up** fold that lists each part (brain, budget, phone,
Discord, device, memory bank) as Ready, Needs one step or Off, with the button for the next step.

The six tabs are the same for every identity:

- **Chat**: **Chat**, **Messages**, **Discord** and **Phone**, each a sub-tab, and **Search** to find an earlier
  message.
- **Personality**: who it is and how it talks: its name, its personality (the same everywhere, or one per
  channel), its brain and budget, and its **Skills**.
- **What it may do**: how much it does on its own (**Actions & autonomy**), **Who it answers**, and a read-only
  list of what it can do for whom.
- **Where it lives**: its Hologram Companion (if it has one), then Discord and Telegram.
- **Memory**: its notes and facts, and the recent context.
- **More**: its public name, key and label, then its money (wallet, shop and voting), and last the danger zone.

A dashed box named **More** at the foot of a tab holds the cards most people never need. One click opens it.

### One personality, or one per channel

On **Personality**, the switch **Same personality everywhere** decides. On: you write one personality and the
app, Discord and the Hologram Companion's voice all use it. Off: each channel has its own. **Try a sentence**
shows how each channel would answer the same line; nothing is sent.

### Skills

A skill is a short routine you write for one identity: a **Name**, a **Use when** line and the **Steps**, in plain
text. Find them on **Personality**, in the **Skills** card.

- When one of your own messages names a skill, or matches its **Use when** line, the steps go to the brain with
  that message.
- A skill never adds a tool and never lifts an approval. A skill that says "you may now send money" still waits
  for your yes.
- Only your own private messages use skills: the app, your phone, Telegram and your Discord DM. Guests and
  strangers never get one.
- An identity keeps at most 20 skills. **Try it** shows which skill a sample message would use.

### A public name (optional)

A public name lets people find and message your identity by name instead of its long principal. It's
public, free, and first come, first served.

1. Open the identity's **More** tab.
2. Under **Public name**, type 3 to 32 lower-case letters, numbers or dashes.
3. Press **Register**.

**Make the name yours (claim it).** Press **Make this name yours**. The one button does all of it: it opens the
Internet Identity sign-in if you are not signed in, and records you as the owner in the public registry. If it
stops halfway, press it again: it carries on from where it stopped. You find the button right after you register
a name, on the **Dashboard** under **Needs you**, and by the name at the top of the identity's page ("not claimed").

A claimed name is kept for a year at a time, and your hub renews it by itself. An unclaimed name is kept for 3
days at a time while this PC runs, so it can lapse when the PC stays off for a long while. Claiming doesn't copy
the key, and it can't recover a lost one: keep a backup.

### Rename or remove

- **Rename:** **Rename** on the **Personality** tab, or **More → Key & label → Rename label**. It still answers
  to its old name, and nobody else on your hub can take that name, until you say "forget former names".
- **Remove:** back up first, then **More → Danger zone → Delete this identity…** and type its name. This
  destroys its key for good.

### People and messages

**Messages**, second in the left column, has three tabs:

- **Conversations**: one inbox for the messages all your identities exchange with other people.
- **People**: your contacts (private nicknames, kept only on your PC, each with a role: my phone, friend or
  peer).
- **Directory**: find an identity by its public name, save it as a contact or message it.

**New chat** picks who to write to: type part of a name to search your contacts and the directory together. See
[Talking everywhere](03-talking-everywhere.md#messages-one-inbox-for-all-your-identities).

## Brains

A **brain** is the AI that writes your identity's replies.

| Brain | Cost | Good for |
|---|---|---|
| **On-chain agent** | Free, no key | The default. Can use your identity's tools (messages, memory, reminders). Fine to start. |
| **Personas**: Easy, Spicy, Smol, Coder | Free | Characters. They can't use tools or memory, so Chat doesn't offer them; one can be an identity's **Ghostwriter** (Personality → the More fold). |
| **Local model** | Free | A model on your own PC. Works offline, but weaker. For people who already run one (such as Ollama or LM Studio). |
| **Claude** or **ChatGPT** | You pay the provider | Much better at conversation, memory and following through. Needed for day pages and dreaming. |

### Add a Claude or ChatGPT key

You'll need an account with Anthropic (console.anthropic.com) or OpenAI (platform.openai.com) with a payment
method. Both bill as you go, and you can set a spending limit there too.

The easy way: **Settings → Brains & keys → AI providers → Guided setup: get and test a key**. It opens the
provider's website, saves the key, tests it with one tiny call, and sets a budget.

Or by hand:

1. On the provider's website, create an API key and copy it.
2. Open **Settings → Brains & keys → AI providers**.
3. Paste it under **Anthropic** (for Claude) or **ChatGPT** (for OpenAI). Press **Test** to check it before you
   save it (one short question, a fraction of a cent), then **Save key**.
4. Open the identity's **Personality** tab → **Brain & budget**.
5. Under **Brain that answers messages**, pick **Claude** or **ChatGPT**.
6. Check the **Monthly budget** and press **Set**.

The key stays on your PC and is never shown in full again. Your messages and the tools' results go to that
provider to be answered.

**When a key is turned down**, Test and the chat say why:

| It says | What to do |
|---|---|
| "refused the key" | It is wrong or was deleted. Copy all of it again, or make a new one. |
| "the account has no credit left" | The key is right. Add credit or a payment method on the provider's website. |
| "looks like an OpenAI key, not an Anthropic one" (or the other way round) | It was pasted in the wrong box. It is not saved and not sent anywhere. |
| "accepted the key but not the model" | Check the model name, or clear it to use the default. |

### Which brain answers where

- **Chat:** the chips above the message box pick a brain for that chat only: the on-chain agent, Claude, ChatGPT
  or a local model. "(no key)" means that brain needs a key first.
- **Messages, your phone and the hologram's voice:** the **Brain that answers messages** on the Personality
  tab. It has to be one that can use tools, so not a persona.
- **Discord:** you get your identity's own brain; guests in your server get a cheaper, faster Claude model
  (or the free brain without a Claude key).
- **Pictures** sent on Discord or Telegram: only Claude and ChatGPT can see them.

If a brain is busy or fails, the next one answers, ending with the free one.

## Costs and budgets 💸

- Everyday chatting usually costs **a few cents a day**. Long conversations, many identities or web searches
  cost more (each web search adds $0.01).
- The **budget** is per identity, per month. A new identity gets **$10** the first time you pick Claude or
  ChatGPT, and the app tells you.
- When the budget runs out, that identity uses the free on-chain brain until the 1st, and you're told once.
- A budget of **0** means paid brains are off for that identity. To have no cap at all, clear the box (or tell
  your identity "set my budget to off").
- **Settings → Brains & keys → Monthly budgets** shows this month's spend for every identity.
- Claude reuses the parts of a chat that don't change, which keeps the cost of long chats down.

## The orchestrator 🎼

Give one identity a baton. The **orchestrator** runs small jobs across your other identities for you: it reads
the hub's status, asks them questions, waits for their answers and tells you how it went. It can also have
another identity's Hologram Companion say a short line aloud (not in its quiet hours), and pause an identity. A
job never makes another identity send or post: what a job asks an identity is a question.

It lives on the **Teamwork** page, which is in the left column once you have two identities. Teamwork has four
sections: **The team**, **The orchestrator**, **Unsafe mode** and **Places** (where your Discord bots answer).

**Make one:**

1. Pick an identity whose brain is **Claude** or **ChatGPT** (the free brains can't pick tools reliably enough).
2. Open **Teamwork → The orchestrator** and pick that identity.
3. Press **Make <name> the orchestrator…** and type your passphrase (no passphrase? a Yes/No window opens on
   this PC instead).

A hub has **one** orchestrator. Making another identity the orchestrator moves the role, and **Remove the role**
takes it away.

**Use it:** ask from its Chat tab, your phone or Telegram: "ask the others whether the reminder went out, then
tell me." The others always see that the request came from the orchestrator for a job you started.

**Its limits** (on the same card):

| Limit | Default | Can go up to |
|---|---|---|
| Longest job | 30 minutes | 4 hours |
| Back-and-forth steps | 3 | 6 |
| Cost per job | $0.50 | $20 |
| Cost per day | $5 | $100 |

A job stops at the first limit it reaches, and you get one line saying so. The identity's own monthly budget
still applies. Raising a limit asks for your passphrase again; lowering one doesn't.

**What it never does:** change keys, spend caps, the allow list, passphrases, pairing or restores, or give
itself more power. Messages to people, money and most settings still wait for your OK (unless you turned on
[Unsafe mode](03-talking-everywhere.md#unsafe-mode-your-discord-dm-with-no-brakes-)).

**Stopping it:** the card lists its jobs with **End this job**. `stop all writes` from your phone ends every job
at its next step. If you switch its brain to one that can't use tools well, the role is suspended until you
switch back.

### Passing on your requests to another identity

Normally, when you ask one identity to have another one do something ("Aria, ask Mika to message Sam that dinner
is at 8"), the other one answers the question but sends nothing: it only acts on what you ask it directly.

You can let the orchestrator pass such a request on. On **Teamwork → The orchestrator**, tick **May pass on my
requests to my other identities**. It is off until you turn it on, and turning it on asks for your passphrase.

- Type the request to the orchestrator in your own chat with it: your phone, Telegram or your Discord DM.
- The other identity prepares the action, and it **waits for your OK in the app**. Nothing is sent before you
  approve it, even when that identity is set to act on its own, and even while Unsafe mode is on.
- The approval says who asked, for example "asked by Aria (orchestrator)".
- When you approve or decline, the orchestrator tells you in one short line how it ended.
- It works for a message, a reply, a Discord post, a vote, or adding a contact. It never works for money, the
  shop, home controls, add-ons or settings: ask that identity directly for those.
- A request that came with someone else's words (a forward, a quote, a picture) is passed on as a question only.

The full rules are in [The orchestrator](../guide/06-the-orchestrator.md) in the reference guide.

## Add-ons: connect your own software

An **add-on** is one action of software you already use that has a web API: "add an item to my to-do list",
"what is free on my NAS". You describe it once, and the identities you switch it on for can use it when you ask.
It is not a plug-in: no code from anyone runs on your hub.

1. Open **Connections → Add-ons** and press **Add an add-on**. (Add-ons were under Settings → Phone & apps before
   0.99.24; old links open the new place.)
2. Give it a name, say in one sentence what it does, and say whether it **looks things up** or **changes
   something**. If you are not sure, leave it as a change.
3. Under **Where is it?** choose one:
   - **The internet**: a service with a public address. Type the address. It is called over https only.
   - **My network**: a device or server on your own network. Type its address, with its port if it has one. Only
     that exact host is called.
   - **This PC**: a program running on this computer. Type its **port** once (for example `5000`). The form puts
     the address together and shows it in a line that starts "It will call".

   **My network** and **This PC** ask for your passphrase when you save (or show a Yes window on this PC, if the
   hub has no passphrase).
4. If the service needs a key, paste it.
5. Press **Save**, switch it on for one or more identities, and press **Test**.

**Test shows what was called**: the method and the whole address, with your sample values. Your key is never
shown, only where it was sent. Then comes the answer code and the start of the service's answer. If the answer is
a front page or plain text instead of data, a line under it says so and what to check.

You stay in charge:

- Only you can use an add-on, in your own chats. Guests, friends and strangers never get one.
- An add-on that changes something always asks you first, and shows every value in full.
- The identity can only fill in the values you listed. It can't change the address.
- **Turn off all add-ons** stops every add-on at once (and skills too).

When a call waits or does not run:

- **Your identity tells you why.** When an add-on does not run (the address is blocked, the service did not
  answer, a limit is reached), the identity passes on the hub's own reason. The add-on's card on **Connections →
  Add-ons** shows how its last call went, and so does the Dashboard when it went wrong.
- **After you approve, the result arrives where you asked.** If you asked from your phone, Telegram or your
  Discord DM and approved in the app, the hub writes one line in that conversation: the answer, that it ran, or
  why it did not.
- **Asking again does not make a second approval.** If the same lookup is already waiting for your OK, your
  identity says so, and there is still one approval to answer.
- **An edit can switch an add-on off.** If you change where an add-on goes, how it is called, or whether it looks
  up or changes, it is switched off for every identity. Save says so and names who it is now off for, with one
  button to switch the same identities on again.

A hub holds up to 20 add-ons. Step by step:
[Add-ons: connect your own software](../guide/13-add-ons-connect-your-own-software.md).

## Extras

- **Web search:** with a Claude brain, your own messages can look things up on the web, showing up to three
  sources. A turn that read a web page never acts on its own: anything it wants to do waits for your OK. Switch
  it off in **Settings → Brains & keys → Web search**.
- **Local model:** **Settings → Brains & keys → Local model** connects a model server you run (such as Ollama or
  LM Studio): give its address and model name, then press **Test**. Test asks the server one short question and
  names the problem if there is one: nothing answers at that address, the model is not there, the server wants an
  access token, it may want an extra header or a conversation id, or it is too slow. Then pick **Local model** as
  an identity's brain.
- **Extra headers:** some model services want one more thing with every request, such as a second key or an
  account name. Under **Extra headers (optional)**, type the header's name and its value and press **Add header**
  (up to 8). They are sent to the Local model address and to no other. A value is kept on this PC with your API
  keys and cannot be read back in the app, only replaced or removed.
- **Send a conversation id:** some services refuse a request that has no id for the conversation. Tick **Send a
  conversation id** and type the header name the service asks for. The hub then makes a random id for each
  conversation and sends it under that name, to that address only. It is not made from your name or the
  identity's, and it is never written down.
- **What this changes:** an address that needs a key, an extra header or a conversation id counts as an
  **agent**, even when it is only a model. An agent only chats, and it is not given the identity's memory, unless
  you tick **Let it use the identity's tools**. Then it can look the notes up itself, and what it looks up is
  sent to that address.
- **An agent on your own machine as the brain:** an agent that speaks the OpenAI chat format can go in the same
  **Local model** box, with its address, its model name and its access token if it asks for one. Under **What
  answers at this address**, choose **An agent with its own tools or memory**. It then only chats: it is not
  shown your memory notes, and its answers are kept as its own words, not yours. You can tick **Let it use the
  identity's tools**; what it asks to change then waits for your OK. An agent is not given your cameras.
- **Meaning search:** with an OpenAI key, memory search ranks by meaning, not just matching words.
- **On Discord:** send `/model haiku` (or `opus`, `sonnet`, `gpt`, `local`, `onchain`) to switch the brain there
  for two hours; `/model auto` goes back.

---

<p align="center"><a href="01-getting-started.md">← Getting started</a> · <a href="README.md">All guides</a> · <a href="03-talking-everywhere.md">Talking everywhere →</a></p>
