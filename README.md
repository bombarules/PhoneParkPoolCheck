# Park Pool Check for phones (v1.0, from T-Deck firmware v1.6)

A phone web app with Park Check and Pool Check. No app store: open it in the phone's browser and add it to the home screen.

## Put it on your phone
Open **https://bombarules.github.io/PhoneParkPoolCheck/** on the phone (GitHub Pages serves this repo).
- iPhone (Safari): Share > Add to Home Screen.
- Android (Chrome): menu > Add to Home screen / Install app.
Then open it from the home screen and allow Location. GPS needs https, which GitHub Pages gives.

## What it does
Parks: all 79 parks and pools, nearest first with distance and days since the last visit (red after 14 days),
search and filters, GPS "You're at ... Check in?" and "Did you leave?" prompts (or Auto mode), report issue (with photos from the camera or gallery, shrunk to about 300 KB each),
safety check, visit note, snow depth, check out, Storm mode (parks left, nearest first), Recent (with delete),
Sync with ParkUniverse (sends check-ins to Reports > Check-in history, and to the storm run when one is open, issues to Field Reports with all their photos, safety checks (a failed one also becomes a Field Report) and pins for parks ParkUniverse has no pin for yet, then gets renamed parks, new parks and places, moved pins and assets, like the T-Deck's Sync), CSV files.
Pools: board of the 7 pools with status, chlorine and pH colour-coded by your ranges and "Test due",
readings, status, opening checks, log, filter and flow (backwash due), water balance (LSI), bather count,
incident clocks (CDC times), dose calculator, pool size, weather hold with strike-again clock, today's report, CSV files, settings.

CSV files have the same columns as the T-Deck's /parks and /pools files.

## Not on the phone version
LoRa team alerts and radio test (phones have no LoRa radio), mapping new assets,
Pool Check's parts trays / 3D plant rooms / backwash steps, chemical stock, maintenance jobs, guard rotation,
the one-tap Pool Check send to Park Universe, and the beeper (the phone vibrates instead, where it can).

## Your data
Issue photos: More > Files and backup > Issue photos.zip (Save or Share). The Photo column in Issues.csv names each picture in the zip. Backups include the photos.
Everything is saved in the phone's browser storage for that link. Use More > Files and backup > Save backup now and then;
Restore loads it on another phone. Clearing the browser's website data deletes it.
GPS prompts only run while the app is open on screen (a browser limit).

## Clear after sync (v1.6)
After a sync, check-ins, issues (and their photos) and safety checks that ParkUniverse confirmed are removed from the phone. Anything that failed stays and is sent next time. Check-ins during an open storm stay until the storm ends. Pools data is never touched. Turn it off under More > Sync > Clear after sync.
v1.7: issues and safety checks that were sent before v1.6 now clear too, and Learned spots.csv rows clear once every learned park has a pin in ParkUniverse (the GPS spots themselves stay on the phone for auto check-in).
v1.8: any issue or safety check that isn't waiting in the send queue counts as sent and clears.
v1.9: softer colors (no bright white; muted green, blue and red).
v1.10: no green. Neutral dark gray background, soft steel blue for Parks, soft lavender for Pools.
v1.11: no white text. Warm beige text, dark text on blue/lavender buttons.
v1.12: all writing centered (text boxes for notes stay left).
v1.13: text about 12% larger.
v1.14: Pools > Report has a Share report button (phone share menu, plain text).
v2.0: before/after photos on issues (Mark fixed, synced as Done with the after photo), overdue alerts (banner + optional daily phone notification, days set under More), monthly summary with chart (history kept 13 months), repeat-problem flag (same issue at the same park 3 times in 90 days, sent as high priority), Today's route (nearest-next order, opens Google Maps), pool chlorine/pH trends with drift warnings, and a PDF report to email (made on the phone).
v2.1: GPS accuracy in feet, GPS sheet (tap the GPS reading) with averaged precise spots and WAAS notes.
v2.2: stays checked in through app close and phone restart; asks right away when the screen comes back on (with 'I got here when the screen went off'); optional keep-screen-on while checked in.
v2.3: offline banner and auto sync when back online (stays signed in to ParkUniverse, password never saved), daily wrap-up on Recent, voice notes (Speak button), park QR codes (printable sheet, scan to check in), lightning and wind warning on the Pools board, supply list with low-stock warnings, time sheet export for payroll; sync now also sends pool readings, logs, pool visits and supplies to ParkUniverse.
v2.3.1: opens from the saved copy after 3 seconds when signal is weak (no more stuck splash screen); a startup problem now shows a message with Reload app files instead of a blank screen.
v2.4: matches Park Universe v2.18. Scan QR now also reads Park Universe park signs ("Welcome! Scan me") and checks you in, with the zone in the note when the sign has one. New issue choices Playground, Sign damaged, Pool problem and Event, and any issue at a pool is filed as Pools, so Park Universe's Impact report counts them in the right area. The park sheet shows Park Universe zones (with "You're here") and sign visitor counts for the last 30 days, updated on each sync.
v2.5: ideas from Park Universe. Today's plan (the office's attention score and route: open tasks, open reports, items needing work, days since the crew was there, sign visits vs crew time), open Park Universe tasks on the park sheet with Done (sync closes them), "Resident said…" testimonials with an OK-to-share check (go to the Impact report), ★ Impact photo on issues, zone on issues and check-ins (picked or from GPS), and busy times from the park-sign scans. After each sync the phone saves the plan's top 5 as "plan-today" for the T-Deck.
v2.6: matches Park Universe v2.30. Photo stamp: new issue and "fixed" photos get the date, time, park, issue and GPS printed along the bottom (More > Photo stamp, on by default). Safer sync: if ParkUniverse turns down one record, the rest still go; the turned-down record is set aside (nothing lost), tried again after 6 hours or with Try again now, and listed under Set aside on the ParkUniverse card.
v2.7: brings the Obsidian vault (BombaVault) to the phone. Each vault refresh saves one record in Park Universe (vault-phone-pack) and sync brings it down. How to fix: picking an issue type shows the crew SOP for it, and open issues get a How to fix button. Repeat problems: checking in where one keeps happening buzzes and shows its root-cause checklist from the vault. Crew tasks show right under the check-in card, with Done and Add a task here (sent to Park Universe, then the vault's Crew tasks). Reports with no park: Recent and More list them with a guess from the title; pick the park and sync saves it on the report (only if it still has none); at a park, 'Is this report from here?'. Today's route: a Vault button shows the vault's route board in order, ticked off by check-ins. Equipment: a banner 14 days before a service is due (from each Service log), More > Equipment, and Serviced, which the vault adds to the log. Seasons: each playbook pops up two weeks before it starts, with tick boxes and Hide until next year; the daily alert mentions seasons and equipment too.
v2.8: tidier pages. Recent is split into Today, Issues and History; the day's stops fold to the last 5, issues are one line each (tap for photos, how to fix and Mark fixed), and Delete moved inside each history entry. More is a short menu: Sync, Reports, Time sheet, Supplies, Equipment, Reports with no park, QR codes, Files and backup, Settings, each on its own page with a count when something needs a look. The ParkUniverse card now lives in one place (More > Sync), with a one-line link on Storm. Parks shows about twice as many parks per screen, with Scan QR beside the search box. Sync fix: an issue with a photo now sends its report before the photo (ParkUniverse turned the photo down when it came first, which also held up every issue behind it), and one stuck issue no longer stops the rest.
v2.8.1: no sideways movement (the Today's route switch was wider than the screen), all six Parks filters show at once with no slider, the "Nearest first" line is gone, and side margins are slimmer.
v2.8.2: the sync sign-in sheet no longer has the explanation paragraph.
v2.8.3: explanation text is gone from every page. Labels, live numbers, "turn on location" hints, and pool safety, dosing and data-loss warnings stay.
v2.9: also runs inside Park Universe, as its Park Check page (Work > Park Check). There it uses Park Universe's sign-in, so there is no second password, syncs by itself, has a "‹ Map" button, and can be set as the page Park Universe opens on (More > Settings > Start on this page). Scan QR falls back to taking a photo of the code when the page can't use the live camera. The normal link works as before.
v2.9.1: Auto check-in is Off or Auto. Off (the default, and what Ask becomes) never asks "You're at…" or "Did you leave?"; check in by tapping the park. Inside Park Universe the title is Check In.
v2.9.2: GPS check-in on the Pools side is off by default too, and switched off once on every phone. Turn it on again in the Pools settings.
v2.9.3: Off is on the right of the Auto check-in switch, like every other switch.
v2.10: snow photos. Snow depth now takes photos (camera or gallery, stamped with the date, park and depth). They go to Park Universe as a Snow report with the depth, already Done, so they show in Reports but never in the waiting list.
v2.10.1: "Snow removal" is a choice in Report issue; it goes to Park Universe under Snow, at pools too.
v2.10.2: "Homeless trash" is a choice in Report issue. It goes to Park Universe under Homeless (private), at pools too, and is never an Impact photo.
v2.10.3: a safety check that fails only on homeless trash is named "Homeless trash" in Park Universe.
v2.10.4: the PDF report uses the whole page: each issue with its writing on top and its photos as large as they fit, from the full-size photos (all of them, not only the first).
v2.11: "What a resident said" takes photos (camera or saved pictures, several at once). They sync to Park Universe with the testimonial. Pictures picked from the phone are not stamped, because they were not taken here and now. "Make it an issue to fix" on the same screen also saves the comment as an issue, with its words and pictures, so it is tracked until it is fixed; without the OK to share, only the issue is saved, with no name on it.
v2.12: a saved issue can be changed at any time, also after it was sent or fixed. "Edit or add photos" on the issue changes the issue type, park, zone, note and what was done, and adds or removes before and after photos (several at once). Mark fixed takes several after photos. Every photo shows on the issue, sharper, and a tap opens it full size with Save and Share. Sync sends the changes to the same report in Park Universe and brings in photos added there; anything the office has reworded since stays as the office wrote it.
v2.12.1: saves data and battery. In another app or with the screen off it fetches nothing new and turns GPS off; it only finishes sending what is waiting (up to 10 minutes). It catches up when you come back.
