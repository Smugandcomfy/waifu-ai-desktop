# Your cameras (Frigate)

[All topics](README.md) · [Glossary](glossary.md)

_Connect Frigate and ask an identity what your cameras detected, in your own chats only. Answers come from detections, not pictures._

Frigate is camera software you run yourself: it watches your cameras and notes what it detects (a person, a car, a
dog), where and when. Connect it to the hub and an identity you choose can answer "is anyone at the door?" or "what
happened in the garden today?".

**This release answers from what Frigate detected, not from pictures.** The hub fetches no picture, shows none and
keeps none. Showing a picture and describing one come in a later release.

## What you need

- Frigate 0.18 or newer, running on this PC or on your own network. A Frigate somewhere else is not connected in
  this release: reach it through your own VPN.
- Cameras that Frigate can read:
  - **IP cameras over RTSP** are the main case and what Frigate is made for.
  - **USB cameras** work only through go2rtc, or with the device passed into Frigate's container.
  - **Thermal cameras** need a thermal-trained model in Frigate. We have not tested them.
- Frigate only notes something where it sees movement, so a still room is "nothing showing".

## Connect

1. Open **Connections → Cameras** (the part called Frigate).
2. Type Frigate's address and choose how the hub signs in:
   - **With a login (Frigate's port 8971).** Type a Frigate user and its password. Best is a user with the
     *viewer* role, made for the hub. A login is sent only over `https://` (port 8971 uses https), or to a Frigate
     on this PC itself; a login over plain `http://` to another machine is refused.
   - **Without a login (Frigate's port 5000).** That port has no login at all: anything that can reach it can read
     and change your Frigate. Use it only for a Frigate on this PC or your own network.
3. Press **Connect**. With a passphrase set, the hub asks for it before it contacts the address at all; without
   one, a Yes/No window opens on this PC.
4. The hub tests before it saves anything, and says what is wrong in plain words: nothing answered, it is not
   Frigate, the login was refused, or the Frigate is too old.

**Test** checks the saved connection and asks nothing. **Disconnect** forgets the login, the certificate you
confirmed, the camera list and who may ask.

The hub only reads from Frigate. It never changes Frigate's settings.

If Frigate refuses the login, the hub does not try it again by itself, and neither do **Test** or **Read the list
again** (Frigate locks an account after failed tries): type the password again to try once.

A camera that is named `all` in Frigate cannot be used here, because `all` is Frigate's own word for every camera.
Rename it in Frigate.

An address of a VPN like Tailscale (100.64 to 100.127) counts as your own network only while this PC is on that
VPN itself.

### Where the Frigate password is kept
- **With a passphrase on the hub:** sealed with it, like your other keys.
- **Without a passphrase, on a PC where the system keeps a key for the hub** (Windows, or a Linux desktop
  keyring): encrypted with that key, so anyone signed in to this PC as you can use it.
- **Without a passphrase and without such a key:** kept on this PC unsealed, readable by your account on this PC.
  The page says so when you choose a login. Set a passphrase
  (**Settings → Security & backups → Keys**) to seal it.

The password is never shown again, never sent anywhere but to the Frigate address it was saved for, and never
travels in a backup.

### Frigate's certificate
Port 8971 uses a certificate Frigate made for itself, which no PC can check by itself. The first time, the hub
shows you the certificate's fingerprint (a long row of letters and digits), the dates it is valid, and the name it
gives itself. The name is only a claim: anyone can write a name into a certificate. What counts is the
fingerprint.

To find Frigate's own fingerprint: open Frigate in a browser on a PC you trust, open the certificate the browser
shows for that page (the padlock, or the warning), and read its SHA-256 fingerprint. If it is the same as the one
the hub shows, pair for pair, press **This is my Frigate: trust this certificate**.

From then on the hub trusts exactly that certificate for that address and refuses any other. If the certificate
ever changes, the hub stops, sends nothing, tells you, and asks you to look again. If you did not renew it
yourself, do not confirm.

A certificate that has passed its end date still identifies your Frigate, so the hub keeps working and says that
it expired: renew it in Frigate when you can, then confirm the new one.

## Choose the cameras and who may ask

- **Connections → Cameras** lists, under Cameras, the cameras Frigate has. Each starts **off**.
  Switch on the ones the hub may ask about, and give each a name you would say ("Front door").
- Under Who may ask on the same page, the hub gives cameras to identities, one switch per identity
  and camera. Nobody is given any until you do. Giving one asks for your passphrase (or the Yes/No window), every
  time; taking one back asks nothing.
- An identity that answers with an outside AI is not given cameras.

## Ask

Ask the identity in your own chat: the Chat tab of the app, your phone, Telegram, or your own Discord DM.

- "Do you see anything?" gives what is there now: "Front door: a person, in zone porch, since 14:02."
- "What was at the front door today?" gives what was seen: what, how often, when (in your time zone), for how
  long, how sure Frigate was, and whether it is still there.

Only you can ask. A guest, a friend, a Discord channel, a connected app, an outside AI, a job and a passed-on
request never can, and the Hologram Companion's own conversation does not have the cameras in this release.

You can name a period: "today", "yesterday", "last night" (18:00 to 06:00), "this morning", "this afternoon", "this
evening", or a day of the week. The answer says which period it is ("Yesterday, Tue 1 Dec: …"), in your time zone,
and counts per day when the period covers two days. The hub looks back two days: a question about an earlier time
is answered from where it can look and says so.

An answer says the kind of thing from a fixed list (a person, a car, a dog, a package …). Anything Frigate calls
by another word, including the labels of a custom Frigate model, is said as "something else" in this release.

An answer calls a camera by the name you confirmed for it. Until you save a name or press **Use this name** in
Connections → Cameras, a camera is called "camera 1", "camera 2". A zone is named only after you confirmed the
camera with that zone listed, and only when its name is letters, digits, spaces, _ or - (at most 24 characters and
4 words); otherwise the answer says "a zone".

What happens after a camera answer depends on one switch:

- With **Also tell the names and licence plates Frigate recognised** off (the default), an answer is made only of
  the hub's own words, numbers, times, kinds from the fixed list and the names you confirmed. Anything the identity
  wants to change or send in that same answer waits for your OK; your next message is an ordinary one again.
- With the switch on, an answer can carry Frigate's own text, so the conversation is treated as holding words from
  outside for a day: anything the identity wants to change or send there waits for your OK, also a reminder or a
  timer, and what waits says "this conversation read your cameras". Asking about the cameras again is not held (up
  to the limit below).

A question about now is answered from the cameras only while it is fresh. A message the hub answers more than 30
minutes after you wrote it (the PC was off, the hub was closed while it was answering, or it waited for the Terms)
is not read from the cameras: the identity says it was asked earlier and that you can ask again.

An identity may ask the cameras 20 times an hour and 100 times a day; the count is kept across a restart. If
Frigate does not answer within a few seconds, the identity says so.

## What is told to whom

- What your cameras detected is told to the brain of the identity you ask, also when that brain is a cloud one
  (Claude, ChatGPT). It is text only: what, where, when. The window or the passphrase prompt that asks you to give
  a camera names the camera, the identity and that brain.
- A camera is given for that one brain. When another brain answers (the identity's brain did not answer and
  another took over on Discord, you picked another model for a message or in the Chat tab), the cameras are not
  read and the identity says it cannot see them with this brain. When you change the identity's brain, its
  cameras show "given for (the old brain): confirm again for (the new brain)" here and on the identity's page,
  and nothing is told until you choose **Confirm again**, which asks you like the first time.
- Names and licence plates that Frigate recognised are left out. You can add them with **Also tell the names and
  licence plates Frigate recognised**; it is off until you switch it on.
- A backup carries the Frigate address and the camera names, never the login. After a restore every camera is
  switched off and given to nobody, and you check the certificate again.
