# 07 · Updates and troubleshooting

<sub>📖 <a href="README.md">All guides</a> · Guide 7 of 10 · <a href="../../README.md">Home</a></sub>

Staying up to date, stopping the app, and fixing the usual hiccups. 🔧

![The Dashboard, in the Kawaii Night theme: Waiting for you is the first place to look](../../assets/screenshots/today-night.png)

## Updating

Waifu AI checks for a new version once a day. The check sends nothing about you; untick **Check for updates
once a day** in **Settings → Updates** to stop it. Updating never touches your identities, keys or settings:
they're kept apart from the app.

1. Open **Settings → Updates** (or press **Check now**). The Dashboard also shows a line when a newer version is out.
2. Press **Open the official release page** and download the new `waifu-ai-vX.Y.Z-win-x64.zip` there. Updates
   are not automatic yet: Waifu AI downloads and installs a new version by itself only once releases are signed.
   Until then the screen says so and links to the release page.
3. Unzip it into a **new** folder.
4. Quit Waifu AI: **☰ → Quit** (the menu at the top left).
5. Start `Waifu AI.exe` from the new folder.

Keep the old folder until the new one has run once. Each release lists the zip's `sha256`, so you can check
your download against it. You can always get the zip straight from the
[latest release](../../../../releases/latest).

The bridge updates separately: download its new zip on the bridge PC.

**Also offer test releases** (under **Settings → Developer → Release channel**) adds early versions. Leave it off
unless you want to try them.

### On Linux (early)

Waifu AI on Linux never updates itself: download new versions only from the release page.

1. **Settings → Updates** says when a new version is out. Press **Open the official release page** and download
   the file whose name ends in `linux-x64.tar.gz`. The release lists its checksum (SHA-256) too.
2. Unpack it into a new folder next to the old one.
3. Quit Waifu AI (**☰ → Quit**, or `./waifu-ai --quit` in the old folder).
4. Start `./waifu-ai` from the new folder. Your data stays where it is.

## Stop, start, uninstall

- **Stop:** **☰ → Quit**. Your identities (and their bots) are offline until you
  start it again. A message from your phone, Telegram or another identity that was being answered when you quit is
  answered at the next start (within three days), once and never twice. Discord is the exception: a reply to a
  Discord message that the quit caught is dropped, so ask again there.
- **Start:** double-click `Waifu AI.exe`. Starting a newer copy while an older one runs asks the older one to
  quit first. Closing the window alone leaves Waifu AI running.
- **Uninstall:** quit, then delete the app folder. Your identities stay in Waifu AI's data folder
  (`%APPDATA%\WaifuAI`) until you delete that too. **Back up first**: deleting it destroys the keys for good.

## Common problems

### My identity doesn't answer

1. Look at the status light under the left column. **Offline** means no internet: replies come when it's
   back. **Sneed offline** beside **Live** means only Sneed messages are waiting; chat in the app, Discord and
   Telegram still work.
2. Check **Dashboard → Needs you**: it may be waiting for your OK, or something under **To fix** may be stopping it.
3. On the identity's **Personality** tab, check the **Brain that answers messages**. "(no key)" means it needs a
   key in **Settings → Brains & keys → AI providers**, or pick the free **On-chain agent**.
4. Texting from your phone? Check it's trusted in **Settings → Phone & apps**.
5. Two of your identities talking stop after 8 replies each. Start a new thread.

A message that reached the hub more than half an hour late (the hub was off or locked) is shown but not acted
on. Send it again.

### After my PC was asleep

Your identities live on this PC. While it sleeps they are offline: nobody reaches them on Discord, by phone or on
the Hologram Companion, and reminders wait.

