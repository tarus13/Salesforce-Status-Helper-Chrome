# Changelog
 
## [5.7.0]
### New Features & Improvements
- **Status on the toolbar icon** 
The dot on the toolbar icon now shows your Omni-Channel status: green Available, orange Backlog, grey Offline, red for any other status. With Run schedule off it is an empty ring. A red dot with a white ! means Omni-Channel lost its connection.
- **Notice when a case won't open** 
If a case you click can't be opened, a desktop notification says so and suggests refreshing the tab.
- **Genesys by case priority** 
On a web case, P1 and P2 take you Off Queue; P3 and P4 put you back On Queue after 5 minutes, time to read the case.
- **Phone button** 
The phone in the footer shows the Genesys queue. Click it to flip the queue for the case in hand. During the 5 minutes, a countdown slides out of it; a click holds you Off until the case's tab is closed. It goes back to automatic when your Omni status changes.
 
### Bug Fixes
- **Pulls no longer pull you off your case.** After a pull returned you to your case, a leftover step switched you to My Cases.
 
### Changes
- **Pulls stand aside when you come back.** An automatic pull stops at the next case once you return to the tab or click, type or scroll in it.
- **Idle means 5 minutes, not 1.** Reading a case counts as working, and so does a cursor left in an editor.
- **SLA warnings keep a record.** The last 20 note whether the chime played and the notification appeared, so a missed one can be traced.
 
## [5.6.1]
### New Features & Improvements
- **Hours that vary by day** 
Click Work different hours on different days? under Schedule to give each day its own shift and queues. Only the set of hours whose Run schedule you switch on runs your schedule.
- **Split queues** 
Click the word Queue to add or remove a 2nd Queue.
- **Smarter timer pulls** 
One full pull per shift. In between, My Cases is checked every 15 minutes (or whenever you open the popup) and only new cases and cases whose status changed are opened. New cases are read from the tab Omni opens; one assigned by hand, with no tab, is opened once and left open.
- **Days since last update** 
Each case in My Cases shows how many of your working days have passed since it was last updated, highlighted at 3 and red from 4.
- **Paged tracked list** 
Milestones tracked shows 5 cases a page, with first, previous, next and last.
- **Customer note bell** 
A soft singing-bowl tone and a notification naming the case when a customer updates it. Alert sound off silences the tone.
- **Hover descriptions** 
Rest the mouse on anything for a short description. The ⓘ beside the version is the reminder.
- **Animation** 
Subtle motion for the countdown, status, counts and pulls, plus a touch per theme. Off when Windows is set to reduce motion.
- **Theme refresh** 
Dark is brushed metal, Rainbow flows, Tie-Dye holds a lava lamp, Sonic Blue takes Green Hill's colors and rings, Princess Pink is easier to read, and Legacy matches the original extension's colors and font.
 
### Changes
- **Alert sound off no longer hides SLA notifications.** Only the chime is silenced; New cases still chime.
- **"Pulling" no longer gets stuck** after a tab reload or extension update mid-pull.
- **The schedule acts on time.** Shift and queue changes happen at the minute set, not up to 15 seconds later.
- **Met deadlines stay met.** A case whose milestones are all met is no longer reopened while it keeps the same status.
- **No pull as you start working.** Returning to Salesforce could start a pull a split second after you clicked.
- **A colleague's case is no longer tracked** after you close it.
- **No error on the extensions page** when a tab closes as you switch to it.
- **Easier to read countdown red color** in Legacy, Rainbow, Tie-Dye and Princess Pink.
- **Auto timers has been renamed to Auto pull.**
 
