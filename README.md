# Park Pool Check for phones (v1.0, from T-Deck firmware v1.6)

A phone web app with Park Check and Pool Check. No app store: open it in the phone's browser and add it to the home screen.

## Put it on your phone (once, about 5 minutes)
GPS on a phone only works for pages served over https, so the folder needs a home on the web:
Live at https://bombarules.github.io/PhoneParkPoolCheck/ (GitHub Pages, from the gh-pages branch).

Other ways to host it, if ever needed:
1. On a computer, go to https://app.netlify.com/drop (free; sign up with email or GitHub).
2. Drag this whole ParkPoolCheck-phone folder onto the page. You get a link like https://something.netlify.app
3. Open that link on your phone.
   - iPhone (Safari): Share > Add to Home Screen.
   - Android (Chrome): menu > Add to Home screen / Install app.
4. Open it from the home screen and allow Location when asked.
(GitHub Pages or any https web host works the same way: upload the files as they are.)

## What it does
Parks: all 79 parks and pools, nearest first with distance and days since the last visit (red after 14 days),
search and filters, GPS "You're at ... Check in?" and "Did you leave?" prompts (or Auto mode), report issue,
safety check, visit note, snow depth, check out, Storm mode (parks left, nearest first), Recent (with delete),
Send to ParkUniverse (same requests as the T-Deck), CSV files.
Pools: board of the 7 pools with status, chlorine and pH colour-coded by your ranges and "Test due",
readings, status, opening checks, log, filter and flow (backwash due), water balance (LSI), bather count,
incident clocks (CDC times), dose calculator, pool size, weather hold with strike-again clock, today's report, CSV files, settings.

CSV files have the same columns as the T-Deck's /parks and /pools files.

## Not on the phone version
LoRa team alerts and radio test (phones have no LoRa radio), assets mapping, Get updates from ParkUniverse,
Pool Check's parts trays / 3D plant rooms / backwash steps, chemical stock, maintenance jobs, guard rotation,
the one-tap Pool Check send to Park Universe, and the beeper (the phone vibrates instead, where it can).

## Your data
Everything is saved in the phone's browser storage for that link. Use More > Save backup now and then;
Restore loads it on another phone. Clearing the browser's website data deletes it.
GPS prompts only run while the app is open on screen (a browser limit).
