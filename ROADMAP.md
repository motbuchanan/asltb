# ASL with TB: Roadmap

**Current:** v0.5 · Dec 8 2026

## What it is
Class companion for Teacher Bill's ASL class. Bill teaches from Lifeprint in person; the app holds Bill's own weekly word list and links each sign to Lifeprint. Runs in the Clevertouch browser and installs as a PWA on iPads and phones. Four parts: Lessons, Spell it, Dictionary, Shot list (teacher only).

## Shipped in v0.1
- (Replaced in v0.5) Lessons 1 to 15 plus Everyday; card per sign with word, fingerspelling, sign picture, Say it, Lifeprint link.
- Spell it: type or tap letters; handshape tiles per letter; Say it; matching signs show below.
- Dictionary: search plus lesson filter; tiles marked when a picture exists; tap opens the card.
- Teacher switch: Shot list per lesson (have / needed, exact file names, copy needed list) and "Make this lesson this week."
- Pictures are found by file name; no list to edit. Missing pictures show "Picture coming."
- Teacher Bill's 10 sign pictures loaded. guide.html: picture guide for Teacher Bill (updated Dec 8 2026 for weekly word lists).

## Shipped in v0.2
- Header spells A-S-L with the hand pictures (letter under each) beside the title.
- 26 public domain stand-in letters live (see Open queue).

## Shipped in v0.5
- Word list is now Bill's, by week, in words.js inside index.html (format: [week, "WORD", "lifeprint path"], weeks named in WEEKS). Seeded with Week of Dec 7 (26 words) and Class words (his 10 drawn signs). The 331-word Lifeprint lesson list and its "also means" text are removed; the old list is kept outside the repo only.
- Why: Lifeprint's permission page allows linking and in-person teaching, but not using its materials in apps or online tools, electronic study cards, or scraping. Linking stays; everything shown in the app is Bill's list, Bill's pictures, or public domain letters.
- Rail shows Bill's weeks; dictionary and shot list filter by week; footer credits "Sign videos: Lifeprint.com".
- Old saved "Lesson 4" settings fall back to the first week.

## Shipped in v0.4
- Lifeprint is the default for every sign: a word card with no picture shows a big "See it on Lifeprint" panel (Dr. Bill Vicars' pictures and video). When Teacher Bill's picture for that sign is in the repo, it replaces the panel automatically and a smaller "Lifeprint video" button stays beside Say it. Teacher mode shows the file name to use.

## Shipped in v0.3
- Header redesign: the title is fingerspelled in hand cards (A S L with T B), printed letter under each. Cards deal in one at a time with a plaid reading bar sliding under each; tap the title to replay and hear it. Still under reduced motion.

## Locked decisions
- The word list is Bill's. Never paste Lifeprint lesson lists, glosses notes or images into the app; link to Lifeprint pages only.
- New weeks: Bill sends his word list, Mot or Claude adds a week to words.js.
- Teacher Bill makes all pictures (his photos, illustrated with ChatGPT) and sends them to Mot.
- No video for now.
- One PNG per sign named by word (`thank-you.png`); letters `letter-a.png` to `letter-z.png`.
- Flat files in one folder. No student data collected.
- The TREND enterprises letter poster can't be used in the app (copyright).

## Open queue
- Bill to confirm the Week of Dec 7 name and list, and send each new week's words.
- Letter pictures: 25 public domain stand-ins loaded Dec 4 2026 (Wikimedia Commons "Sign language A.svg" set, wpclipart.com, public domain). letter-o.png added Dec 5 2026; all 26 in. Teacher Bill to check palm direction; his own hand photos replace these later under the same names.
- HELP picture: arrow points down; standard HELP lifts upward. NO start frame to check.
- Test speech (Say it) on the Clevertouch.
- break-it run before v1.
- Fingerspelling fade option for the student.