## [5.6.0]
### New Features & Improvements
- **White theme, now the default** 
A clean light palette, and the first thing a new engineer sees. Anyone who already chose a theme keeps it; White only applies where nothing has been chosen.
- **Redesigned popup** 
The front now shows only what you check during the day: your live status, your most urgent SLA deadline as a countdown clock, and your cases, which open directly beneath their row. Everything else is behind the settings button, which a one-time note points out.
- **Settings save as you make them** 
Every change, including shift and queue times, is saved the moment you make it. The Apply Settings button is gone.
- **Shift days** 
Select the days you work under the shift times. On an unselected day, the schedule keeps you Offline until your next working day. All seven days start selected, and weekends are selectable.
- **Overnight shifts** 
A shift can now run past midnight into the next morning, and it belongs to the day it starts. Settings flags any shift or queue longer than 12 hours, which is almost always an AM/PM slip.
- **Manual status on the front** 
Turn off Run schedule and an Omni-Channel Status card appears on the front with Available, Backlog and Off. Off stops the extension holding a status; it does not set you Offline.
- **Genesys tab notice on the front** 
During your shift, an orange notice under the top line tells you when no Genesys tab is open. Click it to open one. The Manual Queue switch now only appears when Manual is chosen.
 
### Changes
- **The chime no longer needs a click.** The extension now plays SLA warnings itself, so they sound even if nobody has touched the Salesforce tab, such as during a break or after the page reloads. This adds the "offscreen" permission, which shows no install warning.
- **Customer Close Request SLAs are now tracked.** Its timer is pulled, shown and chimed like every other SLA status. Before, it was missed entirely.
- **Pull timers now is always available.** It no longer hides while automatic pulls are on.
- **Retired the hidden-pull diagnostic.** Field testing settled the question it was asking: a pull that runs while the Salesforce tab is hidden does read timers. The "HIDDEN-RUN EVIDENCE" console message has been removed. Each pull still reports how long it took, whether the tab stayed hidden, and how many timers it read.
- **Expected behavior no longer appears as an error.** The extensions page lists console warnings as errors, so two routine messages were showing up there: a case that could not be drawn while the tab was hidden, and a pull that read nothing and will retry. Both are normal and recover on their own, and now log quietly. Genuine problems, such as a chime that failed to sound or a pull that has stalled, still appear on that page.
 
## [5.5.1]
### New Features & Improvements
- **Automatic Case Timers** — Your case timers are now pulled for you, so the board is populated before you go looking for it.
  - Runs every two hours for as long as a Salesforce tab is open — before, during and after your shift, overnight included. The longest SLA is two hours, so a case assigned after one pass no longer waits until you happen to open it.
  - It runs on the clock, not on your status — Available, Backlog or Offline all qualify — and it doesn't matter which view or browser tab you have in front.
  - It refreshes your case list itself first, so a case assigned overnight is included.
  - It will not run while a case is assigned to you, or while a dialog is open. Those two are safety, not preference: closing an assigned case's tab could end the work item and put you back in the queue for a second case.
  - It also waits while you're actually working in the Salesforce tab — typing, clicking or scrolling — and tries again once you pause.
  - The two-hour clock starts when a pull finishes, and a pull that reads nothing doesn't count, so a failed attempt never costs you the window.
  - Only one pull runs at a time, even with several Salesforce tabs open.
- **Pulls can happen while you're away** — Switch to Zoom, Outlook or another tab and a due pull runs there and then, out of sight, restoring your view before you come back.
- **Auto / manual switch** — A toggle beside My Cases controls it, on by default. Turn it off and the manual "Pull Case Timers" button appears in its place, so there's only ever one control rather than two.
- **Pulls end where you started** — Whether you launched it or it ran on its own, you're returned to the case you were reading, or to My Cases if that's where you began.
- **Faster pulls** — Roughly ten seconds less per case. The extension no longer tries to click a case link it already knows is unreachable from the current view.
- **Pull history** — Every completed pull is recorded (when it ran, whether the tab was hidden, how long it took, how many timers it read), keeping the most recent fifty. It is kept in extension storage rather than in the console, so results survive with Developer Tools closed and can be reviewed afterwards.
- **Fixed: a freshly pulled timer could be erased minutes later.** A pull leaves a case's tab open while the console returns to My Cases; the active tab was still *named* after that case, so empty readings were filed against a case that was never on screen and a timer the pull had just fetched was wiped. It came back only if the case was opened by hand.
- **Fixed: a pull that started hidden and finished visible was recorded as a hidden run.** Returning to the tab mid-pull means Chrome resumed drawing part-way through, so the run says nothing about whether hidden pulls can read timers. Those runs are now marked as mixed and excluded from the evidence, and the console says so rather than claiming hidden-run evidence.
- **The chime now says what actually happened.** It reported success whether or not a sound was produced. It now confirms the audio actually started, falls back to a fresh audio channel if the first will not run, and claims permission to play on your first click in the tab so a warning is never the first thing to discover audio is blocked.
- **Chimes that decline now explain themselves.** Six conditions used to decline in complete silence — wrong status, muted, already overdue, that tier already sounded, inside the shared cooldown, and another Salesforce tab winning the alert. A red countdown with an empty console could not be told apart from a broken speaker. Each now names itself.
- **The countdown the chime is working from is now visible.** Once a case is inside twenty minutes the console reports the time the alert logic sees, so it can be compared against the board.
- **The "milestone harvested" line now says when a deadline MOVED.** It only ever printed on a change, never as a running countdown, which made it easy to misread as one.
- **Stop tracking a case** — The × beside a tracked case now keeps it cleared, even while you're sitting on that case. It returns only if the case gets a genuinely new milestone, or after twelve hours.
 
