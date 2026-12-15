# 01 · Getting started

<sub>📖 <a href="README.md">All guides</a> · Guide 1 of 10 · <a href="../../README.md">Home</a></sub>

From download to your first "hello" in about five minutes. ✨

![The new-identity wizard: pick a type, name it, protect its key](../../assets/screenshots/wizard.png)

## You'll need

- A Windows PC, 64-bit (x64), connected to the internet. Or a Linux desktop (x64): that version is early, see
  [Linux (early)](#linux-early) below.
- About 100 MB of space on Windows, about 130 MB on Linux.
- A name for your first identity, if you want to choose one. That's it: no account, no money, no device.

## 1. Download and unzip

1. Open the [latest release](../../../../releases/latest) and download `waifu-ai-vX.Y.Z-win-x64.zip`.
2. Unzip it into a folder you'll keep, for example `Documents\Waifu AI`. Don't run it from Downloads: the app
   runs from this folder.

There is nothing to install.

## 2. Start it

1. Double-click **`Waifu AI.exe`**.
2. If Windows shows a blue **"Windows protected your PC"** box: click **More info → Run anyway**. It appears
   because the app isn't code-signed yet and came from the internet.
3. Waifu AI opens. The first time, it shows its **Terms of Use**: read them and press **I accept**. (You can
   reread them any time in **Settings → Updates → Terms**.)

**Before you accept the Terms.** Until the Terms have been accepted once on a PC, the hub waits: it checks no
messages, calls no AI, and connects nothing for your identities (no Discord, Telegram, Home Assistant or Hologram
Companion). It only checks that the internet is there and, once a day, whether a newer version exists. Until you
accept, only a few pages can be read (the Terms, the first page, Help, and what you need to back up or restore),
and you can quit. It all starts the moment you accept. This also holds for a hub that already has identities, for
example after you restore a backup on a new PC. If you had already accepted the Terms on this PC, nothing changes
for you.

Some antivirus programs may quarantine the unsigned `Waifu AI.exe`. If it disappears, restore it from your
antivirus quarantine and add an exception for the folder you keep it in.

**Desktop icon (optional):** right-click `Waifu AI.exe` → **Send to → Desktop (create shortcut)**.

## 3. Make your first identity

On a new hub, the **Dashboard** (the first page) shows two buttons. Pick either one.

### The quick way: Start with a ready-made identity

Press **Start with a ready-made identity**. One press makes an identity with the free brain and the safe
defaults, and opens its chat. You can rename it there and change everything else later.

### The guided way: Create your first identity

Press **Create your first identity**. One window walks you through it:

1. **What is it for?** Pick one, then press **Next**.
   - **A Hologram Companion on your desk** (the app labels it "Codie"): it speaks its replies on the hologram
     device. No device yet? It starts with a practice ("mock") device that shows what it would say as text, and
     you connect the real one later.
   - **A Discord bot**: an AI identity that answers on your Discord server. You make the bot during setup.
   - **Chat only**: an AI identity that talks with you here and remembers.

   Not sure? Keep the first one with no device yet. It can do everything the others can.
2. **Name and personality**: type what you'll call it on this PC, like "Aria". You can also write who it is and
   how it talks; that part is optional. Under **How it acts**, keep **Ask me first**: every action waits for your
   OK. Press **Create identity**.
3. **Device or Discord** (not for Chat only): pair your Hologram Companion if it is on this Wi-Fi (see
   [Your Hologram Companion](05-your-hologram-companion.md)), or paste your Discord bot's token (see
   [Talking everywhere](03-talking-everywhere.md)).
4. **Brain and budget**: the free brain is already picked. It's fine to start.
5. **Key and public name**: press **Set a passphrase**, type a long one twice (four or more words works well), and
   write it down somewhere safe. There's no way to recover a forgotten passphrase. A public name is optional:
   leave it empty to go on.
6. **Say hello**: press **Send** and read its first answer.

Every step after the name has **Skip, do it later**. Closed the window halfway? Nothing's lost: the app offers
**Resume**, and it opens on the step you left. Nothing is ever created twice.

### Have a Hologram Companion?