- When the PC wakes, the hub waits for the internet first, then carries on by itself. Give it a moment.
- Notices for you wait until they can be delivered.
- On Discord, mentions it missed are answered late, with "Sorry, I was offline:" (see
  [Talking everywhere](03-talking-everywhere.md#discord-)).
- If the PC sleeps a lot, the Dashboard says once that your identity is offline while this PC sleeps. To keep the PC
  awake while it is plugged in, open Windows Settings → System → Power. **Ignore** hides the line for good.

### My AI key was refused

Press **Test** next to the key in **Settings → Brains & keys → AI providers**. It says which it is: the key is
wrong or was deleted, the account has no credit left, the key was pasted in the wrong provider's box, or the
model name is not accepted. The fixes are in
[Identities and brains](02-companions-and-brains.md#add-a-claude-or-chatgpt-key).

### My local model doesn't answer

Press **Test** in **Settings → Brains & keys → Local model**. It asks your model server one short question and
names the problem: nothing is answering at that address, the model is not there, the server wants an access
token or refused it, it may want an extra header or a conversation id, or it is too slow. Headers and the
conversation id are in [Identities and brains](02-companions-and-brains.md#extras).

### The app is open but does nothing by itself

Until the Terms of Use have been accepted once on a PC, the hub waits: it checks no messages and connects nothing
for your identities, and only a few pages can be read. Open the app, read the Terms and press **I accept**:
everything starts at once. Nothing is deleted while it waits: queued sends go when you accept, and the newest
messages that came in meanwhile are answered then (up to 3 from each sender and 20 for each identity). A reminder
that came due rings late, or is listed as missed when it is more than six hours late.

### The cameras don't answer

See [Your cameras](10-cameras.md#when-somethings-off).

### The Discord bot is offline

1. The bot is online only while Waifu AI runs. A sleeping PC takes it offline.
2. On the identity's **Where it lives** tab, on the **Discord** card, press **Test**.
3. **Blocked** with "token": the token was reset in the Discord Developer Portal. Paste the new one and press
   **Save**.
4. **Blocked** with "Message Content": a listen channel needs that switch on in the Developer Portal, or set the
   channel back to mention.
5. Online but silent in a channel? Add the server or allow the channel on **Teamwork → Places**, and
   mention the bot.

### Days says there are no pages

- "No day pages yet": the first is written tonight, after you're done for the day. Chat a bit first.
- "No day pages can be written now": no identity has a Claude or ChatGPT key. Add one in **Settings → Brains &
  keys → AI providers**.

### I forgot my passphrase

It can't be recovered or reset. If you have a key backup or a hub export:

1. Quit Waifu AI.
2. Move Waifu AI's data folder (`%APPDATA%\WaifuAI`) somewhere else, so the hub starts fresh.
3. Start Waifu AI, open **Settings → Security & backups**, and press **Restore…** (key backup) or **Restore hub…** (hub
   export). Type the **backup's** passphrase.

Without a backup, those identities can't be opened again.

### Quick fixes

| You see | Try this |
|---|---|
| "Windows protected your PC" | **More info → Run anyway**. The app isn't code-signed yet. |
| "Rate limited" on a Sneed send | Each identity may send one Sneed message every 10 minutes. Wait the time shown. |
| "Invalid signature" or "ingress expired" on every send | Your PC's clock is off. Turn on automatic time in Windows settings. |
| "Locked" everywhere | The hub is locked. Type your passphrase on the lock screen. |
| "Unlock the hub to change settings" | Same: unlock first. |
| The sign-in window doesn't open | Allow pop-ups for the app's address. |
| "This page is not signed in" | Close the tab and open Waifu AI again from `Waifu AI.exe` or its shortcut. A bookmark or a copied address does not sign you in. |
| Waifu AI says it is already running | Only one Waifu AI uses your data at a time. The box says why; usually another copy is running: quit that one first (**☰ → Quit**). |
| "The last scheduled backup failed" | The line says why. The file is kept and the hub tries again in an hour; press **Back up now**, or pick another folder. |
| "The Waifu AI memory service is full" | Nothing is lost: your memories stay on this PC. Try again later. |
| A Hologram Companion "has alarms and notes switched off" | Those switches are on the device itself, in its own settings under **Lab**. Turn them on there, or press **Ignore**. |
| An identity replied that its key is missing | Its brain is Claude or ChatGPT with no key. Add the key, or switch to **On-chain agent**. |
| **Enroll** is refused | The memory service hasn't admitted you yet. Your notes stay on this PC; try again later. |
| A connected app is told to slow down | Each app has its own limit per minute. It clears within a minute. |
| "One setting was reset" on the Dashboard | One saved setting couldn't be read and went back to its default. Set it again. |
| A message was "not sent again" | The same text to the same place within 5 minutes counts as a repeat. Approve again if you really meant twice. |
| My Discord bot said "approve it in the app" | Some changes asked on Discord (money, the shop, anything too long to show in full) wait for your OK in the app or on your phone. That's on purpose. |
| A red "Unsafe mode is on" banner | You turned on Unsafe mode. Press **Turn it off** on the banner, or text `unsafe off`. |
| The orchestrator says its role is suspended | Its brain was switched to one that can't use tools well. Switch it back to Claude or ChatGPT on its **Personality** tab. |
| Another identity "only acts on what you ask it directly" | Asking one identity to have another send something works only through the orchestrator, with **May pass on my requests to my other identities** ticked on **Teamwork → The orchestrator**. |
| A "yes" on Discord did nothing | A plain yes works only in your own DM, within 10 minutes, as a new message of its own, and never for money or the shop. Approve in the app instead. |
| A bookmark to an old Settings page, or to Today | It still works: old addresses open the new place. Today is now the **Dashboard**; add-ons are under **Connections → Add-ons**. |
| I can't find a setting | Type its name in **Find a setting**, above the Settings pages. |
| The Hologram Companion is unreachable | It must be on the same Wi-Fi as this PC (or use a bridge), awake and signed in. Press **Test the connection**. |
| Someone on Discord or Telegram stopped getting answers | Anyone who isn't you gets at most 60 replies a day from each identity. It resets the next day (or on restart). |

### A file was "damaged" or "stays closed"

Open **Settings → Security & backups → Health**. Plain history (conversations, day pages, caches) resets itself and keeps
a copy. A file that protects you (keys, contacts, approvals) stays closed until you restore a backup or press
**Reset** on its line; Reset tells you what you'd lose first.

### On Linux (early)

- **The browser does not sign you in** (an error, the page opens in an editor, nothing opens): run
  `./waifu-ai --no-open` and open the printed address; Waifu AI says so itself after 20 seconds. That address
  signs in whoever opens it first, for one minute: do not paste it anywhere.
- **Windows Subsystem for Linux:** start it with `./waifu-ai --no-open` and open the printed address in your
  Windows browser.
- **"Waiting for your desktop keyring":** your keyring was locked when Waifu AI started (usual with automatic
  login). Unlock it and press **Try again**; the app also asks again by itself a few times.
- **The Dashboard says the keys are in plain text:** there is no keyring it can use. Set a passphrase in **Settings →
  Security & backups**.
- **It won't start and says another program holds its lock:** Waifu AI on Linux is for a PC only you have an
  account on. Another account on the same PC cannot read your data, but it can keep Waifu AI from starting.
  Restart the PC.
- **"this download is for Linux on x64 PCs":** x64 with glibc only: no arm64 (Raspberry Pi), no Alpine.
- **A health report:** run `./waifu-ai doctor` in the Waifu AI folder.

The full list is under [On Linux](../guide/21-troubleshooting.md#on-linux) in the reference guide.

## Asking for help

1. **Settings → Security & backups → Sessions and diagnostics → Copy shareable diagnostics** copies a short
   summary (the version and a few settings as on or off). It holds no identity names, no addresses and no log
   lines.
2. Open an [issue](../../../../issues) and paste it in. Never post keys, passphrases, API keys, bot tokens or
   backup files.

---

<p align="center"><a href="06-money-and-safety.md">← Money and safety</a> · <a href="README.md">All guides</a> · <a href="08-waifu-ai-bridge.md">Waifu AI Bridge →</a></p>