### Fixes
- **Fixed: milestones measured in days were badly misread.** A case showing "7 days, 1 hr, 41 min remaining" was recorded as 1 hr 41 min — so a case with a week of runway could appear urgent and set off an alert. Days are now counted.
- **Fixed: turning off "Use Automated Queue" left no way to turn it back on.** The switch was inside the section it hides, so unchecking it stranded you in manual mode. It now sits above both sections and is always visible.
- **Fixed: a case you were looking at could go stale.** The extension identified the open case from a tab label that is sometimes still loading, and discarded the reading when it couldn't. It now reads the case from the browser title, which is reliable.
- **Fixed: pulls could skip a case with a live timer.** Between cases the extension has to bring your case list back into view, and it wasn't waiting long enough on a busy console.
- **Fixed: the extension could mistake a case's own sub-tabs for the case list.** Tabs such as "Case Status Update" and "Case History" were close enough in name to be confused with the list itself. Only "Cases" and "My Cases" are accepted now.
- **Fixed: one case without a milestone made every case look like it had none.** A "no milestones" notice left behind by a previous case was being read as though it belonged to the case being checked, so the rest of the pull found nothing.
- **Fixed: a pull could read a timer and then throw it away.** During a pull the extension identified each case from its tab label rather than from the case it had deliberately opened, and a label still reading "Loading..." meant the reading was discarded. This is why a case could sit untracked all morning and then appear the moment you opened it by hand.
- **Fixed: a case could be opened successfully and still be reported as failed.** A newly opened tab is briefly labelled "Loading...", and the extension gave up before it was named — then navigated away from the case it had just opened.
- **Fixed: a slow-loading case could have its timer erased.** A stored countdown is now only cleared when Salesforce actually reports that the case has no milestone.
- **Fixed: a timer could be erased moments after it was collected.** Readings taken in the last five minutes are now protected, and a countdown is only cleared when the case's own record page is on screen — the case list cannot testify that a case has no milestone.
 
### Notes
- Pulls that run while the Salesforce tab is hidden may come back empty: Chrome does not draw a hidden tab, so a case can open without ever showing its Milestones panel. The extension notices, refuses to count the attempt, and tries again shortly.
- Every pull explains itself in the console — what it read, what it couldn't, and why it is waiting — so a delayed or skipped pull can be traced.
 
### Changes
- The README included with the extension was replaced. It described an older version and linked to the wrong Chrome Web Store page.
 
## [5.5.0]
### New Features & Improvements
 
- **My Cases Status Counts** — The popup now shows a live tally of your open cases by status, read from the My Cases list view.
  - Compact two-per-line grid with short labels (Pending Cx, Pending Fix, Esc to Engineering, Cx Note Added, Cx Close Request, Cx Callback); buckets adapt automatically to whatever statuses exist.
  - Statuses needing action (New, Re-open, Customer Note Added, Researching) appear first, highlighted in the theme's warning color.
  - Click a bucket to expand its cases (case number + subject); click a case to open it.
  - Counts refresh when the popup opens, or click the "My Cases" title to refresh again.
  - Honest totals: if the list is only partially loaded, the panel says "Showing X of Y — scroll My Cases to load all" instead of silently undercounting. With no Salesforce tab or no list open, it shows guidance rather than an error.
 
