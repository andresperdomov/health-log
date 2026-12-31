# Version notes

## v8 (done)

- [x] Food & drink, Supplements and Medicine hold several items per entry (+ Add another…, ✕ to remove). Stored as `items: [...]`; older one-item entries and favorites still read correctly and convert when edited. Tags are per meal; "Did it help?" covers all medicines in the entry. Saved buttons fill the row being typed in, or a new row.

## v7 (done)

- [x] Faster with big logs: day grouping, daily totals, search text and Insights are cached until data changes; pattern search uses a binary search. A year of ~6,500 entries: Insights 610 ms → 141 ms.
- [x] Doctor report "At a glance" charts: pain by day, sleep each night with average line, medicines on schedule, most frequent symptoms. Colors print.
- [x] Backup prompt on the To-do card after big changes (medicine schedule, restore, import, safety copy, new favorite) or 25+ new entries, besides the weekly reminder.

## v6 (done)

- [x] Save foods, supplements and medicines for next time; they show as one-tap buttons, filtered as you type. Managed in My data › My saved lists.
- [x] Fixes: copied entries no longer count as a scheduled dose; naps always count for their own day; "Night of" follows the entry date until set by hand; blood pressure with one number now shows; changing a medicine's times keeps past history; Today shows last night's sleep.

## v5 (done)

- [x] Sleep reworked: night vs nap, steps in order (lights out, music, fell asleep, wake-ups, up), a bar of the night, problems listed in red, overlapping time counted once across all entries.
- [x] Medicine schedule with Taken / Skip on Today; on-schedule table in Insights and the doctor report.
- [x] Undo after deleting an entry, marking a dose, skipping, or stopping a medicine.
- [x] Vitals category (blood pressure, heart rate, oxygen, temperature, breathing rate, weight, blood sugar) with Paste from Apple Health via a Shortcut.

## v4 (done): look and layout

- [x] Icons and one color per category everywhere.
- [x] One "To do" card for "Did it help?" and the backup reminder.
- [x] "Worst today" instead of "Avg pain"; week strip dots colored by pain.
- [x] Timeline grouped into Night, Morning, Afternoon, Evening.
- [x] Favorites first above + Add entry, with an always-visible More… button.
- [x] "Saved" messages at the top.
- [x] Add entry: time on one line (Change opens the wheel), category tiles, only chosen categories shown.
- [x] First-launch welcome (Home Screen, categories, reminders).
- [x] Swipe an entry left to repeat or delete; swipe the page to change days.
- [x] Tap a pattern in Insights to see the entries behind it, and add it to doctor questions.
- [x] Look & feel: text size, bolder text, categories to show, show welcome again.

## v3 (done)

- [x] Removed the **Cycle** button. Cycle entries saved earlier still open, export and print.
- [x] "Did it help?" follow-up on Today, 30 minutes to 24 hours after a medicine. Results show in Insights and the doctor report.
- [x] Favorites (★ Save as a favorite) shown as one-tap buttons on Today, and "Log this again now" when editing an entry.
- [x] Symptom end time, with average length in Insights and the doctor report.
- [x] Optional weather and air pressure on new entries (Open-Meteo, no account). Off until turned on in My data.
- [x] Search all entries (Calendar tab).
- [x] Questions for my doctor (My data), printed in the doctor report.
- [x] Optional PIN lock (My data). It is a privacy screen, not encryption.
- [x] Reminders guide (My data) and "Last entry ... ago" on Today.

## Ideas for later

- Add new ideas here.

## Keep in mind

- Never change how existing entries are stored without converting them, so updates do not erase the log.
- Ask the user to back up before a big update.

## v9 — where it happens
- "The setting" on symptom and pain entries: Where, Position, Doing, Surroundings. Pre-filled from My places & routine, or by matching saved places when location matching is on. "Same as last time" copies the last one. Saved in `entry.ctx` with `src` (you, routine, place, last, check).
- Visual migraine details inside a symptom (`aura`: looks, side, len, head, after) for names with aura/visual/vision. "What helped" (`helped`) on every symptom. "When did it ease" reuses `end`.
- To-do asks "Did the … ease?" 2–24 h after an aura symptom or one rated 6+.
- My places & routine: places (Home/Work, optional saved location), usual week blocks, "rest of the time", quick check-ins on Today (store.checks).
- Insights "Where it happens" compares against check-ins (15+) or the routine's waking hours; report section and CSV rows. Search filters by setting.
- Backup version 5 adds places, routine, routineRest, checks, ctxOpts.
- Fixes: restoring an older safety copy or erasing after a forgotten PIN could leave lists missing and break the editor; "Categories to show" said 12 instead of 13; removed dead code.