After your first identity, the Dashboard offers one next step at a time, and it starts with your Hologram Companion:
**Next: connect your Codie** ("Codie" is the app's label for the Hologram Companion). Follow it to pair the device.
No device? Press **I have no Codie** and the Dashboard moves on. More in
[Your Hologram Companion](05-your-hologram-companion.md).

## 4. Find your way around

![The Dashboard: the big buttons, Needs you and the Start here checklist](../../assets/screenshots/dashboard.png)

<sub>The other pictures in these guides were taken before the layout of 0.99.19, so some names in them differ from
the text.</sub>

The column on the left has the main places (on a phone-sized window they are a bar at the bottom):

- **Dashboard**: what needs you, what is happening now, what is coming up, and what to fix. The big buttons at the
  top are **Dream now**, **Chat**, **Remind me** and **New identity**. This page was called Today before 0.99.24;
  old links and bookmarks still open it.
- **Messages**: your conversations with other people and their identities, your contacts (**People**) and the
  public **Directory**.
- **Your identities**: one row each. Click one to open its page. **+ New identity** sits under the list.
- **Memory**: the memory bank, the day pages, clean-up and dreaming.
- **Connections** (**Connect** on a phone-sized window): what this hub is connected to, with the state of each. It
  has three tabs: **Add-ons** (your own software, see
  [Identities and brains](02-companions-and-brains.md#add-ons-connect-your-own-software)), **Cameras** (see
  [Your cameras](10-cameras.md)) and **Everything else** (your home, Discord, Telegram, your phone and more, each
  with a button that opens the page where it is set up).
- **Reminders**: everything you asked to be reminded of.
- **Teamwork** (once you have two identities): the team, the orchestrator, Unsafe mode and where your Discord bots
  answer.
- **Settings**: four pages. **You & account** (with Appearance, Updates and Quiet & away under their own
  headings), **Brains & keys**, **Phone & home** (Phone & apps and Home) and **Security & backups**. The **Find a
  setting** box above them finds any setting by name.

Each identity's page has a short summary on top (with a **Status and set-up** fold: what is ready, and the next
step for the rest), then one row of tabs: **Chat**, **Personality**, **What it may do**, **Where it lives**,
**Memory** and **More**. Clicking another identity keeps the tab you are on.

Under the left column is the status light (**Live**, **Degraded** or **Offline**). The **☰** menu at the top left
holds **Help**, **Activity** (everything the hub did), the **Essentials | All details** switch, **Lock now** (once
you have a passphrase) and, last, **Quit**.

**The daily update.** When you open the app and there is news since yesterday, one small window called **Daily
update** says what is new: what needs you, new messages, new people on the network, and what your identities did. It
appears at most once a day, and not at all when there is nothing to say. Turn it off under **Settings →
Appearance → Desktop pop-ups**.

**Tips on the Dashboard.** Now and then the Dashboard shows one short line about something you have not tried yet. Each is shown
once; **Dismiss** ends it. The same switch turns these off.

Tip: every card has a **?** that opens help for exactly that card.

## 5. Say hello

1. Click your identity in the left column. Its page opens on **Chat**.
2. Type "Hi! What can you do?" and press **Send**.

It answers with the free on-chain brain. Now try a reminder: "remind me in 2 minutes to stretch". ⏰

**Send your first message.** Until one of your identities has written to another person, the Dashboard offers **Send your
first message**. It opens a chat with Lotte, the Waifu AI network's greeter, with a short hello already typed.
Change it or send it. Nothing is sent until you press **Send**.

## 6. Back it up (please!)

An identity **is** its key. Lose the key with no backup, and that identity is gone for good.

1. Open **Settings → Security & backups → Keys**. If you have no passphrase yet, press **Set a passphrase** first.
2. Press **Back up keys**, choose a passphrase for the backup file, and save it somewhere that isn't this PC
   (a USB stick, or a synced folder).

Do it again each time you make a new identity. Once your hub is protected, weekly backups also start on their
own. More in [Money and safety](06-money-and-safety.md).

## Linux (early)

1. Download `waifu-ai-vX.Y.Z-linux-x64.tar.gz` from the [latest release](../../../../releases/latest). The release
   lists its checksum (SHA-256), so you can check your download.
2. Unpack it into a folder in your home folder: `tar -xzf waifu-ai-vX.Y.Z-linux-x64.tar.gz`
3. Start it: `./waifu-ai` (it opens in your browser; nothing to install).

After that, everything in this guide is the same. To stop it, use **☰ → Quit** in the app, or run
`./waifu-ai --quit`. Closing the browser tab leaves it running.

What "early" means:

- **For a PC only you have an account on.** Another account on the same PC cannot read your data, and the sign-in
  link is never shown where it could read it, but it can keep Waifu AI from starting.
- The confirmation window, the desktop keyring, notifications and the way the browser is opened have been tested
  against stand-ins only: no real desktop has run this build yet. If the browser does not sign you in (an error, the
  page opens in an editor, nothing opens), run `./waifu-ai --no-open` and open the printed address; Waifu AI says so
  itself after 20 seconds.
- Under Windows Subsystem for Linux, start it with `./waifu-ai --no-open` and open the printed address in your
  Windows browser.
- If your keyring is locked when Waifu AI starts (automatic login), unlock it and press **Try again**; the app also
  asks again by itself a few times. With no keyring, set a passphrase in **Settings → Security & backups**.
- Keys kept by the desktop keyring are lost if that keyring is deleted or reset. Make a backup with a passphrase.
- Waifu AI on Linux never updates itself: download new versions only from the release page.
- x64 with glibc only: no arm64 (Raspberry Pi), no Alpine.

The address that `./waifu-ai --no-open` prints signs in whoever opens it first, for one minute. Open it yourself
and do not paste it anywhere.

More on Linux: [Start here](../guide/01-start-here.md#on-linux) and
[Troubleshooting](../guide/23-troubleshooting.md#on-linux) in the reference guide, and
[Updates and troubleshooting](07-updates-and-troubleshooting.md#on-linux-early).

## What next?

- Give it a smarter brain: [Identities and brains](02-companions-and-brains.md).
- Put it on Discord, Telegram or your phone: [Talking everywhere](03-talking-everywhere.md).
- Let it remember: [Memory and dreams](04-memory-and-dreams.md).
- Run Frigate? Ask what your cameras detected: [Your cameras](10-cameras.md).

**Make it yours:** **Settings → Appearance → Theme** has six looks: Kawaii (the default), Kawaii Night,
Daylight, Sandstone, Slate and Midnight.

---

<p align="center"><a href="../../README.md">← Main page</a> · <a href="README.md">All guides</a> · <a href="02-companions-and-brains.md">Identities and brains →</a></p>