- **Case Milestone Timers (SLA countdowns)** — The popup now tracks how long you have before a case breaches its milestone.
  - Whenever a case is on screen, its Milestones countdown is read and stored as a fixed deadline, so the popup can count down continuously without re-opening the case.
  - Two levels of warning above the case counts:
    - 30 minutes or less — amber heads-up row, no sound.
    - 10 minutes or less (or already overdue) — red alert row.
  - Cases in New are tagged "1st resp" and sort first, since New carries the first-response SLA.
  - Click "Milestones tracked: N" to expand every tracked case with its countdown, soonest first; click any row to open that case.
  - Each countdown's tooltip shows when it was last read from the case, so you always know how fresh it is.
  - Timers clear themselves automatically when a milestone is satisfied, when a case moves to a status with no SLA, or when the case is re-read.
 
- **Audible SLA Alert** — At the 10-minute mark, a chime plays through the Salesforce tab and a desktop notification is raised, so a breach can't creep up on you while you're working in another tab. Each deadline alerts once.
 
- **Pull Case Timers** — A button under My Cases that reads the milestone countdowns for all timer-bearing cases in one pass (New, Re-open, Customer Note Added, Escalated to Engineering, Researching, Customer Callback Scheduled), New first. It opens each case briefly, reads its timer, and closes it again. It never closes a tab you already had open, stops immediately if a dialog appears (so unsaved work is never disturbed), returns you to where you started, and skips cases already read in the last five minutes.
 
- **Opening Cases from the Popup** — Cases open as console workspace tabs without reloading the page, so Omni-Channel stays connected and your status is never reset. This now works even while you are viewing another case.
 
### Changes
 
- **"Use Automated Queue"** moved up into the scheduling section, where it belongs — it governs the shift schedule above it.
- **"Apply Settings"** moved to the bottom of the popup, above the Palette bar, since it saves everything above it.
- **"Enable"** renamed to **"Enable Schedule"** — it starts and stops the shift schedule, which the old label didn't say.
- **Tighter layout** — smaller time fields, right-sized Apply button, and trimmed spacing throughout, so more of the tool fits on screen at once.
 
### Removed
 
- **Site Options** — Commercial (zscaler) case management moved to Genesys Cloud, so the Salesforce site selector is obsolete. The extension now targets zscalergov exclusively; the previously saved site setting is ignored.
 
## [5.4.1]
### New Features & Improvements
- **Genesys Queue Sync** — Drives the Genesys Cloud "On Queue" toggle from the agent's Omni-Channel status, across tabs and independent of which tab is focused.
  - Omni "Available" → On Queue. Anything else (On a Web Case, Backlog, Offline, Break…) → Off Queue.
  - One-way by design: Genesys calls never affect Omni-Channel; web cases take priority.
  - Only the queue toggle is touched — never Genesys presence.
- **Manual Queue Override** — Popup section with a sync master switch, an Auto/Manual selector, and an On Queue ⇄ Off Queue switch mirroring the native Genesys control. Flipping the switch enters Manual mode and pins the state until returned to Auto. Master switch off = Genesys untouched.
- **Genesys Tab Notice** — When sync is enabled but no Genesys tab is open, a discreet, clickable notice appears under the section title.
- **Clickable Section Titles** — "Genesys Queue Sync:" opens the Genesys dashboard; "Start / End Shift:" opens Salesforce (respecting Site Options). Focuses an existing tab instead of duplicating it.
- **End-of-Window Status Preset** — When a queue/shift window ends mid-case, the next poll sets Backlog (or Offline past shift) immediately; Salesforce honors it at case close, so agents are never snapped back to Available past their window. Clock-driven, poll-only.
- **Two New Themes** — Sonic Blue (hero-blue, gold ring accent) and Princess Pink (bubblegum, blush glows). The queue switch takes each theme's accent.
 
