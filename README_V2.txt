BP MOBILES HUB - V2 (redesign)
==============================

NEW / CHANGED FILES in V2
- index.html   : redesigned home page (search, categories, trust strip, horizontal rows)
- style.css    : light white theme + home page styles
- script.js    : product search accepts ?q= from home search bar
- sw.js        : cache version bumped to v2
- icons/icon-192.png added (manifest path)

UPLOAD STEPS
1. Upload ALL files in this folder to the hosting root (replace old ones).
2. Firebase console > Firestore > Rules: paste firestore.rules.txt, Publish.
3. Firebase console > Storage > Rules: paste storage.rules.txt, Publish.
4. Phone-la site open panni, browser site data clear pannunga
   (or PWA-va uninstall panni thirumba add pannunga).
   Illana pazhaya design thaan theriyum (service worker cache).

MISSING ASSETS (ithu indha zip-la illa - pazhaya hosting-la irundha
appadiye iruka vendum, illana upload pannunga):
- logo.png
- favicon.ico, favicon-16x16.png, favicon-32x32.png
- apple-touch-icon.png
- icons/icon-512.png, icons/icon-192-maskable.png, icons/icon-512-maskable.png
  (sw.js install aagaadhu, indha files illana offline cache fail aagum)

KNOWN TODO
- customers collection rule still open (read/write: true). Live pannura mundhe fix pannanum.

LOGIN PAGE REDESIGN (V2, latest)
- account.html : split layout (brand panel + frosted glass login card)
- script.js    : login / signup / forgot-password markup redesigned.
                 Same IDs, same logic (no backend or flow changes).
                 Added show/hide password button.
- style.css    : login styles only, scoped to body.auth-page (other pages unaffected)
- sw.js        : cache version bumped to v3
Upload account.html, script.js, style.css, sw.js again to hosting.
Then clear site data on the phone (or reinstall the PWA).

PRODUCT PHOTO ARROWS (latest)
- script.js : product detail main photo-la left/right arrows, 1/6 counter, swipe support
              (phone, accessory, laptop detail pages)
- style.css : arrow + counter styles
- sw.js     : cache version v4
Upload script.js, style.css, sw.js to hosting again.