## v10
- My data now has two separate rows: "My usual week" (week chart, regular times, the rest of the time, check-ins) and "My places".
- Fixes: changing an entry's time now re-checks the routine even when nothing matched at first; closing the week or places screen from inside an entry refreshes its setting; "expected" is hidden when the routine covers too little time; Escape closes sheets the same way as Done.

## v11
- An item in My usual week can have several times a day (`routine[].ranges`, replacing `start`/`end`; older data is converted on load, restore and import). The Commute starter now has 4 times (to work, to and from lunch, home), and there is a Lunch starter.

## v12 — bug pass
- "+ Other" under Where now creates a place (so it appears in My places); custom Doing, Surroundings, What helped and What you saw buttons can be removed in My saved lists (`store.ctxOpts`).
- The check-in card refreshes its guess if it has been sitting untouched for 15+ minutes.
- Entry times are now exact on daylight-saving days (tsOf builds the local time instead of adding minutes to midnight).
- Saving a symptom drops empty migraine fields, and "Nothing helped" reads as "nothing helped".

## v13 — usual week made clearer
- My usual week opens with "How this works" and a "What the app will fill in" day view (pick Mon–Sun) built by dayPlan(): each part of the day, which item covers it, and "Now".
- Wording is "usual week" everywhere (no "routine"); the entry says e.g. "Filled in from your usual week: Lunch 12–1 PM".
- Overlaps read "Wins over Work during these times"; the week chart moved into "See the whole week".
- "Car" reads "In the car"; repeated words (Driving · Driving) are shown once.