### Internal / Maintenance
- **Omni-Channel handling** — Unchanged from the last public release; proven poll-based logic, byte for byte.
- **Passive Status Observer** — Read-only reporter of Omni status to the background; never initiates Omni changes; self-heals on widget re-render.
- **Cross-tab reliability stack** — A keep-alive port holds the MV3 service worker awake while any tab is open; a 30s alarm heartbeat pulls live Omni status as a backstop; and a MAIN-world requestAnimationFrame shim gives rAF a setTimeout fallback so the Genesys Stencil toggle actuates even while its tab is backgrounded (Chrome pauses rAF in hidden tabs).
- **Genesys Content Script** — Shadow-DOM traversal of the gux toggle; aria-checked state read; idempotent, serialized clicks; scoped to apps.usw2.pure.cloud.
 
## [5.4.0]
### New Features & Improvements
- **Genesys Queue Sync** — The extension now drives the Genesys Cloud "On Queue" toggle from the agent's Omni-Channel status, across tabs.
  - Omni "Available" → Genesys On Queue. Anything else (On a Web Case, Backlog, Offline, Break…) → Off Queue.
  - Reacts within ~1 second of any Omni status change.
  - One-way by design: Genesys calls never affect Omni-Channel (web cases always take priority).
  - Only the queue toggle is touched — never Genesys presence. Off queue = Genesys's natural "Available" state.
  - Works on tabs already open at install time and re-syncs on browser startup.
- **Manual Queue Override** — New popup section with a sync master switch, an Auto/Manual selector, and an On Queue ⇄ Off Queue switch mirroring the native Genesys toggle. Flipping the switch automatically enters Manual mode and pins the queue state until returned to Auto; sync off means Genesys is never touched.
- **Clickable Section Titles** — "Genesys Queue Sync:" jumps to the Genesys dashboard; "Start / End Shift:" jumps to Salesforce (respecting the Site Options selection). If a matching tab is already open, it is focused instead of opening a duplicate.
- **Two New Themes** — Sonic Blue (vivid hero-blue with gold ring accent) and Princess Pink (bright bubblegum with blush glows) join the Palette menu. The Genesys queue switch takes each theme's accent color.
 
### Internal / Maintenance
- **Omni-Channel handling unchanged** — Status enforcement uses the exact proven v5.2.1 poll-based logic, byte for byte. No behavioral changes to web case handling, shift windows, or manual modes.
- **Passive Status Observer** — A strictly read-only observer reports Omni status changes to the background for Genesys Sync. It never initiates Omni-Channel changes, and self-heals if Salesforce re-renders the widget.
- **New Genesys Content Script** — Shadow-DOM traversal of the gux toggle (aria-checked state read, idempotent serialized clicks, verify-and-retry via the "More"-menu fallback), scoped to apps.usw2.pure.cloud.
- **Background Sync Engine** — Omni status cached in storage.local (survives service-worker sleep); re-syncs on status change, settings change, Genesys tab load, and browser startup. Auto-start is delivered directly to the reporting Salesforce tab.
 
## [5.2.1]
### Bug Fixes
- **Fixed: Extension triggered dashboard list view menus** — `document.querySelector('lightning-button-menu button')` matched the first such element on the entire page, which on dashboard pages was the gear/settings icon for list views — not the Omni-Channel status dropdown. This caused "New/Clone/Rename/Select Fields to Display/Delete/Reset Column Sorting/Reset Column Widths" to pop up without user interaction every 15 seconds. All status-related selectors are now scoped to `omni-widget2-header.runtime_service_omnichannelStatus`.
- **Fixed: Initialization required manually opening the Omni-Channel dropdown** — `getInitialVariables()` required `lightning-menu-item` elements to exist before allowing startup, but Enhanced Omni-Channel only renders these elements while the dropdown is physically open. Initialization looped indefinitely until the user manually clicked the widget. The check was removed; menu items are now resolved dynamically at click time by `clickStatusMenuItem()`.
- **Fixed: Auto Queue did not activate without clicking the extension icon** — Consequence of the above two failures. `getInitialVariables()` never completed, so `allVariablesLoaded` was never sent to the background service worker and `enableAutoQueue` was never dispatched. The "Enabled with Automated Queue" banner would not appear until the user manually opened the popup.
 
