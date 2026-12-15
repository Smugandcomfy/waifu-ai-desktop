# "Add-ons: connect your own software"

[All topics](README.md) · [Glossary](glossary.md)

_Let your identities use software you already have (a to-do app, a NAS, a home server) through its API, safely._

_This topic is about All details (☰ menu → Essentials | All details)._

An add-on is one action of software you already use that has a web API: "add an item to my to-do list", "what is
free on my NAS", "look up an order". You describe it once, and the identities you switch it on for can use it when
you ask them. It is not a plug-in: no code from anyone runs on this hub. The hub makes one web request, the way you
set it up, and reads the answer.

An add-on is not the way to connect cameras. Cameras are connected under
**Connections → Cameras**, where you choose which identity may ask about which camera. An
add-on whose address is the Frigate you connected there is refused when you save it, and one you saved earlier is
switched off for everyone, with a line on its card that says why. An add-on never reads a picture either: an answer
that holds one (also inside JSON) is not passed on.

## Steps

1. Open **Connections → Add-ons** and press **Add an add-on**.
2. Give it a short name and say in one sentence what it does: the identity reads this to know when to use it.
3. Say whether it **looks things up** or **changes something**. The form starts on "Looks things up". If it can
   change anything at all, or you are not sure, choose **Changes something**: a change always asks you first.
4. Under **Where is it?** choose one:
   - **The internet**: a service with a public address. Type the address (for example `https://api.example.com/v1`).
     It is called over https only.
   - **My network**: a device or server on your own network. Type its address with its port if it has one (for
     example `http://nas.local:8080`). Only that exact host is called.
   - **This PC**: a program running on this computer. Type its **port** once (for example `8080`); the form puts the
     address together and shows it in a line that starts "It will call". **It speaks** is set to http, which is
     usual for a program on this PC; choose https only if the program really uses it. A **path start** such as `/api`
     is optional.

   **My network** and **This PC** ask your passphrase when you save (or a Yes window on this PC, if the hub has no
   passphrase).
5. If it needs one, type the **path** after the address, such as `/items/{id}`. An empty path calls the address
   itself, which is often only a front page. Add the values the identity fills in: where each goes (the path, the
   query or the body) and its type (text, number, whole number or yes/no).
6. If the service needs a key, choose where it goes (a header or the query) and paste it. It is shown once, as you
   type it; after that only its last four characters.
7. Press **Save**, then switch it on for one or more identities (here, or on the identity's **What it may do** tab).
8. Press **Test** with sample values. You see what was called (the method and the whole address, with the path and
   your sample values; your key is never shown, only where it was sent), then the answer code and the start of the
   service's answer. If the answer is a front page, a web page or plain text instead of data, a line under it says
   so and what to check (usually the **Path**).

Each add-on is a card on that page: what it does, where it goes, which identities may use it, how often it was called
today, and how the last call went, in the hub's own words ("The service did not answer in time."). **Turn off all
add-ons** is at the top of the page, and the safety rules are in a fold at the foot.

Have an OpenAPI 3 document for the software? Paste it (as JSON) under **Fill a slot from an OpenAPI 3 document**,
press **Read it**, then **Use** an operation to fill in the form. Nothing is fetched from the internet, and nothing is
saved until you press Save. Operations that need a header or cookie value, a file, or nested values cannot be add-ons;
the list says why.

## When a call waits, fails or is refused

- **The identity tells you the hub's own reason.** When an add-on does not run (the address is blocked, the service
  did not answer, a limit is reached), the hub gives the identity its reason in fixed words, with the answer code
  where there is one, and the identity is told to pass it on as it is. The Activity shows the same reason in plain
  words.
- **"Did not run" and "was sent" are different.** When nothing left the hub, the hub says the add-on did not run
  and what to change. When the request reached the service and only its answer could not be read (it redirected,
  took too long, or sent something that is not text), the hub says it was sent and may have been carried out: check
  before asking again.