## v14 — wheels and zoom
- No double-tap zoom (touch-action: manipulation); every input/select is at least 16px so iPhone doesn't zoom on focus. Pinch zoom still works.
- Looping wheels (wcol): hour and minute wheels repeat and recentre, so they never hit an end. Used in the entry editor and in a new picker sheet (#wp) that opens for every time and date field in the app (native pickers are set readonly). Date picker: month/day loop, year 1990–2110.
- Empty time fields start near the person's usual time: sleep uses the median of the last 21 nights (fallback 9 PM lights out, 9:30 asleep, 5 AM up); wake-ups start mid-night; back to sleep 20 min after; symptom end 1 hour after it started.

## v15 — symptoms that last hours or days, clearer food list
- Every new symptom has a "How long?" choice: Still going (default), Ended (day + time, so it can end days later), or Came and went.
- Today shows a "Still going" section: live "going for" time, severity line, Ended (with Undo), Still here · update (severity + what's helping), and "Ended earlier?" to set the exact day and time. After a day with no update it asks once a day if it's still going. Nothing closes on its own.
- Tap a symptom for its details: severity over time, sleep shaded, medicine marked, every update.
- New Symptom timeline (Today › Timeline, or Insights): Week / Month / 3 months, sleep and medicine overlays, tap a bar for details, plus "How long they last" (typical and longest).
- Insights and the doctor report show "Usually lasts". The report adds a Symptom episodes chart and table.
- Old entries keep working: same-day end times are converted automatically.
- Food, supplements and medicines: one box to type in plus an Add button (or return). Added items show in a green "Added" list with ✕ to remove and ☆ to save. Saved buttons show ✓ when already added; tap again to remove. Duplicates are caught. Text left in the box is still saved with the entry.
- Fixes found while testing: updates logged after a symptom's end are dropped; editing from the Still going section keeps you on Today; clearing an end time goes back to Still going.

## v16 — activities vs symptoms
- Today: "Start an activity" (▶) with a tile picker and effort. Running activities show under "Doing now" with a live timer, Stop (with Undo) and "Stopped earlier…". Warns after 8 hours. "Already done…" opens the editor with a start time and length. Hidden if Activity is turned off.
- Activity editor: Still doing it / Finished, length in ±5 and ±30 minute steps, shows start → end. More activity choices (computer work, phone/screen, driving, standing work, lifting…), most-used first.
- Symptoms: "What made it worse?" buttons in the editor and in "Still here · update". If severity jumps by 2+, a red prompt asks what you were doing and pre-selects whatever is running. Symptom cards and details say "started during …".
- Timeline: an Activities section under the symptoms (toggle), red shading where a symptom began during or within 6 h of an activity, tap an activity for what followed it.
- Insights › Activities and symptoms: per symptom, a grid of activity × timing (during, 0–6 h, next day) with how many times more likely vs other logged times; Strong lead / Worth watching cards with counts, a "by how long it lasted" chart and "made it worse" counts; most-often "made it worse" list. The older pattern list now uses activity names instead of effort.
- Test a suspect: 3 weeks of usual and break days in random order (no 3 in a row), Today banner says which day it is, "couldn't follow today" skips a day, result uses an exact test and plain words. Stop any time; finished tests stay in the report.
- Doctor report: Activities and symptoms (leads with counts, made-it-worse list, test results), labeled as associations; the timeline strip shows activities.
- Backups include tests. CSV has a "Made it worse" row.

## v17
- Fix: the "Other" pop-up (and Undo messages) opened behind the Start an activity and Still here · update sheets. Pop-ups and messages now sit on top.

## v18
- iPhone: while the keyboard is open, full-screen panels fit the space above it, so the top bar with Save stays visible; the bottom Save bar hides while typing (the keyboard toolbar covered it) and returns when the keyboard closes.

## v19 — favorites, hide, rearrange
- "✎ Favorites & hide" on Activity buttons, the Symptoms picker and saved Food, Supplement and Medicine buttons: ★ pins to the top (↑ to reorder favorites), Hide removes the button (Undo; shows again from the Hidden list). Hidden symptoms and saved items still show when you search or type. The Start an activity sheet and "made it worse" follow the same favorites/hidden.
- Long-press a category tile (New entry or + Add entry) to rearrange: tiles wiggle, drag to move, Done to finish. The order is used everywhere categories are listed.
- Long activity names are shortened on buttons.
- Backups include favorites and hidden lists.

## v20
- My data › Buttons: order, favorites & hide. Arrange category tiles (press and hold, then drag; Reset order), and star or hide Activities, Symptoms, Food & drink, Supplements and Medicines without opening an entry. One section open at a time.

## v21 — planned activities, in-app reminders
- Activities can be Planned (status Planned, or Start an activity › Plan it for later…). They show under Coming up on Today and move to Doing now when the time comes, with Stop, Stopped earlier… and "didn’t do it? Remove it". Planned ones are left out of patterns until they start.
- Reminders (My data › Reminders, or Today › Reminders): once, every day or some days, at a time. They show at the top of Today; ✓ Done can log supplements, medicine, food, start an activity, or add a note automatically (with Undo). Later snoozes an hour. One-time reminders missed on their day stay until done. Can be turned off or deleted.
- Today refreshes every minute while open, so these appear on time.
- Fixes: stays on Today after planning for another day; "tomorrow" shown instead of the date.

## v22
- Every reminder marked Done now shows in that day’s list. "Just mark it done" adds a line like “✓ Stretch” (Undo removes it).

## v23
- Reminders list: a 🗑 Delete button on each reminder (asks first, Undo after), plus "Edit ›" so editing is easier to find.

## v24 — supplement and medicine details
- Each supplement/medicine in an entry: tap it for Form (tablet, capsule, softgel, gummy, liquid, powder, drops, spray, patch, cream, inhaler, injection), How many (½ steps), Strength + unit, When (with food, empty stomach, before bed), As needed, and How it’s taken. Shows like "2 capsules × 200 mg (= 400 mg)". New items open their details; saved ones fill in automatically; "Update the saved one" keeps changes.
- Older doses like "200 mg" or "2000 IU" are read into strength and unit.
- Saved item details (My saved lists › Edit, or More details): what it’s for, brand, prescribed by, started/stopped, side effects, and Running out: count what’s in the bottle; each logged dose is taken off and a Refill reminder appears at the top of Today about 7 days before (adjustable). Refilled asks for the new count.
- Reminders and the medicine schedule copy these details when they log.
- Doctor report: Current medicines and supplements (form, strength, how, when or as needed, what for, since, side effects) and As-needed use per week.
- Fixed while testing: refill count could subtract a dose logged in the same minute it was counted; "1 tablets" plural.

## v25
- Strength box in medicine/supplement details is now full width with a bigger unit picker.
- Suggestions while typing a medicine, supplement or food: anything logged before, plus a built-in list of common medicines and supplements (generic and brand names, e.g. "adv" finds Ibuprofen). Shown above the box so the keyboard doesn’t cover them. Saved ones keep showing as buttons.
- New category: Weight & BMI. Weight in lb or kg, height asked once (ft/in or cm), BMI and its category shown as you type, optional body fat and waist, "Last time" with the change. Weight from Vitals counts too. Insights and the doctor report show the latest, change, range and a trend line. CSV includes it.
- Fixed while testing: re-drawing the form while moving between height boxes could close the keyboard and threw an error; BMI didn’t refresh while typing in kg.

## v26 — reminders open a real entry
- ✓ Done on a reminder now opens the same entry screen as + Add entry, filled in from the reminder (supplements/medicines with their saved form and dose, food, a finished activity starting 30 min ago, or a note). A banner offers "Use reminder time" or "Now"; the normal time buttons and wheel work too. Saving marks the reminder done; Cancel leaves it due.
- The ✓ on the reminder shows the time you did it (the entry’s time); tap it to edit. Deleting that entry puts the reminder back to not done.
- Fixed: editing an entry dropped its link to the reminder; saving a reminder entry on another day no longer leaves Today.

## v27
- Time and date boxes fit their space and line up left (iPhone was making them wider than the card).
- After picking a time or date on the wheel, the box is no longer re-focused on touch screens, which made the iPhone open its own picker card as well. Keyboard users still get focus back.

## v28 — symptom changes over time, waking up with symptoms
- Timeline: long names show on at most 2 lines with "…" (full name on long press), so rows never overlap. "How long they last" puts the numbers under the name and shows how many times.
- Day list: symptoms that changed show the path, e.g. "Headache 5→7→3", plus a small graph with peak and where it ended. The badge and "Worst today" use the peak. Updates logged after a symptom ended are ignored.
- Editing a symptom: "How bad over time" lists the start and each change; remove one with ✕ or "+ Add a change" with its day, time and 0–10 (checked to be between start and end).
- Waking up with a symptom: "How it started" = Came on / Woke up with it / It woke me up. "Woke up with it" uses your wake-up time (from last night’s sleep or a Waking up entry), stays Still going until you end it, shows "since you woke", lengths show as "at least", and its start fades in on the timeline. These are left out of "what comes before" patterns because the real start is unknown.
- Mornings (4 AM–noon): a "Good morning. Did you wake up with any symptoms?" card on Today; Yes opens the symptom picker at your wake-up time. The Waking up entry also has "Woke up with a symptom? Add it".
- Insights: "Waking up with symptoms" (how many mornings, which symptoms, sleep the night before vs other nights, and symptoms that woke you).
- Report: episodes marked "(on waking)" or "(woke me)".

## v29 — Faster logging
- Sleep can be saved without a wake-up time ("🛏 Going to bed" at night). Today shows "Asleep since …" with ☀️ Just now / Earlier… (Now, −15, −30, −1 hr, or pick a time), shows hours slept, and flags night wakings that are missing a back-to-sleep time.
- Symptoms open a guided pop-up: pick → how bad (tap a number to move on) → how it started (just now / woke up with it / it woke me up / earlier) and still going / ended / came & went → Save, or More details for the full form.
- Food, supplements and medicine from the quick buttons open on their own screen with the typing box ready; "Add something else to this entry" brings back the other categories.
- Today groups live items under one "Now · N" heading with a Timeline link.
- Quick buttons change with the time of day: Woke up, Last night, Going to bed, Meal.
- Long-press an entry on the day list: Ended now, Update, Stop, Set wake-up time, Log it again, Edit, Delete (with Undo).

## v30 — A day list you can read at a glance
- Slim rows grouped by part of the day: main fact in bold, details small. Weather shows once per part of the day (with "pressure falling/rising" at 3 hPa or more); each entry keeps its own reading.
- Day strip from midnight to midnight: sleep, symptom bars colored by worst severity, dots for other entries, a line for now. Tap it to jump to the nearest entry.
- Filter buttons (All, Symptoms, Food, Meds, Sleep), only for what the day contains. A new entry or another day clears the filter.
- Symptoms and pain have a colored edge and number; "1 h 45 m later" shows the gap before one. Medicines show how long after a symptom began.
- Tapping an entry opens its details in place with Edit and Log again (plus Ended now / Set wake-up time when they apply). Hold and swipe still work.
- Bottom bar is one row with short names; "+ Add entry" is now "+ Add".
- Fixed: red edge from the hidden swipe buttons; Repeat/Delete ignored when tapped right after a swipe; a swipe interrupted by the phone left the row half open.

## v31 — One way to add things, calmer Today
- + Add opens one half-screen menu (More… is gone). The top row saves in one tap with Undo: usual meal or supplements (same set logged 3+ times in 45 days, right time of day, not yet logged today), water, urine, normal bowel movement, simple favorites. Hold a button for the form; "Change" picks which ones show. Medicines, symptoms and sleep always open a form.
- Every form is a pop-up with only what was picked; "+ Add something else to this entry" brings the category list back. Time is one small button. Back returns to the menu; tapping outside closes (asks first if something was typed).
- Short first, More details for the rest: Sleep (night of, lights out, music, wakings; the button lists what is in it), Mood (anxious, fearful), Pain (setting).
- One Activity form everywhere: Start now / Already done / Later. Edit list opens the favorites and hide settings.
- Today: "Now" is one card with a row and one button per thing (sleep, due reminders, refills, open symptoms, running activities); tap a row for more. Later reminders and planned activities fold under "Coming up". The four number boxes became one line on the day strip.
- Fixed: a sleep entry added between noon and 6 PM was guessed as the coming night; it now means last night.

## v32 — One way to pick everything
- Symptoms, activities, food, supplements and medicines share one picker: search box that also adds new names, Favorites, Used most lately, your own list, then groups. Buttons are the same: Save now (Start now for an activity) or Next for details. Back keeps what was picked.
- The picker lists everything ever logged, not only saved items. Medicines and supplements show and reuse the saved or last dose; search also knows brand names.
- One Organize screen for all five (link in the picker, or My data > Buttons): favorites with order, groups (move or create), rename or combine two names (changes past entries after asking, with Undo), hide and show again, dose and refills.
- Activities have groups: Home & errands, Screens & desk, Exercise, My activities.
- The star now means one thing everywhere: favorite. Older saved lists are kept and still hold doses, refills and food tags.
- Text left in the search box is added when Next is tapped, not lost.
- Fixed: a symptom added while viewing a past day was saved on today.
- store.pref[kind].grp = { nameKey: group } is new and included in backups.

## v33 — Clearer label
- Buttons that end an ongoing symptom now say "End" (Now card, entry details, hold menu, episode view). "Ended" stays where it describes something that already happened.

## v34 — Clearer layout on all four tabs
- Today: the day row shows the last 7 days (older days in 7-day blocks). Bottom row is Symptom, one button that fits the time of day (Woke up, Last night, Meal, Bedtime, otherwise Activity) and + Add. Favorites are in + Add.
- Calendar: one number per day with a caption; switch between Symptoms (worst that day) and Sleep (hours, on the day you woke up).
- Insights: sentences first, marked Clear or Maybe, each with See why; "Nothing clear yet" lists what was compared; all charts are under Look closer. The app says "symptoms" where it used to say "pain" for any symptom.
- My data: backup card, For my doctor, What I log, Settings. Restore, import, export, safety copies and the backup reminder are under "Restore, export…".
- My lists replaces Buttons, My favorites and My saved lists. Doses and refills are in Organize for Medicines and Supplements. Buttons added while describing a symptom are under "My other buttons".
- Full-page screens have a Back arrow that goes one step back.
- Fixed: the activity card could show colored numbers and still say nothing stands out; the "Saved" message blocked taps on the header.

## v35 — Last night
- A night's sleep has its own heading, "Last night" ("The night before" on past days), always first on the day you woke up, whenever it was logged. The row shows the wake-up time ("–" until it is set). Sleep started with Bedtime stays on that evening until a wake-up time is set, then moves to the next morning. Stored data is unchanged; only where it is shown.
- Naps, and sleep saved together with a meal, medicine or similar, stay at their logged time.
- Morning now starts at 4 AM: Night 12–4 AM, Morning 4 AM–noon, Afternoon noon–6 PM, Evening 6 PM–midnight.
- Empty strip under the tabs: a known iPhone bug (WebKit 313800) that can leave a Home Screen app one status bar too short after the keyboard closes. The app now re-measures the screen when that happens (up to 3 tries, only with nothing open and nobody typing); if the phone does not recover, the tabs use less padding (html.short). Not confirmed on a real iPhone.

## v36 — The same answers everywhere
- Activity form: Doing it now / Finished / Later. "Doing it now" has a start time (Now, −15 min, −30 min, −1 hr or an exact time), so something begun earlier can be logged as still going. "Finished" takes start and end; the length starts at that activity's usual one (middle of the last ten). Works on past days (finished only) and future days (plan). The full form uses the same words in the same order.
- The same row of time buttons is in every new entry, the symptom pop-up and the wake-up pop-up. Each tap goes further back.
- No doubles: an activity already running, or a symptom already going, is opened or updated instead of added again.
- A logged time that hasn't happened yet asks whether you meant yesterday. Notes and planned activities may be in the future.
- Every save has Undo, edits included. Opening or holding an entry offers End / Stop now, and "ended/stopped earlier" in the hold menu.
- Lengths are always written "7 h 13 m" (calendar squares stay short: 7h13). Starting an activity also saves the weather.
- Fixed: a planned activity switched to "doing it" kept its future time; help text said "Ended" for the End button.
- Strip under the tabs: it only shows the page color, so while the phone is too short the page takes the color of the tabs (or the open pop-up). My data shows version and screen height at the bottom, for checking.

## v37 — One place for pain, waking and weight
- Pain is a symptom (first in Body & muscles). On its own it opens one form: time, where, how bad, still going. Shown as "Pain (Neck)"; each body area is tracked separately while it is going on, and together as "Pain" in Insights. Another pain in the same place updates the one going on.
- Waking is part of Sleep: sleep.feel (1–5) and sleep.feelNote, also in the Woke up pop-up. Counts on the day you woke up.
- Weight is only in Weight & BMI; Vitals has "Add weight too". A weight pasted from Apple Health goes to Weight.
- The pain, wake and cycle categories stay in the code (liveCat) so old entries show and open; no button makes new ones.
- Tidy up past entries: a card on Today, a page with a preview from your own entries, Not now, Undo (My data keeps "undo"; store.tidy holds the originals). Entries changed after tidying keep the changes. Left as they are: pain rated 0, waking with no sleep that ended up to 6 hours before, and two different weights in one entry. Version 1 entries that held the same number twice become one symptom. Old pain has old:true and says "length not recorded"; it gets no follow-up question.
- "Where things went" shows once in + Add.
- Fixed: the safety copy made before restoring a backup was overwritten seconds later by the daily copy. Copies made before a restore, going back, or tidying up are now kept separately (last 5). Going back to a copy also saves the current log first.
- Fixed: restoring a backup lost the link between an entry and its reminder.
- Doctor report says "symptom level" where the number covers all symptoms.

## v38 — Neck, back and joint pain are Pain with a body area
- "Neck pain", "Back pain" and "Joint pain" are no longer ready-made symptoms. Typing, searching or picking one gives Pain with Neck, Back or Joints filled in (new areas: Back, Joints). Searching a body area finds Pain too.
- Tidy up past entries moves logged ones, with preview and undo. An area already set is kept (Lower back, Knees). Severity, updates, end times and "still going" stay. Favorites follow.
- Left alone: an entry whose name and area disagree (Neck pain, Shoulders), and a name a symptom test is using.
- Each tidy-up can be undone in turn (store.tidy.prev). Saying "Not now" in v37 doesn't hide this one; it asks once (meta.tidyNo = 2).
- Insights, Pain, See why: lists where it hurt and how often.

## v39 — When did it end?
- One pop-up for "Stopped earlier…", "Ended earlier…" and a medicine ticked more than 30 minutes late: exact time, Now / −15 / −30 / −1 hr, the day when it began on an earlier day, and a shortcut (usual or planned length; On time for medicines). Not before the start, not in the future. Uses #wk with `en`.
- Symptom updates logged after the chosen end are removed (it says so; Undo brings them back).
- "How bad" can be for an earlier time. It is put in order, compared with how bad it was then, and "Ended then" ends it at that time. Updates now have Undo.
- The full activity form has Started and Ended times. Changing one keeps the other.
- Tall pop-ups scroll instead of going under the status bar; the time wheel always opens on top.

## Version 40 (Dec 23, 2026)
- `#stk` date strip (`stkUpd`): Today when scrolled, over every form, other tabs. Amber = not today. Header says Today / Yesterday / N days ago.
- One symptom = one form (`painHTML`): time, where, how bad, still going, note. Several symptoms still go step by step.
- Places: `s.spots=[{a,s}]` (side left/right/both), with `s.area` kept as the same thing in words. Read with `spotsOf`, write with `setSpots`. Old names map through `AOLD`. Full list is `#bp`.
- `ctx.doing` is text for one, a list for several. Always read with `ctxV`.
- Past days: symptoms end after 1 h unless told otherwise (`pastEnd`, `qkEndLM`); "still going today" is its own button.
- Log again asks today or same day (`askAgain`). Morning card: Already logged, and hides after a symptom within an hour of waking.
- Insights: `painTotal` counts every ache together, plus where headaches are.

## Version 41 (Dec 23, 2026)
- `symDays(date)`: every symptom on every day it lasted, with that day's worst number. dayStats, Calendar, Insights, the report and the day view all use it. "Worst point" everywhere, not the starting number. The spreadsheet lists the start and each update.
- Days in between show "From an earlier day".
- Log again: drops note, wake, worse, "how you felt"; activity starts now; sleep gets fresh times; anything still going is updated instead (`againRunning`, `openTwin`). `saveEntry` also refuses a second running one, an activity ending later than now, and the same sleep twice.
- Future days: `notYet` asks first. Past days: quick times and "Save on Mon., Dec. 21" in every form.
- One style: `sNm` = "Headache · left temple", dates via `mdDay` / `shortDay`.
- One-symptom form needs a number, a place or a note.

## Version 42 (Dec 23, 2026)
- Headache and Migraine forms start with a head picture: `headPic` (form), `headSVG` (drawing), `HZ` (spots, four views), `hdV` (view shown per form). Works like a mirror: your left is on the left. Color follows the number (`HCOL`). Both sides, Whole head, Same as last time. The old buttons are behind "Pick from a list instead" (`meta.headList`).
- The same picture is in the update sheet and the full body list. A move is saved on the update: `s.ups[].spots`. `s.spots` stays the starting place. Read with `spotsAt` / `spotsEver`; `whereTx` writes "left temple, then whole head".
- `s.feels`: throbbing, pressing, worse when moving, nausea, light, sound. Optional.
- Insights and the doctor report: `painTotal().HF` counts per spot, one side or both, and how it felt. The app never names a headache type.
- New places: Whole head, Base of skull.

## Version 43 (Dec 24, 2026)
- Body picture for symptoms with a place (`hasBody`): `BART` drawings, `BZ` spots, four views, same machinery as the head. Form names ending in B (`qkB`, `bpB`, `insB`) are the body; `picFor` switches to the head picture when the head is tapped (`hdZoom`). Old chips are behind "Pick from a list instead" (`meta.bodyList`).
- Cycle tracking, off until turned on (`store.profile.cycle`, `cycleMode`): `periods()`, `cycleInfo()`, `cycleDayOf()`, Today card `renderCyc`, one-tap flow `cyQuick`, calendar dots, Insights `cycleCard`, report `rpCycle`. `d.cycle = {flow, cramps, tags, more, temp, note}`. Cramps count toward the day's worst number. No fertile-day guesses.
- "Worth showing your doctor": `smartCards()` uses fixed published rules only (ICHD-3 menstrual window and medicine days, FIGO cycle limits), each with a source link and "Add to my questions". Never names a diagnosis as fact.
- Urgent signs after saving: `urgentKind` / `showUrgent` (sudden worst headache, 10 of 10 headache, chest pain, soaking a pad every hour).
- Copy summary: `summaryText`, editable before copying. No AI or company is named.
- Test 6 uses the real clock and fails before about 7:10 AM Central. Not a bug in the app.

## Version 44 (Dec 24, 2026)
- A nap is listed at the time it started: `napSync` keeps the entry time equal to "Fell asleep" in the form, `saveEntry` enforces it, and `napFix` corrects naps saved by older versions when the app opens or a backup is restored. Mixed entries (nap + symptom) are left alone.
- A nap can't end later than now. A nap that starts later than now asks about yesterday.
- A full night written down in the evening belongs to last night, not tonight (`autoNight`). A night that isn't over can't be saved with a wake-up time. The made-up "lights out = now" is dropped in that case.
- Test 6 uses the real clock and can fail early in the morning and late in the evening. Not an app bug.

## Version 45 (Dec 28, 2026)
- Buttons under an opened entry: End / Stop / Set wake-up each get a full-width row; Edit and Log again share a row. End buttons use the symptom's name, with the place only when two share a name.
- Update sheet title no longer runs into Cancel. Favorite tiles in + Add show two lines at most. Small-phone fixes for "Change", "Restore, export…" and the rested labels.
- `/tmp/scan.py`-style check: load long names, open every screen at 375 and 320 wide, flag buttons that are narrow with 3+ lines, overflow, or break words.

## Version 46 (Dec 29, 2026)
- Insights → "What comes before": `tgRun(name)` compares, inside this one log, how often a symptom started on days with a factor in the 24 hours before against the other days (`tgOutcomes`, `tgHTML`, `tgLines`, `rpTg`). Up to 180 days.
- Rules: days the symptom was already going are left out; today is left out until it starts; a factor needs 5 days with it and 5 without, and the symptom 5 start days. Fisher's exact test (`fisher`): Likely p<0.01, Possible p<0.10, both only when the rate differs by 1.5x. "No link found" needs 10 days each way.
- Factors: sleep the night before (`sleepByNight()[day-1]`: nights are keyed by the evening they began), waking tired, pressure change, exercise, mood, stress, anxiety, water, weekend, period window, caffeine, alcohol, top 10 foods, top 5 supplements. Pain medicines are left out on purpose (taken because of the symptom).
- Also in Copy summary and the doctor report.

## Version 47 (Dec 30, 2026)
- Symptom details: End now gets a full row, "Ended earlier…" and "Update how bad" share a row, Edit entry below.
- "Categories to show" tiles fit on small phones.
- The cramped-button check now also opens every sheet, the Symptom details screen, each Insights detail page, and the symptom forms.

## Version 48: pain that doesn't go away
- Today: a once-a-day card for any symptom going 12 h or more with no number yet today ("how is it today?", 0-10, one tap, Undo, "Not now" hides it for the day; 0 ends it). Saves as an ordinary update in `s.ups`. `renderDaily`, `meta.dcSkip`.
- `symNums(name)`: only the numbers really given (start + updates), by day. `longRuns(ids)`: symptoms present on 7+ days and at least 3x as many days as they started.
- "What comes before": for those symptoms `tgRun` switches to `mode:'level'` and compares days above the usual (median) number with the other days that have a number. Days without a number are left out, never assumed.
- Pain card, report and Copy summary: a plain line for a long-running pain (days present, usual, worst, days lower than usual).
- No stored data is changed or migrated.

## Version 49: what helped / what made it worse, every time the number changes
- Daily card: after a tap, if the number moved, the card asks one optional question (up: what made it worse, down: what helped). Answers go on that update (`u.worse`, `u.helped`). `dcAsk`, `dcTag`, `dcAskHTML`.
- Update how bad: the matching question moves right under the numbers; green "Down from X to Y" note. "Anything helping?" no longer starts pre-ticked; picks are saved on the update and added to the symptom's `helped` list (never removed from it here).
- `helpOpts(name)`: body pains get Heat, Stretching, Rest, Changing position, Massage first.
- Insights, "What comes before": "What you noted when the number changed" counts days per answer (`saidOf`).
