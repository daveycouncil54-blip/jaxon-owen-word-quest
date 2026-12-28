JAXON & OWEN'S WORD QUEST COMPETITION — v1.0 connected qualification build
This is a NEW application, not an update to Jaxon's original Word Quest.

WINDOWS SETUP
1. Extract this ZIP into C:\JaxonOwenWordQuest (the same folder containing the already configured firebase-config.js).
2. Do not overwrite or rename your existing firebase-config.js. The ZIP includes firebase-config.example.js only as a reference. If your real file is missing, copy that example to firebase-config.js and insert your Firebase web API key. Do not include passwords or administrative keys.
3. Create a NEW GitHub repository (recommended name: jaxon-owen-word-quest). Never upload these files into jaxons-word-quest, the original game.
4. Upload these nine web files to the new repository root: index.html, app.js, engine.js, words.js, firebase-config.js, manifest.webmanifest, sw.js, icon-192.png, icon-512.png. Enable Pages from main / (root). Do not upload credentials, backups or test data. Public hosting makes the app code and vocabulary visible; no private history is hosted there.
5. Use the two existing Firebase accounts, choosing JAXON or OWEN and the corresponding password. Do not share passwords. Sign-in requires internet. Firestore rules from Step 7 must already be published.
6. Before real competition use, independently verify account separation, two live scores, saved hints, timer recovery, and iPad layout. Use the one free practice puzzle only if you are prepared to consume it or have a separate test project; do not create official test records with the boys' accounts.

DESIGN AND LIMITATIONS
- Same multiset of 2,000 answers per player, individually shuffled, 1,511 distinct answers. The fixed schedule and dictionary are visible in client code; this is an honor-based game.
- Six guesses, cumulative green positions and discovered-letter counts, 50 hints per player (one per puzzle; repeat display is free). A practice hint is free.
- Cloud Firestore transactions update player data, completion history and score counters atomically. Online connection is required for official actions. Offline shell caching does not provide offline gameplay.
- Timer drafts saved on device; periodic cloud checkpoints and action commits preserve active play. Closing suddenly and switching devices before the next checkpoint can lose recent unsynced time. Simultaneous play on two devices is discouraged; revision checks reject stale updates.
- Private history can be exported. No restore overwrite is provided because the cloud account is authoritative.
- Firestore rules restrict access and score shape, but authorized players can manipulate their own client-side data; they are not an anti-cheat system. Server-side validation and a separate administrator UI have not been implemented. Use Firebase console for administration.
- Exact monetary prizes for the new competition have not been assumed. Existing time/accuracy qualification thresholds are included.
- Firebase live connection, permissions, browser layout, physical-device installation and full cross-device synchronization are not yet qualified. The web API key is supplied by the operator locally.
