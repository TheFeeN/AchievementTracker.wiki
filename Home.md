# Achievement Tracker

This page is the help desk. It covers what to check when something looks wrong, what the app can
and cannot do, and how to tell a connection actually worked.

**Setup instructions are not here.** They ship with the app, in the `README.md` inside the download,
and the same file is in the repository at
[`docs/RELEASE-README.md`](https://github.com/TheFeeN/AchievementTracker/blob/master/docs/RELEASE-README.md).
Keeping them in one place means they cannot drift apart from each other. Come back here when
something does not behave.

## Contents

- [Is this safe to run?](#is-this-safe-to-run)
- [Did it actually work?](#did-it-actually-work)
- [Steam problems](#steam-problems)
- [Xbox problems](#xbox-problems)
- [PlayStation problems](#playstation-problems)
- [The app itself](#the-app-itself)
- [Questions people ask](#questions-people-ask)
- [What is not supported](#what-is-not-supported)
- [Reporting a bug](#reporting-a-bug)

---

## Is this safe to run?

Reasonable question to ask first, so here are the answers with the reasons rather than just
reassurance.

### It only ever reads

It never unlocks, writes to, or modifies anything on any platform. It does
not touch a running game's memory and does not inject code into anything. That is checkable in the
source: the whole app makes four POST requests, and all four are sign-in or token exchanges except
one, which is a batched read of playtime that uses a POST body only because around a thousand game
IDs will not fit in a URL. There are no PUT, PATCH or DELETE requests anywhere. Steam's local files
are opened read-only, and the one registry key it reads is read-only too.

### Nothing phones home

No telemetry, no analytics, no crash reporting, and no update check. A
crash is written to a log on your own disk and nothing is transmitted. Outbound traffic goes only to
Valve, Microsoft, Sony and OpenXBL, plus three things you click deliberately: this repository,
Microsoft's sign-in page, and a Google search when you use "Find guide". That last one does mean
Google sees what you searched for.

### Your credentials are encrypted

They are protected with Windows' own Data Protection API, tied to your Windows
account, and each one is only ever sent to the service it belongs to. A side effect worth knowing:
moving to a new PC or a new Windows user means re-entering them, which is expected rather than a
fault.

### The honest caveat

Steam's API is official and documented. The other two are not. PlayStation
works by talking to the same endpoints Sony's own app uses. Xbox uses two routes: your library and
achievements come through OpenXBL, an independent third party unaffiliated with Microsoft or with
this app, and if you turn on real-time unlocks the app also signs in with Microsoft directly and
holds a connection open to Xbox Live's own endpoints. Automated access of this sort may sit outside
those platforms' terms of service. The realistic worst case is a temporary rate limit, and the risk
sits with the account you connect. If that is not a trade you want to make, connect only Steam.

---

## Did it actually work?

Every connection screen tells you it succeeded. Here is how to confirm it independently, which is
worth doing because two of these used to report success when they had not fully worked.

### Steam

Setup should say `Connected as <your persona name>`, and your library should populate. If
it connects but the library is empty, that is almost always the Game details privacy setting rather
than a bad key. See [Steam problems](#steam-problems).

### Xbox

Setup should say `Connected as <your gamertag>`. Your library sync starts when the app
launches, not when you first open the Xbox tab, and on a large account the first one takes a while.

### Xbox real-time unlocks, if you turned them on

This is the one worth checking properly. Open
Settings, then Xbox, and look at the real-time unlocks row. It should show as connected. If it is
still offering to connect, the sign-in did not stick. **In builds from `0.53.8` to `0.54.3` the
sign-in offered during first-run setup saved nothing at all**, so if you set it up that way on one of
those builds, do it again from Settings, where it always worked. Fixed in `0.54.4`.

### PlayStation

Setup should say `Connected as <your online ID>`. If PlayStation reads as not
connected even though you pasted a token and saved, you probably used plain **Save** rather than
**Test & Save**. A changed token is stored but deliberately left inactive until it has been
validated. Select the PlayStation tab in Settings and press Test & Save.

### Any platform

Settings, then Health, shows the state of every connection and is the one screen
guaranteed never to contact anything. It is a good first look at any problem.

---

## Steam problems

### Nothing appears at all, or the library loads empty

Almost always the **Game details** privacy setting. Steam's achievement API returns nothing without
it, and it is a **different toggle from your overall profile visibility**, which is what makes it so
easy to miss. Steam, then Profile, then Edit Profile, then Privacy Settings, then set **Game
details** to Public.

This one is worth explaining because the app used to handle it badly. Steam signals a private Game
details setting by answering with a perfectly normal, successful response that simply contains no
games, which is indistinguishable from an account that owns nothing. It does not return an error. In
`0.54.0` and `0.54.1` the setup screen therefore reported a successful connection and left you with
an empty library. From `0.54.2` the last setup step asks for your library and tells you when nothing
came back, with a link to the right page.

If you already had a library cached, the app keeps showing it rather than replacing it with nothing,
and says so in the status bar. Your games were never deleted.

### "Steam says this profile's game data is not public", but your profile is public

This is real and it used to be misleading. **Steam genuinely refuses individual games with a privacy
error even on a fully public profile.** Before `0.53.3` the app read that single refusal as a verdict
about your whole account and stopped the entire sync.

Check whether other games synced. If they did, your account is fine and the message is about one
game. From `0.53.3` the app works this out itself: if anything else in the same pass succeeded, the
profile is demonstrably public, so it marks that one game, queues a retry, and carries on.

### A banner says some games could not sync

Expected, and no action is needed. The failed games are retried automatically. "Show me" opens
Settings, where the Steam tab lists them. The banner's claim that your settings are not the cause is
true by construction: a genuine account-wide problem stops the walk entirely and shows a different
message, so reaching the end with some failures proves the rest worked.

A game that fails ten times in a row is skipped by automatic checks and listed under Settings,
Steam, "Games with achievement check problems". Opening or refreshing that game checks it live
again, and a success un-skips it.

### An unlock sits saying "Unlocked, syncing to Steam"

Valve's behaviour, not a fault. The app spots unlocks by watching the Steam client's own files on
your PC, which is why they appear in about a second, but Steam's servers can report an idle game's
achievements later than the client shows them. The app re-checks on an escalating one to ten minute
cadence until Steam agrees, and the note clears itself.

### Unlocks only appear on the check interval, not within a second

The near-instant path needs the **Steam client installed on the same PC**, because it works by
reading Steam's own local files. Without it everything still works through the web API, just less
instantly. The status line tells you which mode you are in: "local + API" or "API polling".

### Setup cannot find your profile

Paste your full `https://steamcommunity.com/profiles/...` URL, or your bare 17 digit SteamID64. Both
of those are resolved locally with no request to Steam at all. A custom URL name has to be looked up,
and that lookup can simply fail to match.

---

## Xbox problems

### Real-time unlocks stopped working and nothing said so

From `0.52.x` the app raises an amber banner when a previously working sign-in has gone: "Real-time
unlocks are not connected, so unlocks arrive via the normal checks." Reconnect in Settings, Xbox.
The banner stays deliberately silent for anyone who never set it up.

Note that unlocks still arrive without it. The real-time connection is an accelerator, never the only
route, and your OpenXBL key remains the library source either way. Someone who only did the Microsoft
sign-in and never added an OpenXBL key has connected nothing at all: the Xbox tab has no data source.

### "Your Xbox sign-in was renewed but could not be saved"

Usually nothing to do. Microsoft replaces the sign-in token each time it is used, and saving the new
one writes a settings file that any other process can briefly hold open, including antivirus and
backup software. The newest token is kept in memory so real-time unlocks keep working, and the save
is retried later and again at shutdown. The banner clears itself once whatever was holding the file
lets go. The one real cost is that a crash or power cut while a save is still pending means
reconnecting.

### The tooltip says "partial connection"

That means working, not broken. There are two layers: an account-wide channel that Microsoft grants
somewhat unpredictably, and a per-title one. "Partial connection" means recent games are covered
instantly. Only "reconnecting" means nothing is being pushed.

### The call balance in the app disagrees with the OpenXBL dashboard

Both are right. The app prints OpenXBL's own remaining-calls header, which resets on the clock hour,
while their dashboard shows a rolling hour. Trust the app's figure as OpenXBL's own number and expect
the dashboard to differ.

The app is documented as pacing itself well inside the free tier, which its own tooltip describes as
150 requests per hour. Browsing the Xbox tab costs nothing, because it paints from your local cache;
the allowance is spent by syncing, polling and manual refreshes. If it does run low, any slow
operation gains a suffix telling you what it is waiting for, and the balance appears in both Settings,
Xbox and Settings, Health.

### An Xbox 360 game is permanently one achievement short

Xbox's own title history sometimes claims more achievements than the game actually has, and the 360
endpoints return nothing that contradicts it. The app corrects this downward when it can prove
completion, which needs a fresh snapshot, so open the game.

### The Xbox mobile app shows up as a game you are playing

Fixed in `0.52.11`, shipped in `0.53.0`. Companion apps are dropped from presence and any junk
session card is cleared at startup. Update if you still see it.

### Binary achievements show a pointless "0 / 100" progress bar

Fixed. Xbox adds its own hidden completion pseudo-requirement to every achievement, and it was being
read as real game progress. Only genuine developer-defined counters count now.

### The first library sync feels slow

Known, measured, and not diagnosed. Three timed launches took around 30 to 35 seconds for the same
998 titles against a logged baseline of 9 to 16 seconds, with no errors, no rate limiting and no
retries in the window. App-side pacing and a cache upgrade were both ruled out. The most likely
remaining explanation is OpenXBL's own latency on that walk, but that is inference by elimination
rather than something measured, and no fix has been attempted.

---

## PlayStation problems

### "PlayStation connection expired, your NPSSO token is no longer valid"

**Wait a few minutes before believing it.** This is the single most useful PlayStation fact here.

Two very different things produce that identical message. Your token may genuinely have aged out. Or
Sony's sign-in endpoint may have refused a token that is perfectly valid, which it does
intermittently. That is not a theory: the same untouched token was refused three times across half
an hour one evening and accepted minutes later, and the same error has appeared in logs interleaved
with successful syncs of a 453 game library on that very token.

Because of this the app does not treat a refusal as a verdict. The banner needs two consecutive
refusals before it appears, the app keeps retrying on a backoff, and any successful call clears the
banner by itself and reports "PlayStation connection restored." Your cached trophies stay browsable
throughout. **If the app clears it without you doing anything, your token was fine.**

Only if it persists should you fetch a fresh token, using the four steps in the shipped readme, and
finish with **Test & Save**.

A related trap: an expired or refused token does **not** light the amber outage dot on the tab
header. It raises the separate amber banner instead, because a refusal proves the service answered.
Do not use the outage dot to decide whether PlayStation is healthy.

### A token you just copied is rejected

Try the button again first, since the endpoint above refuses valid tokens sometimes, and nothing was
saved by the failed attempt. If it keeps failing, the two causes the app cannot detect for you are:

- **The quotes were included.** Copy the value only. Nothing in the app strips quotation marks, and
  there is no length or format validation at all, so a quoted value goes to Sony verbatim and comes
  back refused.
- **It came from a different browser.** The token page reads the session of the browser that is
  signed in, so it has to be the same one.

### PlayStation reads as not connected even though you saved a token

Plain **Save** stores a changed token but deliberately leaves the account inactive until it has been
validated. Select the PlayStation tab in Settings and press **Test & Save**. Note that Test & Save
only tests the tab you currently have selected.

### No "Now playing" for PlayStation, and trophies take up to a minute

Presence is unavailable, which the app names directly: "PlayStation presence is hidden by your
privacy settings or unavailable while appearing offline." Trophies still arrive, just on the ordinary
60 second poll instead of the 15 second lane that follows the game you are actually playing, because
that lane is driven entirely by presence.

Two other things quietly disable that fast lane. It only covers a game whose trophy list is already
cached, so the very first time you play something new you are on the slower poll until one has
completed. And if the app cannot work out which of your games matches the one presence reports, it
stays quiet rather than guessing; selecting the game you are playing in the list resolves that.

### How fast should trophies actually be?

Seconds behind the console pop-up, not instant. A measured probe put Sony's own console-to-network
propagation at roughly three seconds, and the app then polls the active game every fifteen, so a
trophy toast lands somewhere in the region of five to twenty seconds after the console shows it.
There is no push channel on PlayStation at all; this is fast polling. See
[What is not supported](#what-is-not-supported).

---

## The app itself

### "A serious interface error occurred" and the app closes

Something unexpected happened and the app chose to close rather than continue in an unknown state.
Everything is written to a local log first, and nothing is sent anywhere. Say yes to opening the
diagnostics folder if you want to look. After restarting, use Settings, then Create bug report: that
crash is still in the retained events, so it becomes the report's fault code.

### "Cannot open its local data", saying the cache is a newer version

You have opened an older build against data that a newer build already upgraded. Install the newer
build. Nothing was changed or reset, and the message says so.

This is also why **rolling back does not work.** Keeping the old exe is not an escape route. If a new
version misbehaves, report it rather than trying to go backwards.

### An achievement earned while the app was closed did not pop up

Designed behaviour. Nothing runs while the app is closed, so those unlocks are discovered at launch.
Anything fifteen minutes or older when it is found does not interrupt you: it still joins the history
feed, the unread count and the game's badge, and it appears in the "While you were away" digest on
the Stats tab. Something earned seconds before you opened the app does still announce itself.

---

## Questions people ask

### Does it show notifications when it is closed?

No, and it raises no operating system notification at all. There is no Action Center entry, no
notification history outside the app, and no tray icon. Every popup is a small window the app draws
itself, so nothing whatsoever arrives while the app is not running. There is no autostart entry and
no background service either.

### Can I change how long popups stay?

Not the popup. The duration field in Settings controls the **in-app banner** inside the main window.
The popup itself is a fixed seven seconds with no setting, which is easy to miss because both sit
under the same heading.

### Popups appear on the wrong screen

They follow the monitor the **app window** is on, not the one your game is on. There are eight
positions to choose from, and they never take focus from your game.

### Does it work offline?

Yes, for everything you have already synced. Every tab paints from a local database before any
network call, and re-opening a game you have looked at before costs nothing. What offline cannot give
you is a game or achievement never fetched, or an unlock that happened since. Settings, Health never
contacts anything at all.

### Why does this game show no progress bars?

Three different answers depending on the platform. Xbox progress is solid, because it rides real
developer-defined counters. Steam has no progress API at all, so the app reads it off your public
Steam Community page, which means it can simply be unavailable. PlayStation progress is PS5 only.

### What does masking a hidden achievement actually hide?

The name, the description, and the "Find guide" link. That is all. The icon, rarity, Gamerscore,
trophy tier and any progress bar all stay visible. Find guide is hidden on purpose, because it
searches using the real name, which would defeat the point. Search cannot find masked rows either.

### Why did revealing a hidden achievement fail on Steam?

Xbox and PlayStation both hand over the real text up front, so revealing is instant and works
offline. Steam's API omits a hidden achievement's description entirely until you unlock it, so
revealing has to fetch your public Community feed, which needs the same public Game details setting
and can fail. When it does, the row says so and suggests Find guide.

### Only Steam tells me how many games failed to sync. Why?

Because only Steam's numbers are trustworthy enough to print. Xbox and PlayStation say a response was
incomplete without counts. The sync-failure banner is Steam only for now.

### Does the interface scale?

The main window scales from 100% to 175%, and it applies when you save rather than live. Dialogs, the
first-run wizard and the unlock popups stay at 100%.

### Can I do everything with the keyboard?

Mostly, but not entirely. The achievement flags for unobtainable, co-op and glitched are right-click
only, with no keyboard route.

---

## What is not supported

Answers that already exist, so nobody has to ask.

### Auto-update

Researched and planned, not built. Updating is manual every time: close the app,
replace the exe, start it again. Your data lives elsewhere and carries over.

### Real-time PlayStation trophies

Not missing by omission, but impossible for an app like this.
Sony exposes no public event stream, webhook or socket for trophies. Two independent PSN libraries
expose exactly the same pull-only calls this app uses, and neither has any event transport. The
instant pop-up on a PS5 is a console feature. Screen capture, reading the PlayStation app's internals
and process injection were all considered and rejected as brittle and account-risking.

### An in-game overlay

There is none, and there is no mechanism for one, because the app draws only
its own windows and does not inject into anything. An always-on-top panel is a queued idea rather
than a feature.

### RetroAchievements

Not supported and not planned, which is worth stating plainly because it was
judged the easiest platform this app could add: an official, documented, read-only API. It was
researched and shelved. The answer exists; the work is not queued.

### Xbox without OpenXBL

Not possible. Microsoft publishes no API for reading your own achievements,
so there is no alternative route and no "sign in with Microsoft" that replaces the key.

### Pull requests

Not accepted, stated in advance rather than after you have spent time on it. This
is a personal project with one intended author. It is GPL-3.0, so forking is a real offer instead.
Bug reports are very welcome.

---

## Reporting a bug

Settings, then Create bug report. It writes a text file locally and makes **no network request of any
kind**.

**Search the issues for your fault code first.** That is the six-character code in the file name, and
it is a hash of the error and where it happened, with line numbers and file paths deliberately
stripped out so the same problem produces the same code on everyone's machine and across versions.
If someone has already reported it, adding what you know to that issue is more useful than opening a
second one. If nothing actually threw an error, there is no code, and the file says so rather than
inventing one.

Then open an issue at
[the issue tracker](https://github.com/TheFeeN/AchievementTracker/issues) and attach the file. Attach
**only** the `bug-report-*.txt`. It already contains the recent diagnostic events, and unlike the raw
log files beside it, it has had paths, your Windows username and your machine name stripped out.

**What is in it:** the app and Windows versions, your locale and time offset, which connections are
configured (not their values), your poll intervals and similar settings, file sizes and timestamps for
your data files, and recent errors with the code paths they came from. Also a random per-install code
which lets several reports be recognised as coming from the same person without identifying who.

**What is not in it:** your API keys, tokens, account names or IDs, game names, your Windows username
or machine name, and any file paths from your PC. It is plain text, so you can read it before sending.

Two warnings. **Only the newest five reports are kept**, so never leave one there you care about.
And a **backup zip is not a bug report**: those contain your full library and play history, so treat
them as personal and do not post them publicly.

Anything involving credentials, or data leaving your machine when it should not, should go through
Security, then Report a vulnerability, rather than a public issue.
