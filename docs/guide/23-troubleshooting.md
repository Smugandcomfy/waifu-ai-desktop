# Troubleshooting

[All topics](README.md) · [Glossary](glossary.md)

_What to do when she doesn't answer, the bot is offline, Days is empty, or you forgot your passphrase._

Most problems have a short fix. Find yours below; if nothing helps, the log and the diagnostics at the end help
someone else help you.

## She doesn't answer

1. Look at the status light under the left column (in the header on a phone). **Offline** means no internet: replies come when it is back.
   **Sneed offline** beside **Live** means only Sneed messages are waiting; chat in the app, Discord and Telegram still work.
2. Open Dashboard → **Needs you**: she may be waiting for your OK, or something under **To fix** may be stopping her.
3. On **Identity → Personality**, check the **Brain that answers messages**. "(no key)" means it
   needs a key: add one in **Settings → Brains & keys → AI providers**, or pick
   **On-chain agent** (free).
4. If you texted from your phone, check it is trusted: **Settings → Phone & apps**.
5. Between two of your identities, a thread stops after 8 replies each. Start a new one.

A message that reached the hub more than half an hour late (the hub was off or locked) is shown but not acted
on. Send it again.

## The bot is offline

1. The bot is online only while Waifu AI runs on this PC. A sleeping PC takes it offline.
2. Open the **Discord** card on **Identity → Where it lives** and press **Test**.
3. **Blocked** with "token": the token was reset in the [Developer Portal](glossary.md#developer-portal). Copy the new one, paste it and
   press **Save**.
4. **Blocked** with "Message Content": a listen channel needs that switch on in the Developer Portal, or set the
   channel back to mention.
5. Online but silent in a channel: add the server or allow the channel under **To finish setting up**, and mention
   the bot.

## Days says no pages

- "No day pages yet": the first is written tonight, after you're done for the day. Talk to your identity first.
- "No day pages can be written now": no identity has a Claude or ChatGPT key. Add one in
  **Settings → Brains & keys → AI providers**.

## I forgot my passphrase

The passphrase can't be recovered or reset. If you have a key backup or a hub export, you can still bring your
identities back:

1. Quit Waifu AI.
2. Move the data folder (below) somewhere else, so the hub starts fresh.
3. Start Waifu AI, open **Settings → Security & backups**, and press **Restore…** (a key backup) or
   **Restore hub…** (a hub export). Type the **backup's** passphrase.

Without a backup, those identities can't be opened again.

## Waifu AI says it is already running

Only one Waifu AI uses your data folder at a time, and a running one is never replaced. When you start it again,
it normally just opens the one that is running. If it can't, a box says why:

- **"Waifu AI is still starting…"**: wait a minute, then start it again.
- **"another Waifu AI … is using this data folder"**: another copy is running. Quit that one first (☰ → **Quit**).
- **"…already running on this data folder but is not responding"**: the running copy is stuck. Open Task Manager,
  go to **Details**, pick the process with the number (PID) the message names, and press **End task**. Then start
  Waifu AI again. If the message says the number comes from an old lock file, check the process's name first: it
  may be another program.
- **"Another program is holding this hub's lock name"**: restart the PC, then start Waifu AI again.
- **"There is a folder named hub.lock in this hub's data folder"**: something made a folder where Waifu AI keeps its
  lock file. Waifu AI never deletes it. Open the data folder, move or rename the `hub.lock` folder, then start
  Waifu AI again. Restarting the PC does not help here.

The box also says where the log is. When the running copy was not answering, or another program held the lock,
**Settings → Security & backups → Health** keeps a line about the refused start until
you hide it.

**"Waifu AI stopped responding", with Restart and Wait.** The app checks itself every half minute. After three
misses it asks. **Wait** gives it more time. **Restart** closes it and starts it again; Health then says it was
restarted.

Don't run an older copy of Waifu AI on the same data while a newer one runs. Quit the newer one first.

## Other common problems

- **"Rate limited" on a Sneed send**: each identity may send one Sneed message every 10 minutes. Wait the time
  shown; it never retries by itself.
- **The sign-in window doesn't open**: allow pop-ups for the app's address.
- **"This page is not signed in"** or **"That launch link was already used or has expired"**: close the tab and
  open Waifu AI from its icon again. The icon signs the page in; a bookmark or a copied address does not.
- **"The last scheduled backup failed"** on the Dashboard or in Health: the line says why. The file is kept and the hub
  tries again in an hour; press **Back up now**, or pick another folder. See [Keys and safety](03-keys-and-safety.md).
- **"No backup has been verified yet"**: back up once with this version (**Back up now**, or **Back up keys**).
- **"The Waifu AI memory service is full"** when you enrol: nothing is lost, your memories stay on this PC. Try
  again later.
- **ChatGPT memory sharing, roaming or a saved draft shows an error**: see [ChatGPT, roaming and drafts](16-chatgpt-roaming-and-drafts.md).
- **Enroll is refused**: the memory bank hasn't admitted you. See [Set up the memory bank (optional) (Memory)](15-memory.md#set-up-the-memory-bank-optional).
- **"Unlock the hub to change settings"**: nothing in Settings can be changed while the hub is locked. Type
  your passphrase on the lock screen first.
- **"A restore was interrupted and could not be undone"** (a red line on every page): the hub changes nothing until
  you choose. **Repair** tries again to put every file back as it was before the restore. **Keep the current state**
  leaves the files as they are and lets the hub work again. **Restore a backup…** puts a backup in their place; if
  that restore is stopped or fails, you are back at this choice. On a hub with a passphrase, choose Keep first:
  the hub does not unlock while it waits for a repair. **Download the snapshot** saves the copies from before the
  restore and the files as they are now in one file, encrypted with a passphrase you type for it (they hold your
  keys); it changes nothing in the hub.
- **"One setting was reset" on the Dashboard**: a saved setting could not be read, so that one went back to its default.
  Set it again; everything else is as you left it.
- **A connected app is told to slow down**: each connected app, device and coding session has its own limit
  per minute. It clears by itself within a minute.
- **A real Hologram Companion is unreachable**: it must be on the same Wi-Fi as this PC (or use a bridge). See
  [Your Hologram Companion](18-your-hologram-companion.md).

## On Linux

- **Nothing opens when I start it.** Without a desktop session (a text console, or over ssh) no browser can be
  opened: `./waifu-ai` prints the page's address instead (a line starting with `UI:`). Open that address in a
  browser on the same PC. That line is the key to your app for one minute: do not paste it anywhere.
- **The browser says it cannot open a file in a folder named `waifu-ai-open`, the page opens in an editor, or
  nothing opens.** Waifu AI hands your desktop a small private page that signs you in, instead of putting the
  sign-in link where other accounts could see it. Your desktop opens it with whatever it uses for web page files,
  which on some PCs is an editor or a browser that may not read it. Run `./waifu-ai --no-open` in a terminal: it
  prints a line starting with `UI:`; open that address in your browser yourself. Waifu AI says so itself in the
  terminal when a page has not signed in after 20 seconds, and again at the next start.
- **The browser Waifu AI started behaves oddly (a program it needs is not found).** A browser that Waifu AI starts
  gets a short list of settings and only the system's program folders. Start your browser yourself first, then
  start Waifu AI: it then only hands the page to the browser that is already running.
- **Windows Subsystem for Linux.** Waifu AI does not open a Windows browser from inside it. Start it with
  `./waifu-ai --no-open` and open the printed address in your Windows browser.
- **"this download is for Linux on x64 PCs".** The Linux version runs on Intel and AMD processors only. There is
  no version for ARM computers (such as a Raspberry Pi) yet.
- **Double-clicking does nothing.** Some file managers open scripts in an editor or ask first. Start it from a
  terminal in the Waifu AI folder with `./waifu-ai`, or allow running it as a program in the file's properties.
- **"Waifu AI cannot show its confirmation window on this PC".** Install `zenity` (or `kdialog` on KDE) and start
  Waifu AI from your desktop session, or set a passphrase in
  **Settings → Security & backups**: with a passphrase the app asks for it instead of the window.
- **The Dashboard says the keys are in plain text.** The line says why the desktop keyring is not used (for example,
  `secret-tool` is not installed, or there is no keyring in this session). Set a passphrase, or install
  `secret-tool` (the package is called `libsecret-tools` or `libsecret`), sign in to your desktop and start Waifu
  AI again.
- **"Waiting for your desktop keyring".** The hub's key is in your desktop keyring, and the keyring was locked or
  not running when Waifu AI started (this is usual with automatic login). Unlock the keyring and press **Try
  again** on that screen. Waifu AI also asks again by itself a few times in the first half hour, then stops so
  that unlock windows do not pile up; it asks once more each time you open the app. Nothing was changed, and
  nothing else is used in the keyring's place.
- **"Your keyring did not give the key".** The keyring answered without the key. Most often it is still locked
  (for example, its unlock window was closed): unlock it and press **Try again**. Only if the keyring really does
  not hold the key (a new PC, a new account, or a new keyring after a password reset) restore from a backup made
  with a passphrase. Waifu AI never puts a new key in a keyring while your files depend on the old one.
- **"The keyring is switched off for this start".** Waifu AI was started with `WAIFU_NO_KEYRING=1`, and this hub's
  keys are in the keyring. Quit it and start it again without that setting.
- **Start at login is refused.** The Waifu AI folder is somewhere other accounts can change, such as the system's
  temporary folder or a shared folder. Move it into your home folder and start it from there.
- **A PC you share.** Waifu AI is made for a PC only you use. Another account on this PC cannot read your data,
  and the sign-in link is never put where it could read it. It can keep Waifu AI from starting (the message says
  another program holds its lock): restart the PC.
- **A copy that does not respond.** Find its process number in the message, then in a terminal run `kill` with
  that number (your system monitor can end it too). Then start Waifu AI again.
- **The doctor.** In the Waifu AI folder run `./waifu-ai doctor`; it prints the report in the terminal. Add
  `--shareable` for one without folder paths, Hologram Companion addresses or identity IDs.
- **The log** is `helper.log` in the data folder: the `waifu-ai` folder inside `.config` in your home folder.

## Where the log is

The hub writes a log called `helper.log` in its data folder, `%APPDATA%\WaifuAI` on Windows (paste that into
File Explorer's address bar). It holds no keys.

The data folder used to have another name. The first start of this version renames it to `WaifuAI` and leaves a
shortcut under the old name in the same place, so an older version of Waifu AI still finds your data: leave that
shortcut alone. If another program (often OneDrive or antivirus) has a file in the folder open, nothing is renamed:
a note at the top of the app says so, your data stays where it was, and the next start tries again. A data folder you
chose yourself is never renamed.

**Copy shareable diagnostics** on
**Settings → Security & backups → Sessions and diagnostics** copies a short summary
(the version and a few settings as on or off), ready to paste when you ask for help. It holds no identity names,
no addresses, no paths and no log lines. **Copy the doctor's report** beside it copies what
`Waifu AI.exe --doctor --shareable` prints (see the doctor below), without folder paths, Hologram Companion addresses or
identity IDs.

After Waifu AI stopped unexpectedly, the notice at the top has **Copy diagnostics**. That report is fuller: it
includes your identities' names and IDs and the last lines of the log, with tokens and keys removed. Read it
before you post it where others can see it.

## Details

**The doctor.** Run `Waifu AI.exe --doctor` from the Waifu AI folder. It writes a
report and opens it. It checks the data folder, whether Waifu AI is running, the data folder's lock (free, held
by the running copy, or held by one that does not answer), whether it was restarted after it stopped responding,
that every file can be read, how your keys are kept, your clock and each Hologram Companion address. It only reads and
prints no keys. The report shows folder paths, each Hologram Companion's address and the start of each identity's id; run
`Waifu AI.exe --doctor --shareable` for a report without those, to post where others can read it.
