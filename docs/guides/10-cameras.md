# 10 · Your cameras (Frigate)

<sub>📖 <a href="README.md">All guides</a> · Guide 10 of 10 · <a href="../../README.md">Home</a></sub>

If you run **[Frigate](https://frigate.video)**, an identity you choose can tell you what your cameras detected. 📷

> "Is anyone at the front door?" · "Do you see anything?" · "What was in the garden last night?"

## Read this first

- **You need Frigate.** Frigate is camera software you run yourself. It watches your cameras and notes what it
  detects: a person, a car, a dog, where and when. Waifu AI does not read cameras by itself: it asks your Frigate.
  Frigate's own site is [frigate.video](https://frigate.video) and its manual is at
  [docs.frigate.video](https://docs.frigate.video).
- **Answers come from what Frigate detected, not from pictures.** No picture is fetched, shown or kept. So an
  identity can say "a person at the front door since 15:05", but it cannot describe that person.
- **Only you can ask**, in your own chats: the app's Chat, your phone, Telegram, or your own Discord DM. Guests,
  friends, Discord channels, connected apps and jobs cannot.
- **Cameras are off** until you switch each one on and give it to an identity.
- **What is detected is told to that identity's AI brain**, also when that brain is a cloud one (Claude, ChatGPT).
  It is text only: what, where and when.
- **Names and licence plates** that Frigate recognised are left out, unless you switch that on. It is one switch
  for all your cameras.
- Only a Frigate **on this PC or on your own network** can be connected.

## What you'll need

- **Frigate 0.18 or newer**, running on this PC or on your own network. A Frigate somewhere else is not connected
  in this release. If you reach yours through your own VPN (such as Tailscale), its address counts as your own
  network only while this PC is on that VPN itself.
- **Cameras that Frigate can read.** Which cameras work is up to Frigate, not to Waifu AI:
  - Network cameras that send their video over RTSP are the main case and what Frigate is made for.
  - A USB camera works only with extra set-up in Frigate (through go2rtc, or with the device passed into Frigate's
    container).
  - Thermal cameras need a thermal-trained model in Frigate. They are untested with Waifu AI.
- Frigate notes something only where it sees movement, so a still room is "nothing showing".

Set Frigate up and check it works in its own page first. Then connect it here.

## 1. Connect Frigate

1. Open **Connections → Cameras**. (**Connections** is in the left column, under Memory.) The first part of the
   page is called **Frigate**.
2. Type Frigate's address and choose how the hub signs in:
   - **With a login (Frigate's port 8971).** Type a Frigate user and its password. Best is a user with Frigate's
     *viewer* role, made just for the hub. Example address: `https://frigate.local:8971`.
   - **Without a login (Frigate's port 5000).** Example address: `http://127.0.0.1:5000`. Read the warning below.
3. Press **Connect…**. With a passphrase set, the hub asks for it first; without one, a Yes/No window opens on
   this PC.
4. The hub tests before it saves anything, and says what is wrong in plain words: nothing answered, it is not
   Frigate, the login was refused, or the Frigate is too old.

> ⚠️ **Port 5000 has no login.** Anything that can reach that port can read and change your Frigate. Use it only
> for a Frigate on this PC or your own network. Safer: make a Frigate user with the viewer role and connect with a
> login on port 8971.

A login is sent only over `https://` (port 8971 uses https), or to a Frigate on this PC itself.

The hub only reads from Frigate. It never changes Frigate's settings. **Test** checks the saved connection.
**Disconnect** forgets the login, the certificate you confirmed, the camera list and who may ask.

If Frigate refuses the login, the hub does not try it again by itself, and neither do **Test** or **Read the list
again**, because Frigate locks an account after failed tries. Type the password again to try once.

### The one-time certificate check

Port 8971 uses a certificate that Frigate made for itself, and no PC can check such a certificate by itself. So
the first time, the hub shows you the certificate's **fingerprint** (a long row of letters and digits), its dates
and the name it gives itself, and asks you to confirm it once.

1. Open Frigate in a browser on a PC you trust.
2. Open the certificate the browser shows for that page (the padlock, or the warning) and read its SHA-256
   fingerprint.
3. If it is the same as the one the hub shows, pair for pair, press **This is my Frigate: trust this
   certificate**.

The name in a certificate is only a claim; what counts is the fingerprint. From then on the hub trusts exactly
that certificate for that address and refuses any other. If the certificate ever changes, the hub stops, sends
nothing and asks you to look again. If you did not renew it yourself, do not confirm. A certificate that has passed
its end date still identifies your Frigate, so the hub keeps working and says that it expired.

### Where the Frigate password is kept

With a passphrase on the hub, it is sealed with it, like your other keys. Without one, the page tells you how it
is kept on this PC. It is never shown again, never sent anywhere but to your Frigate's address, and never travels
in a backup.

## 2. Choose the cameras and who may ask

On the same page:

1. Under **Cameras**, the hub lists the cameras Frigate has. Each starts **off**. Switch on the ones the hub may
   ask about.
2. Give each camera a name you would say, such as "Front door", and save it, or press **Use this name** to keep
   the name that is filled in. Until you do one of the two, answers call the camera "camera 1", "camera 2".
3. Zones: saving the name or pressing **Use this name** also confirms the zones listed for that camera then. If
   Frigate gets a new zone later, the page says so and shows **Confirm the zones**. A zone is named in an answer
   only after you confirmed it, and only when its name is letters, digits, spaces, _ or - (at most 24 characters
   and 4 words). Otherwise the answer says "a zone".
4. Under **Who may ask**, give cameras to identities: one switch per identity and camera. Nobody is given any
   until you do. Giving one asks for your passphrase (or the Yes/No window) every time, and names the camera, the
   identity and the brain that will be told. Taking one back asks nothing.

An identity whose brain is an agent (an outside AI) is not given cameras.

A camera is given for the brain the identity has at that moment. When another brain answers (you picked another
model for a message, or the identity's own brain did not answer and another took over), the cameras are not read
and the identity says it cannot see them with this brain. If you change the identity's brain, its cameras show
"confirm again" on this page, and nothing is told until you press **Confirm again**, which asks you like the first
time.

## 3. Ask

Ask the identity in your own chat: the **Chat** tab of the app, your phone, Telegram, or your own Discord DM.

- "Do you see anything?" gives what is there now, for example: "Front door: a person, in zone porch, since
  14:02."
- "What was at the front door today?" gives what was detected: what, how often, when (in your time zone), for how
  long, how sure Frigate was, and whether it is still there.

**You can name a period:** "today", "yesterday", "last night" (18:00 to 06:00), "this morning", "this afternoon",
"this evening", or a day of the week. The answer says which period it means ("Yesterday, Tue 1 Dec: …"), in your
time zone. The hub looks back two days: a question about an earlier time is answered from where it can look, and
says so.

An answer names the kind of thing from a fixed list (a person, a car, a dog, a package …). Anything Frigate calls
by another word, including the labels of a custom Frigate model, is reported as "something else".

A question about now is answered only while it is fresh. If the hub gets to your message more than 30 minutes
after you wrote it (the PC was off, or the app was closed), it does not read the cameras: the identity says the
question was asked earlier, and you can ask again.

### What waits for your OK after a camera answer

It depends on the names-and-plates switch (see below):

- **Off (the default).** A camera answer is made only of the hub's own words, numbers, times, the kinds from the
  fixed list and the names you confirmed. Anything the identity wants to change or send in that same answer waits
  for your OK. Your next message is an ordinary one again: a reminder or a timer you ask for then is simply set.
- **On.** An answer can carry Frigate's own text, so the conversation is treated as holding words from outside.
  Anything the identity wants to change or send there waits for your OK, and so does a reminder or a timer: in the
  app's Chat it shows a card to approve on the screen; elsewhere it waits as an approval. What waits says "this
  conversation read your cameras". The hold ends 24 hours after the cameras were last read there. Asking about the
  cameras again is not held.

## What is told to whom

- What your cameras detected is told to the brain of the identity you ask, also when it is a cloud brain. The
  window or passphrase prompt that asks you to give a camera names that brain.
- Names and licence plates that Frigate recognised are left out. To add them, tick **Also tell the names and
  licence plates Frigate recognised** under Cameras. It is one switch for all your cameras, it is off until you
  switch it on, and it asks first.
- The **Dashboard** shows one line for each camera that is on, in its **Connected** list.

## Limits

| Limit | Value |
|---|---|
| Frigate version | 0.18 or newer |
| Where Frigate may be | This PC or your own network |
| Questions to the cameras | 20 an hour and 100 a day for each identity |
| How far back "what was seen" looks | Two days. With no period named, the last 12 hours |
| How late a question about now is still answered | 30 minutes after you wrote it |
| Kinds of thing an answer names | A fixed list (a person, a car, a dog, a package …). Anything else, including a custom Frigate model's labels, is "something else" |

- A camera named `all` in Frigate cannot be used here, because `all` is Frigate's own word for every camera.
  Rename it in Frigate.
- If Frigate does not answer within a few seconds, the identity says so.
- The count of questions is kept when the app restarts.

**Not in this release:**

- Pictures of any kind. The hub fetches no picture, shows none and keeps none, and an identity cannot describe
  what a camera shows.
- Alerts by itself. An identity answers when you ask; it does not message you when something is detected.
- Asking at your Hologram Companion by voice. Ask in the app's Chat, from your phone, on Telegram or in your own
  Discord DM.
- A Frigate outside your own network.

## Backups

A backup carries the Frigate address and the camera names, never the login. After a restore, every camera is
switched off and given to nobody, and you check the certificate again.

## When something's off

| You see | What to do |
|---|---|
| "Nothing answered at that address." | Check that Frigate is running and that the port is right (8971 with a login, 5000 without). |
| "Something answered, but it is not Frigate." | The address or the port points at another program. |
| "Frigate refused that user and password." | Type them again. The hub does not try a refused login again by itself, because Frigate locks an account after failed tries. |
| "That is an older Frigate." | Update Frigate to 0.18 or newer. |
| "Connect a Frigate on this PC or your own network." | A Frigate elsewhere is not connected in this release. |
| "Frigate's certificate changed since you connected." | If you renewed it yourself, check the new fingerprint and confirm. If not, do not confirm. |
| An identity says it was not given a camera by that name | Give it the camera under **Who may ask**, and check the camera is switched on. |
| An identity says it has asked as often as it may | It reached 20 questions in an hour or 100 in a day. Try again later. |

The full page, as the app shows it: [Your cameras (Frigate)](../guide/20-your-cameras-frigate.md) in the reference guide.

More ideas: [Case study 15: The front door](../USE_CASES.md#case-study-15-the-front-door).

---

<p align="center"><a href="09-home-assistant.md">← Your home (Home Assistant)</a> · <a href="README.md">All guides</a> · <a href="../../README.md">Home →</a></p>