### Internal / Maintenance
- **Two-Tier DOM Scoping** — Introduced `getOmniStatusHeader()` scoped to `omni-widget2-header.runtime_service_omnichannelStatus` for all status operations, and `getOmniWidget()` scoped to `div.runtime_service_omnichannelOmniWidget` for error checks. Status interactions are now fully isolated from the work list panel and any other `lightning-button-menu` elements on the page.
- **Removed Shadow DOM Fallback** — DOM capture confirmed Enhanced Omni-Channel uses light DOM exclusively. The `shadowRoot` probing in `clickStatusMenuItem()` was dead code and has been removed.
 
## [5.2.0]
### New Features & Improvements
- **Enhanced Omni-Channel Compatibility** — Rebuilt DOM interaction layer to support Salesforce Enhanced Omni-Channel. Standard Omni-Channel reaches End of Life in Summer '26; this version targets the `lightning-button-menu` and `lightning-menu-item` component structure used by Enhanced.
- **Title-Based Status Selectors** — Replaced class-based status selectors (`slds-dropdown__item awayStatus/onlineStatus/offlineStatus`) with title-attribute selectors (`lightning-menu-item[title="Available/Backlog/Offline"]`) for reliability across multi-status Enhanced environments where multiple statuses share the same class.
- **Shadow DOM Compatibility** — Added native shadow DOM and light DOM fallback logic for clicking menu items across LWC component boundaries.
- **Status Text Selector Updated** — Replaced hardcoded `span[2]` index for reading current status with stable `p.truncatedText` selector.
- **Maintainer Update** — Homepage URL updated to tarus13's repository.
 
### Bug Fixes
- **Fixed: Blocking alert() on initialization failure** — All `alert()` calls have been removed. Errors now route to the console only, preventing the page thread from locking and the popup from becoming inaccessible when initialization fails.
- **Fixed: ReferenceError cascade on SFSHStatusDiv** — All references to `SFSHStatusDiv` are now null-safe. Previously, if `getInitialVariables()` failed before creating the banner element, any subsequent event handler touching `SFSHStatusDiv` would throw a `ReferenceError` and spam the console.
 
## [5.1.1]
 
### Bug Fixes
 
- **Fixed: Auto Queue required clicking the extension icon to activate**
  A race condition in the popup caused `canEnableAutoQueue()` to run before the DOM was populated with saved values. This caused `savedEnableQueueCheckbox` to be incorrectly written as `false` to storage, so the background service worker would not send the `enableAutoQueue` command on page load. The restore logic was moved into `restore_options()` where the DOM is guaranteed to be fully populated before any validation runs.
 
- **Fixed: Unchecking Enable Auto Queue did not persist without clicking Apply Settings**
  Toggling the Enable Auto Queue checkbox now immediately saves the new state to storage. Previously the state was only saved when the user clicked "Apply Settings," which meant disabling the checkbox had no effect across sessions or page reloads.
 
- **Fixed: Auto Queue did not activate when page was loaded before shift start time**
  When the page was loaded before the configured shift start time (e.g., loading at 8:27 AM for an 8:30 AM shift), `autoQueueCheck()` would find no matching shift window and call `disableAutoQueue()`, permanently clearing the polling interval. The extension would then never detect when the shift start time arrived. The fix removes the automatic `disableAutoQueue()` call from `autoQueueCheck()`. The polling interval now runs continuously until the user explicitly disables it via the popup. Status is set to Offline during off-hours, and automatically transitions to Available or Backlog when the configured shift window begins.
 
## [5.0.0]
 
## Added
 
- **Optional Second Shift** — Second Shift can now be toggled on or off via a checkbox. Previously it was always active.
- **Theme Support** — Added a Palette selector in the footer with four themes: Legacy, Dark, Rainbow, and Tie-Dye.
- **Improved Site Selection UI** — Site Options now uses a custom button/dropdown instead of a plain `<select>` element, with active state highlighting.
- **Auto Queue Validation** — The Enable Auto Queue checkbox now requires Start/End Shift and First Shift times to be filled before it can be activated. A validation message is shown if fields are missing.
- **Auto Queue Field Monitoring** — If a required shift time field is cleared while Auto Queue is enabled, Auto Queue automatically disables and notifies the user.
- **Improved Injection Strategy** — Content script is now injected on browser startup, extension install/update, tab activation, and tab load completion. Previously only injected on active tab update.
- **Multi-Tab Support** — Extension now targets all matching Salesforce tabs, not just the currently active one.
