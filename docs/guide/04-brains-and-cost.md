# Brains and cost

[All topics](README.md) · [Glossary](glossary.md)

_The free brains, adding a Claude or ChatGPT key, budgets, and which brain answers where._

A [brain](glossary.md#brain) is the AI that writes your identity's replies. The free one works out of the box; Claude or
ChatGPT are smarter and cost a little, paid with your own key.

## The brains

- **[On-chain agent](glossary.md#on-chain-agent)** (free, no key): the default. It can use your identity's tools (messages, memory,
  reminders). Fine for a start.
- **[Personas](glossary.md#persona)** (free): Easy, Spicy and Smol are characters run on the waifu.ic0.ai on-chain models. They
  can't use tools or memory, so Chat no longer offers them; one can still be the **Ghostwriter** (Personality → the More fold).
- **[Local model](glossary.md#local-model)** (free): a model running on your own PC. Works offline, but weaker. Setting it up is for
  people who already run one.
- **Claude** or **ChatGPT** (paid): much better at conversation, memory and following through. You pay the
  provider for what you use, with your own [API key](glossary.md#api-key).

The free brain is fine. Add a key when you want better answers, or when you want day pages and
[dreaming](glossary.md#dreaming), which need Claude or ChatGPT.

## You'll need (for Claude or ChatGPT)

- An account with Anthropic (console.anthropic.com) or OpenAI (platform.openai.com).
- A payment method on that account. Both bill as you go; you can set a spending limit there too.

## Add a Claude or ChatGPT key

**Want it step by step?** In **Settings → Brains & keys → AI providers**, press
**Guided setup: get and test a key**. It opens the provider's website, saves the key, tests it with one tiny call
and sets a budget, checking each step.

1. On the provider's website, create an API key and copy it.
2. Open **Settings → Brains & keys → AI providers**.
3. Paste it under **Anthropic** (for Claude) or **ChatGPT** (for OpenAI). Press **Test** to check it before you
   save it (one short question, a fraction of a cent), then **Save key**.
4. Open **Identity → Personality** → **Brain & budget**.
5. Under **Brain that answers messages**, pick **Claude** or **ChatGPT**.
6. Check the **Monthly budget**. A new identity gets a $10 budget the first time you pick Claude or ChatGPT, and
   the app tells you. Change it there, or in **Monthly budgets**, and press **Set**.

The key stays on this PC. Your messages and the tools' results go to that provider to be answered.

**When a key is turned down**, Test and the chat say which it is:

- "refused the key": it is wrong or was deleted. Copy all of it again, or make a new one.
- "the account has no credit left": the key is right. Add credit or a payment method on the provider's website.
- "looks like an OpenAI key, not an Anthropic one" (or the other way round): it was pasted in the wrong box. It
  is not saved and not sent anywhere.
- "accepted the key but not the model": check the model name, or clear it to use the default.

## Budgets and typical cost

- Everyday chatting usually costs a few cents a day. Long conversations, many identities or web searches cost
  more (each web search adds $0.01).
- The [budget](glossary.md#budget) is per identity, per month. When it runs out, that identity uses the free on-chain brain
  until the 1st, and you are told once.
- A budget of 0 is a real cap of zero: paid brains are off for that identity and the free brain answers. To have
  no cap at all, clear the box, or tell your identity "set my budget to off".
- **Settings → Brains & keys → Monthly budgets** shows this month's spend for every
  identity.

## Which brain answers where

- **Chat**: the chips above the box pick a brain for that chat only: the on-chain agent, Claude, ChatGPT or a
  local model, all of which can use the identity's tools. "(no key)" means that brain needs a key in AI providers
  first.
- **Messages, your phone, the Hologram Companion's voice**: the **Brain that answers messages** on
  **Identity → Personality**. It must be one that can use tools, so not a persona.
- **Discord**: you get the identity's own brain; your server's [guests](glossary.md#guest) get a cheaper, faster Claude
  model. If a brain is busy or fails, the next one answers, ending with the free one.
- **Pictures** sent on Discord or Telegram: only **Claude** and **ChatGPT** can see them. The on-chain agent,
  the personas and a local model say they can't. A picture counts toward the provider's bill like a few
  paragraphs of text.

## Details

**Web search.** With a Claude brain, your own messages can look things up on the web; it shows up to three
sources. A turn that read a web page never acts on its own: anything it wants to do waits for your OK. Turn it
off in **Settings → Brains & keys → Web search**.

**Local model.** **Settings → Brains & keys → Local model** connects a model server you
run (such as Ollama or LM Studio): give its address and model name, then press **Test**. Test asks the server
one short question, as a chat would, and names the problem: nothing is answering at that address, the model is
not there, the server wants an access token or refused it, it may want an extra header or a conversation id, its
chat endpoint is off, or it is too slow. Then
pick **Local model** as an identity's brain. Any http or https address is accepted: this PC, another machine on
your network, or a server elsewhere. The messages that brain answers go to that address.

**An agent as the brain (OpenClaw and others).** Anything that speaks the OpenAI chat format can be the Local
model: put its address in the same box (it usually ends in /v1), its model name (for OpenClaw,
`openclaw:` and the agent's name), and its **Access token** if it asks for one. In OpenClaw the Gateway's chat
completions endpoint is off until you switch it on there. An address that redirects elsewhere is refused.

Under **What answers at this address** you say which it is, and the page shows it:

- **A plain model I run**: this hub's own brain. It uses the identity's tools and sees its memory notes.
- **An agent with its own tools or memory**: an outside AI. It only chats; its answers are kept as its own words,
  not yours (the nightly review and the day pages leave them out); it is not shown your memory notes or the hub's
  status. Saving an access token or an extra header, or switching on **Send a conversation id**, makes the address
  an agent, and it stays one when that is removed again or the address changes.

**A hosted model service counts as an agent.** A service elsewhere that needs a key, an extra header or a
conversation id is treated as an agent even when it is only a model, because the hub cannot tell what answers
there or what it keeps. So an identity that
uses it chats without its memory notes: it will not know what the identity has kept about you. If you tick **Let
it use the identity's tools**, it can look the notes up itself, and what it looks up is sent to that address.

For an agent you can tick **Let it use the identity's tools**. It then has an outside AI's limits: what it asks to
change waits for your OK, owner-only tools are refused, and a memory it writes is kept as not your own words.
Ticking it, or changing an agent back to a plain model, asks for the hub passphrase (with no passphrase, a Yes
window on this PC). Changing the address, the token, an extra header or the conversation id unticks it; so does a
restore that brings another token, other headers or another conversation id name than this hub has. If one of
these changes while the hub is asking you to confirm the tools, the tools stay off and you tick the box again. The
token is kept on this PC with your API keys and sent to that address only; the page cannot show it again, only
replace or clear it.

**Extra headers.** Some services want one more thing with every request: a second key, an account name, a
version. Under **Extra headers (optional)** type the header's name and its value and press **Add header**; up to 8.

- *Where they go.* To the Local model address and to no other. An address here means its scheme, host and port
  (`https://models.example:443`): another path on it gets the headers too, while another host name, another port or
  http instead of https does not, and nothing is sent on after a redirect.
- *One address at a time.* If you change the address, the headers stay on file but are not sent, and the page
  says how many are kept for another address. Change the address back and they are sent again. Add a header at
  the new address and the old ones are removed; the page says so when it happens.
- *Kept, not shown.* A value is kept on this PC with your API keys (sealed when the hub has a passphrase). The
  page lists the names with **Remove** beside each; a value cannot be read back in the app, only replaced (add
  the same name again) or removed.
- *Nothing of the server's answer is kept.* When that server refuses a request, the hub keeps the HTTP status and
  its own sentence, never the server's text, so a server that repeats a key back cannot put it in a log.
- *Names that cannot be added.* Those the hub or the connection sets itself (Host, Content-Type, Content-Length and
  the like); those meant for a proxy on the way (Proxy-…); those that say where a request came from
  (X-Forwarded-…, X-Real-IP, True-Client-IP and the like); those that tell a server to treat the request as
  another method, path or host (X-HTTP-Method-Override, X-Original-URL and the like); and Range and the If-…
  names, because the hub needs a whole, fresh answer. Authorization can be added only while no access token is
  saved.
- *What it changes.* Saving a first header makes the address an agent and unticks **Let it use the identity's
  tools**, as saving a token does; so does any later change to the headers.
- *Backups.* The headers are in a backup with your keys, still tied to their address. Choosing **A plain model I
  run** again removes the headers and the token and switches the conversation id off.

**A service that wants a conversation id.** Some hosted services refuse a request that has no id for the
conversation (OpenCode Go answers "Request is missing x-opencode-session"). To use one:

1. Put its address, model name and key in the Local model boxes (the key under **Access token**).
2. Tick **Send a conversation id** and type the header name the service asks for, such as `x-opencode-session`.
3. Press **Test**. If the server still refuses, Test says it may want an extra header or a conversation id.

Switching it on makes the address an agent and unticks **Let it use the identity's tools**, as an extra header
does: a service that wants an id for each conversation keeps something about it.

The hub makes a random id for each conversation and sends it under that name, to the Local model address only.
It is not your name, the identity's name or anything made from them. It does let the service tell which requests
belong to the same conversation; that is what it is for. A conversation is one identity talking with one person
in one place. What that is on each surface: the Chat tab, one identity's chat until you press New chat; your
phone and Telegram, one identity with that phone or that Telegram chat; Discord, one identity with one person in
one place, so your DM is one conversation and each server channel you speak in is another, and in a channel each
speaker is a conversation of their own; another of your identities, that pair. A new chat gets a new id, and so
does clearing the recent context on the Memory page. The id is never written down: it is forgotten when the hub
restarts or is locked, after a day without use, and when you change the address or the header name.

The built-in engine can also download a small model from Hugging Face for you;
the app knows the exact file for each model it offers, and a download that is not that file (its checksum or
size differs) is deleted.

**Plans.** One message that needs several steps by several identities becomes a plan you approve with one yes.
A plan that is running or has stopped shows on **the Dashboard**; every recent plan is in **Activity** (the ☰ menu) →
**Plans**. A stopped plan has **Retry** (the steps that did not run wait for your yes again; nothing runs before it) and
**Dismiss** (it leaves the Dashboard). A step that may or may not have happened is not retried there: settle it under Needs a
look on that Identity. **Settings → Brains & keys → Plans** keeps **Plans may move tokens**,
which is off until you turn it on.

**Meaning search.** With an OpenAI key, memory search ranks by meaning, not just matching words.

**On Discord, `/model`.** In a DM or channel, you can send `/model haiku` (or `opus`, `sonnet`, `gpt`, `local`,
`onchain`) to switch the brain there for two hours; `/model auto` goes back.

**Understanding messages (a test, off unless you turn it on).**
**Settings → Brains & keys → Understanding messages** tries a second way of
understanding what you ask. While it is on, after Waifu AI has
answered one of your own messages (from your phone, a Telegram or Discord DM, your voice in the app, or a line you
said to a Hologram Companion by its name), Claude Haiku reads the same message on your own Claude key and says what it would have
done. Waifu AI still does only what it does today: the second reading is written down, never acted on.
- **What is sent** to Anthropic: the text of that message, the names of your identities and of the tools your chat
  can use. No history, memories or contacts. Never sent: commands and answers to the hub (yes, no, codes,
  approvals), anything said while an approval is waiting, and any message with a number of 4 or more digits, a key,
  an address, an e-mail, a phone number or a link, or more than 500 characters. Messages from anyone else are never
  read.
- **What it costs**: a fraction of a cent a message, counted under its own line in the monthly cost, and it stops
  for the month at your limit ($1 unless you change it).
- **The log** stays on this PC (never in a backup), for 14 days at most, and keeps a message's words only where the
  two readings disagreed. The section shows the counts and those messages, and you can say which reading was right.
  Turn the test off to delete the log at once.
- It needs your Claude key. Without one the section says so; there is no free way to run it.