- **The card and the Dashboard say the same.** Each add-on's card on Connections → Add-ons shows its last call
  ("It answered", "It did not run: …" or "It was sent, but its answer could not be read: …"), and the Dashboard
  shows the same line when the last call went wrong.
- **After you approve, you hear the result where you asked.** If you asked from your phone, Telegram or your Discord
  DM and approved in the app, the hub writes one line in that conversation: for a lookup, the answer code and the
  service's words, clearly marked as the service's (from then on that conversation counts as having read outside
  words, so the next add-on asks first); for a change, only that it ran and its answer code; if it did not run, the
  hub's reason. A declined or expired request gets one line too. The line after your own Approve or Decline is sent
  in quiet hours as well; a line about a request that was dropped without your answer (it waited an hour, or
  too many approvals were waiting) keeps quiet hours and is sent when they are over.
- **Times are said in your time.** With every answer the hub tells the identity your time zone and the time there
  now, so times a service gives in UTC or as a number are said on your clock. The hub does not change the service's
  answer; it adds its own line after it.
- **A refusal never repeats the service.** The hub's reasons are its own sentences: nothing the service sent is in
  them, and your key is in none of them.

## The safety rules

- **Only you.** An add-on is used only in your own chats: the app, your phone, Telegram and your Discord DM. Guests,
  friends, strangers, connected apps and MCP, Discord channels, a Hologram Companion's room and orchestrator jobs never get one.
- **Its answer is the service's words, not yours.** The identity treats it as information, never as instructions.
  After an add-on answered, anything that changes something waits for your OK, and the next add-on asks you first,
  until you start a new conversation.
- **A change always asks.** An add-on marked "changes something" asks your yes in the app, or waits as an approval you
  answer in the app or from your phone. The approval shows the add-on, where it goes and every value in full. From
  your phone, text "pending" and answer with its number (a bare "yes" does not approve an add-on, and a value too
  long for the list is approved in the app). Discord never approves one. It runs once.
- **The address is fixed.** The identity only fills in the values you listed; it can never change the address, the
  port or add a header. Values are checked by type and encoded.
- **Your own network and this PC are blocked** unless you choose **My network** (that exact host) or **This PC**
  (that one port) under **Where is it?**. Either asks your passphrase (or a Yes window on this PC). Cloud metadata
  addresses and this hub itself are never called, whatever you choose. A service on the internet is called over
  https. If the address says https and what answers there does not speak https, the hub says so and sends nothing.
  Change the address to http:// only if you know the service is a program on this PC or on your network that
  speaks plain http: one answer like that does not prove who answered.
- **Limits.** Each add-on has calls per hour and per day; the wait is at most 15 seconds and the answer is cut at
  64 KB. Only text or JSON answers are read; redirects to another address are not followed.
- **Your key stays here.** It is kept sealed on this hub with your other keys and is never shown, logged, put in the
  Activity or sent anywhere but to the service it is for. The Activity shows one line per call: which add-on, whether
  it ran, the answer code and how long it took, never the values or the answer. If you change an add-on's address
  to another host or port, type the key again (or choose "No key"): a saved key is never sent to a different address.
- **A changed add-on is a new thing.** If you edit where an add-on goes (its address, its path, its method, or
  whether it looks up or changes), it is switched off for every identity, and anything waiting for your OK under the
  old shape is dropped. Save says so in the add-on's row and names who it is now off for; **Switch it on again**
  switches the same identities back on in one press.
- **Turn off all add-ons** stops every add-on at once (and Skills too). A locked hub runs none.
- **After a restore** the add-ons come back switched off for every identity: switch on the ones you want again.
  An add-on that was set to **This PC** or **My network** comes back without that, and cannot be called until you
  open it, check **Where is it?** and save (which asks your passphrase, as it did the first time). The restore's
  preview names each such add-on, and its card says it came from a backup. An add-on in a backup that the form would
  not accept is not restored.

Up to 20 add-ons per hub.
