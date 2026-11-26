# GS 1250 Service Log (Version 4)

Service log for a BMW R 1250 GS. An installable web app for GitHub Pages, like My Pool.



## Version 11
Upload `index.html` and `sw.js` only.

- Bike photo: the photo picker is now attached to the page (more reliable on iPhone) and the app checks that the photo was really saved; if it did not fit, it says so.
- The bottom menu sits at the very bottom of the screen, without the empty space under it.

## Version 10
New files in this version: `pdf.min.js` and `pdf.worker.min.js` (PDF.js, open source, used to show your own manual). Upload them next to `index.html`.

- Several bikes: swipe left/right on the home picture, "+" adds a bike (ready GS 1250 data or an empty profile). Each bike has its own history, tyres, costs, intervals, torques and specifications. The three stripes and the boxer show only when the name or description says BMW or GS.
- Settings (gear icon) drop down from the top, in categories: bike profile, service intervals, PDF report (opens inside the app, zoom, save/share), backup (save to / load from the device, GitHub sync), appearance (dark, light, automatic), language and notifications. No Close button: tap outside or drag the handle; unsaved changes ask first.
- Service intervals: add, rename, delete. The maintenance schedule is built from them, with coloured dots (done, coming up, overdue, not yet, no record), fixed name and time columns, and it extends past 100,000 km.
- Service item text is editable, with extra lines. Own work labels in a new entry. Torques for the chosen job inside the entry form.
- Tyres: profiles, pressures (road, loaded, off-road), seasons, sizes picked from a list, and a two-step change (final kilometres of the old tyres, then the new ones).
- Guides: own menu that stays in place, sections can be hidden, torques grouped by job and fully editable, own manual PDF with page shortcuts (kept on the phone), YouTube videos with your own names.
- Buttons are at least 44 px.
- Data file: `gs1250.json` now holds all bikes. The first bike is also written in the old layout, so a phone still on version 9 keeps working and cannot wipe the other bikes.
- The new screens are in Greek only for now.

## Version 9
- Home screen: animated boxer engine on the left in gold lines (crank turns, both pistons move out together, small flash at ignition). Still drawing if the phone asks for reduced motion.
- Wheel a little smaller and further right to make room.
- The "Add a photo of your bike" button is gone from the home screen (still in Settings → Use my own photo).

## Version 8
- Home screen wheel redrawn closer to the real one: gold rim, 40 silver cross-spokes fixed at the rim shoulder, black hub, 305 mm drilled brake disc, tyre with tread. It still turns slowly.

## Version 7
- PDF report: no purchase price, no "My work / Dealer" column. Shows the service and what was done (and the shop name only if typed). Costs stay.
- Manual tab: new Checklists — BMW service standard scope (18 checks), diagnostic after the service (MotoScan), battery change, rear brake soft (BMW TSB steps), reset adaptation values, ABS bleed. Ticks are saved and synced; "Log it in the history" opens a pre-filled entry.
- Brake pad guide: front pads for Hayes calipers (BMW, Brembo 07GR90SA, EBC FA724HH) instead of the Brembo-caliper part.

## Files
- `index.html`, `sw.js`, `manifest.json`, `icon-*.png`: the app. Upload these to a public repository (for example `gs1250`) and turn on GitHub Pages.
- `data-repository/notify.yml`: goes in your PRIVATE data repository at `.github/workflows/notify.yml`.

## Set up
1. Create a public repository `gs1250`, upload the app files, Settings > Pages > Deploy from branch `main`.
2. Open `https://YOUR-USER.github.io/gs1250/` in Safari and Add to Home Screen.
3. Create a private repository `gs1250-data` (tick "Add a README" so it is not empty).
4. Create a fine-grained token: only repository `gs1250-data`, permission Contents: Read and write.
5. In the app: gear icon > GitHub sync > user, `gs1250-data`, token > Save and sync now.
6. In `gs1250-data` create the file `.github/workflows/notify.yml` with the contents of `data-repository/notify.yml`.
7. In the app: gear icon > Monthly reminder > Turn on notifications > Allow.
8. Test: `gs1250-data` > Actions > GS Log notifications > Run workflow.

## What it stores on GitHub
- `gs1250.json`: all your data, plus a short list of what is due for the notifier.
- `push.json`: the phone's push address and the sending key. Keep the repository private.
The token and your own bike photo stay on the phone only.

## Notifications
Sent around 9:00 Cyprus time: on the chosen day of each month (enter your kilometres), and on the day a time-based service becomes due (oil change after one year).

## PDF
Settings > Create PDF of the full history opens the print window. Choose Save as PDF or share it.

## Torque values
Collected from published BMW data and owner sources. Confirm against the BMW repair manual for your model year.

## Version 2
- Guides rebuilt with drawings: numbered points show where each bolt is, with its torque. Step-by-step player highlights the points for each step.
- Torques, specifications, fuses, toolkit and the maintenance schedule taken from the BMW rider's manual (green tag). Values from other sources have an amber tag.
- Service items follow the manual: BMW service yearly, air filter check every 10,000 km added.
- Purchase date, price and km in Settings; Costs shows running costs and the total with purchase.
- Bike photo upload refuses photos that come out blank.
- History imported from BMW_1250_Service.xlsx: load gs1250-import.json with Settings > Load backup.

## Version 3
- Guides now show pictures: BMW parts catalogue drawings (upscaled by you) with gold numbers on the parts, and pictures from the BMW rider's manual with a legend under them. Each step switches to its picture. A small locator shows where the part sits on the bike.
- New guide: Service points on your bike (oil filler and drain, spark plugs, air filter, brake and clutch reservoirs, final drive plugs).
- My own drawings remain only for the wheel bolt tightening order and the valve clearances.

### Pictures and GitHub
The pictures belong to BMW and are for your own use, so they must not go on the public GitHub Pages site.
- `GSLog/` (public repository `gs1250`): the app, without pictures.
- `GSLog-private/img/` : upload the whole `img` folder to your PRIVATE data repository `gs1250-data`, so the path is `gs1250-data/img/...`.
With GitHub sync set up, the app loads the pictures from the private repository. Without it, the guides say the pictures were not found.

## Version 4
- Greek language: Settings > Language > Ελληνικά. All screens, guides, tables, the PDF and the phone notifications switch. Your own entries stay as you wrote them.
- Search finds Greek words too, with or without accents (λάδι, λαδι, φρένα), plus Greeklish.
- Fixed: the progress ring on the home screen was squeezed by the locator ring.
- notify.yml updated for Greek notifications: replace the file in gs1250-data/.github/workflows/ when you move to GitHub.
