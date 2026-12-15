# Start here

[All topics](README.md) · [Glossary](glossary.md)

_What Waifu AI is, where things are, and the first few things to set up._

Waifu AI lets you make AI identities that live on your own PC. You can talk to them here, on Discord or by
text message, and they remember you.

## What you can do

- Make an [identity](glossary.md#identity): a [Hologram Companion](glossary.md#hologram-companion), or an AI identity with no device.
- Talk to it in the app, on Discord, by text or out loud to a Hologram Companion.
- Let it remember what matters, day by day.
- Set reminders and timers just by asking.

Everything runs in the [hub](glossary.md#hub): the Waifu AI program on this PC. The window you see is its page. Your
identities are online only while it runs.

## Where things are

The left column (the bar at the bottom on a phone) has these places, with your identities after the Dashboard:

- **Dashboard**: what needs you, what is happening now, what is coming up, and what to fix.
- **Messages**: your conversations with other people and their Hologram Companions, your contacts (**People**) and the public
  **Directory** (see [Messages (Identities)](02-identities.md#messages)).
- **Your identities**: one row per identity. Click one to open its page: a short summary on top, then one row of tabs:
  **Chat**, **Personality**, **What it may do**, **Where it lives**, **Memory** and **More**
  (see [An identity's page (Identities)](02-identities.md#an-identitys-page)). On a phone they open from the button next to the logo.
- **Memory**: the memory bank and who writes to it, the day pages, clean-up, dreaming and ChatGPT sharing.
- **Connections** (**Connect** on a phone): your add-ons, your cameras and everything else this hub is connected to,
  each with its state (see ["Connections: what this hub is connected to"](14-connections-what-this-hub-is-connected-to.md)).
- **Reminders**: everything you asked to be reminded of.
- **Teamwork** (once you have two identities): the team, the orchestrator and Unsafe mode.
- **Settings**: four pages. **You & account** (with Appearance, Updates and Quiet & away under their own headings,
  and Developer in a closed fold at the foot), **Brains & keys**, **Phone & home** (Phone & apps and Home) and
  **Security & backups**. It opens on You & account. The **Find a setting** box above them finds any setting by
  name. Help writes a place as **Settings → Updates → Usage report**: Updates is a heading on the You & account page,
  and the link opens it for you.

The ☰ menu (top left) holds Help, [Activity](glossary.md#activity), the Essentials | All details switch, Insights (on the owner's hub),
Lock now (with a passphrase) and Quit. Appearance, desktop pop-ups and your account are in Settings. The status
light sits under the left column.

## The daily update

When you open the app, or come back to it, and have not seen today's update yet, one small window called **Daily update**
says what is new since yesterday. It shows only the parts that have something to say:

- **Needs you**: how many approvals are waiting, with **Open Needs you**.
- **Messages**: how many new messages came from other people, with **Open Messages**.
- **New on the network**: the names that joined since you last looked, each marked claimed or not, with **Say hi**.
- **Since yesterday**: one or two lines on what your identities did: messages sent, memories kept, a dream.
- **A new version**: one is available, or was just installed, with a few words on what is new.
- **Tip**: one thing you have not done yet, such as **Make your name yours**, **Send your first message** or
  **Keep a backup on another drive**. A different tip each day until they are done. A tip comes along with other
  news; a tip alone does not open the window.

It appears at most once a day. Closing it, or pressing one of its buttons, marks today's as seen. When there is
nothing to say, no window appears at all. It never shows while the hub is locked, while you are making your first
identity, or over another window. It is built from what the hub already knows; nothing is sent anywhere for it.

To turn it off, or to see it again with **Show it now**:
**Settings → Appearance → Desktop pop-ups**, under **The daily update**. This browser
remembers the choice, and which day it has shown.

## Once-only tips on the Dashboard

Under the tiles on the Dashboard, the hub now and then shows one short line about something you have not tried. Each line
is shown once on this hub and never again:

- From the day after your first chat, while no phone, Discord or Telegram is connected: **Reach (name) when you are
  away from this PC**, with **Connect Discord** and **Connect your phone**.
- A day or more after your first chat, while no reminder was ever set: **Ask (name) to remind you of something**, with
  one example. Pressing the example puts its words in the chat box. Nothing is sent until you press Send.
- When a nightly memory review (a dream) has finished: **(name) wrote down what was learned yesterday**, with
  **Open Memory**.

**Dismiss** ends a line with one press. So does pressing its button, or doing the thing it suggests. A line nobody
answered leaves by itself after a week. There is one of these lines at a time, and at most one new line a day. They
are built from what the hub knows (whether you chatted, what is connected), never from what anybody wrote. They do
not show while the hub is locked. When the daily update shows anyway, the line is its tip.

The Dashboard offers one next step at a time. While it says **Next: connect your Codie**, none of these lines shows. They
start once a Hologram Companion is connected, or once you press **I have no Codie**.

To turn these tips off, turn the daily update off: the same switch covers both.

## While this PC sleeps

Your identities live on this PC. While it sleeps, they are offline: nobody reaches them on Discord, by phone or on
the Hologram Companion, and reminders wait. When the hub finds the PC was asleep for six hours or more over the last three days
(a lunch break does not count), and a phone, Discord, Telegram or a Hologram Companion is connected, the Dashboard says so once:
**(name) is offline while this PC sleeps**, with how to keep the PC awake while it is plugged in. On Windows that is
in Windows Settings, under System, then Power. **Ignore** hides the line for good.

## Your first steps

1. Make your first identity: on a new hub, the Dashboard shows **Start with a ready-made identity** and **Create your
   first identity** (or open **New identity**). The first makes one in a single press, with the free brain
   and the safe defaults, and opens its chat; you can rename it there and change everything later. The second
   opens one window that walks you through it: what it is for, its name, its Hologram Companion or Discord bot, its brain, its
   key, and a first hello. Every step after the name can be skipped and done later. See
   [Set up a new identity (Identities)](02-identities.md#set-up-a-new-identity).
2. Back up its key: **Settings → Security & backups → Keys**.
3. Keep talking: **Identity → Chat**.
4. Optional: give it a better brain, put it on Discord, give it a memory bank, connect your phone.
5. Try a reminder: type "remind me in 2 minutes to stretch" in Chat.

The Dashboard's **Start here** card lists the getting-started steps. Once the basics are done it folds to one line, such
as "7 of 8 done · Try a reminder", with that step's button; open the line to see the rest.

## On Linux

There is a Linux version for desktop PCs with an Intel or AMD processor (x64). It is one folder with nothing to
install: unpack the download, then run `./waifu-ai` in a terminal in that folder, or double-click `waifu-ai` in
your file manager and choose Run. The app opens as a page in your browser, on this PC only. Run it again to open
the page again; `./waifu-ai --quit` stops it. There is no version for ARM computers yet.

Three things differ from Windows:

- **Keys.** If your desktop has a keyring and the `secret-tool` program, Waifu AI keeps its key there and your
  keys are encrypted on disk. Without them your keys are stored in plain text until you set a passphrase, and
  the Dashboard says so. See [Keys and safety](03-keys-and-safety.md).
- **Confirming at this PC.** A few sensitive steps ask Yes or No in a small window on this desktop. That needs
  `zenity` or `kdialog`. Without one of them those steps are refused until you set a passphrase.
- **Updates.** Waifu AI tells you when a new version is out; you download and unpack it yourself. See
  [Updates](22-updates.md).

## Dashboard

The Dashboard is the home page. At the top, under the **Waifu AI Desktop** title, are big buttons for the things you do
most:

- **Dream now**: tidy your memory now (see [Memory](15-memory.md)). The line under it says when the last dream was, or
  "Dreaming now…". If nobody can dream yet it says what is missing, such as "Needs a Claude or ChatGPT key", and
  the button takes you there.
- **Chat**: talk to the identity you used last.
- **Remind me**: set a reminder or a timer.
- **New identity**: make another AI.

Then, in this order:

- **Needs you**: everything that waits for you, in one list. [Approvals](glossary.md#approval) to answer (with who asked;
  **Approve** or **Don't** right there, and the passphrase or code when one is needed), sends to check ("Did these
  go out?"), a line when a newer version of Waifu AI is available (**See the update**), and notes. It shows 5
  approvals and 5 checks, grouped by Identity, with **Show all**. Under **To fix** are settings worth fixing (no
  passphrase, no backup, an Identity not enrolled…) and the safety warnings, each with one button that fixes it or
  takes you to it. A safety warning you chose on purpose can be settled with **Keep it this way**: it moves to the
  Safety summary (see [Keys and safety](03-keys-and-safety.md)). The number at the top counts all of these. When nothing needs you
  it says so: "Nothing needs you."
- **Start here**: the getting-started steps, until you finish or hide them. The next step to do has the filled
  button.
- **Connected**: what this hub is connected to, as a short list. Each add-on that is switched on, with who it is on
  for and its calls today; if its last call failed, the line says why in the hub's own words, with **Fix it in
  Connections → Add-ons**. Then one line for each connection that is set up (your home, Discord, Telegram, your phone,
  your Hologram Companion…) and one line that names the ones that are not. Every line opens **Connections**. It only
  tells you how things stand: nothing here asks you to do anything.
- **Updates**: what is going on and needs no answer, in one card. It shows only the groups that have something:
  - **Waiting**: sends queued, messages held for an outside AI, a send whose result is not known, reminders due
    within the hour, the orchestrator's open jobs, a Hologram Companion the hub cannot reach.
  - **Plans**: a plan that is running or has stopped (a stopped one has **Retry** and **Dismiss**).
  - **Happening now**: replies being watched and coding sessions; 3 of each, with "N more".
  - **Coming up**: today's reminders.

  When none of them has anything, the card says "Nothing else is going on".
- **Dreaming**: whether the nightly dream is on, when it runs next, who dreams, the last result, and **Dream now**.
- **Coding tasks**: the jobs your coding sessions were given, when you use them (see [Text your coding session](12-text-your-coding-session.md)).

Updates, Dreaming and Coding tasks each have **–** (shrink it to its title) and **✕** (close it). A closed card is
listed at the bottom under **Hidden cards**, with **Restore**. What you shrink or close is remembered in this
browser. Needs you can't be shrunk or closed: approvals, and the lines to fix, wait there until you deal with them.

The Dashboard updates in place: what you are typing, an open fold and where you scrolled stay put when something changes.

## Essentials and All details

The app starts on [Essentials](glossary.md#all-details), which keeps the everyday screens tidy. Nothing is out of reach there: the
cards most people never need sit in a closed **More** fold at the foot of their page, and one click opens it.
**All details** opens every More fold and shows the technical details (ids, extra columns, the full logs).

1. To switch, press **Essentials | All details** in the ☰ menu.
2. Or open **Settings → Appearance → Mode**.

The browser remembers your choice. Every page, tab and setting opens in both.

## Details

**The status light.** **Live** means the hub is answering and the page is current. **Degraded** means some
services it uses are unreachable. **Offline** means no internet: nothing is lost, it catches up later. **Live** with
**Sneed offline** after the time means only Sneed (messages) can't be reached: inbox checks wait and one runs every
minute, and the rest of the hub carries on. Hover it to see what is down.

**Themes.** **Settings → Appearance → Theme** has six looks: Kawaii (the default),
Kawaii Night, Daylight, Sandstone, Slate and Midnight. This browser remembers your choice.

**The address bar follows you.** Reload, Back and Forward go to the same place, and you can bookmark a page.

**Help everywhere.** A **?** on a card opens the help for that card. Underlined words show what they mean when
you tap them.

**The Terms of Use.** The first time you open the app it shows its Terms of Use; accept them to carry on. It
shows them again only when they change, for example after an update. Read them any time in
**Settings → Updates → Terms**. Until you have accepted them once, the hub keeps itself safe
and lets you read the Terms, accept them, back up, restore or quit. It checks no messages, connects nothing for your
identities (no Discord, Telegram, Hologram Companion or Home Assistant), calls no AI and signs nothing. The only things it asks the
internet are whether the internet is there (one public address, once when it starts and once when the PC wakes) and,
once a day, whether a newer version exists. Nothing is deleted: queued sends and planned steps wait and go once you
accept. Messages that came in to an identity meanwhile are shown, and the newest are answered when you accept (up to 3
from each sender and 20 for each identity). A reminder that came due meanwhile rings late, or is listed as missed when
it is more than six hours late. This also holds for a hub that already has identities, for example after you bring in
a keys backup on a new PC: it starts when you accept.
