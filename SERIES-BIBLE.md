# NEO Series Bible

This is Hugh Howey's NEO (MIT license) with The Plot Dude's Series Bible built in. It is a fork, kept as a branch (`series-bible`) on top of NEO's own history so new NEO releases can be merged in.

## What it adds

- **Characters, Locations and Events tabs** after Darlings, for any book whose folder holds a `series-bible.json`. They are view only; the bible is edited in the Series Bible app. Find (⌘F) searches them.
- **"Series Bible Summary of What You Wrote"** on each chapter that has an AI summary: on its outline card (short label "Series Bible" while the card is closed, the full label when it is open), under its line in the outline's List view, and on the chapter's card in the pane beside the page. It sits under the writer's own note and never changes it.
- **Ask tab**, after Events. A search box finds characters, locations, events and chapter summaries in `series-bible.json` (every word, any accents), on any computer, offline; a result opens its entry or its chapter. Below it, questions about the open book go to The Plot Dude's Series Bible (1.4.0 or later) when it runs on the same computer; it answers from the bible first and reads the manuscript only if it has to. The app leaves a small file only on that computer (`~/Library/Application Support/PlotDude/series-bible-bridge.json`: port and a token); the book is named by its NEO folder, the same on every Mac. Without the app the tab says so and searching still works. Answers are kept while NEO is open, never written to the book.
- **"Also known as"** on a character or location that has other names (Series Bible 1.5.0 and later: `aliases` in `series-bible.json`), under the name, as the Series Bible app shows it. Ask's search finds an entry by any of its names.
- **Help in two sections**, so each question goes to the right person: *Help with NEO* (shortcuts, NEO Pocket, and Hugh Howey's NEO page) and *Help with the Series Bible* (the help and install guide, and where to get the Series Bible app, both at theplotabides.com). **About** says the same: NEO is Hugh Howey's; this edition is Troy Lambert's.
- **A one-time welcome** for someone who doesn't have the Series Bible app yet, saying what the extra tabs need.
- **Update notices for both apps.** Each app updates itself. Each also leaves a small file beside the bridge file saying which version is installed (`installed-neo-series-bible.json` here; `installed-series-bible.json` from Series Bible 1.5.1 on). When this build sees that the Series Bible app's update feed has a newer version than the copy on this computer, it says so once and offers to open that app, which is all it needs to update itself. The Series Bible app does the same for this one. All of this is in `series-bible-companion.js`.
- NEO never writes `series-bible.json`. It reads it when a book opens and on every refresh (window focus, and every 30 seconds), so new summaries appear without reopening the book.

## Its own app, and its own updates

- App id `com.plotdude.neo-seriesbible`, name **NEO Series Bible**, package `neo-series-bible`.
- It updates itself like NEO does, but from this fork's releases at **github.com/authortroy/neo-series-bible**, never from Hugh's, so plain NEO can never replace it.
- It uses NEO's settings folder, so it opens the same library. NEO's single-instance lock then keeps NEO and NEO Series Bible from having the library open at the same time.

### Version numbers

NEO's major.minor, and NEO's patch × 100 + this fork's revision: NEO 1.6.3 → **1.6.300**, a fix of ours → 1.6.301, NEO 1.6.4 → 1.6.400. Every release is newer than the last, so the updater offers each one. `seriesBible.neoVersion` in package.json says which NEO it's built on. `scripts/series-bible-identity.js` sets all of this (name, id, version, where updates come from); run it after any change to package.json.

### Releases

- **New NEO releases arrive by themselves.** `.github/workflows/follow-neo.yml` runs every morning (or press *Run workflow* on the Actions tab). When Hugh has published a newer NEO it merges it, runs NEO's tests and the Series Bible's, then tags and builds the release. If the merge needs a person, or a test fails, nothing is released and it opens an issue (GitHub emails it to you).
- **The Series Bible app keeps working too.** The tests include a check that NEO still stores books the way the Series Bible app reads them (folder per book named by its id, `book.json` with `chapterOrder`/`chapterTitles`, `chapters/<id>.html`, shelves in `library.json`, `libraryDir` in NEO's settings). If a new NEO changes any of that, the merge isn't released and the issue says so: the Series Bible app's NEO reader needs updating first.
- **A change of ours:** `node scripts/series-bible-identity.js --bump`, commit, push to main. `release-on-version.yml` sees the new version, tags it and starts the build (pushing a `v*` tag yourself works too).
- **The build** (`.github/workflows/build.yml`, NEO's own) makes signed, notarized Mac installers plus Windows and Linux ones, attaches them to a draft release, and publishes it when all are there. Only published releases reach the updater.
- **Signing** needs five repository secrets (Settings → Secrets and variables → Actions): `CSC_LINK` (the Developer ID .p12, base64), `CSC_KEY_PASSWORD`, `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID`. Without them the Mac build fails and nothing is published.
- NEO Pocket isn't built here (its workflow only runs by hand).

## The file: `series-bible.json`

The Series Bible app (1.3.0 and later) writes it into the NEO book folder, only when what it says changes.

```json
{
  "format": "plotdude-series-bible",
  "version": 1,
  "updated": "2026-11-06T16:20:00Z",
  "book": { "title": "…", "series": "…" },
  "chapters": { "<NEO chapter id>": { "title": "…", "summary": "…", "updated": "…" } },
  "characters": [{ "name", "role", "description", "physical", "personality", "backstory", "relationships", "firstAppearance", "notes" }],
  "locations": [{ "name", "type", "description", "significance", "firstAppearance", "notes" }],
  "events": [{ "chapter", "title", "description", "characters", "location", "significance", "source" }]
}
```

A file without `"format": "plotdude-series-bible"`, or one that doesn't parse, is ignored.

## Where the code is

Every change is marked **SERIES BIBLE EDITION**.

| File | Change |
|---|---|
| `app/series-bible.js` (new) | The `SERIES BIBLE` section, its own file since NEO 2.0 split the window into `app/`. It loads right after `app/tabs.js` (`scripts/app-files.js`, `index.html`, `pocket/www/index.html`) |
| `app/*.js` | Small hooks, each marked: `bible` and the tab names in `core.js`; `openBook` in `editor.js`; the tab keys in `typing-rules.js`; `switchTab` and `renderOutline` in `tabs.js`; `renderBoard`, `chapterCard` and `sideCardsUpdate` in `cards.js`; `refreshFromDisk` and `backToShelf` in `saving.js`; `searchRoots` in `find.js`; About in `print.js`; the tab row's arrow keys in `startup.js` |
| `scripts/app-files.js` | `series-bible` in the window's load order |
| `index.html`, `pocket/www/index.html` | Three hidden tabs and `#bible-list` |
| `styles.css` | One block at the end |
| `main.js` | Updates and the release link from `authortroy/neo-series-bible`; NEO's settings folder; the Help menu's two sections; starts `series-bible-companion.js` |
| `series-bible-companion.js` (new) | The companion app: installed files, both apps' update notices, the welcome note, the Help links |
| `preload.js` | `seriesBibleLink` (a link by name, for About) |
| `README.md`, `.gitattributes` | This fork's own README, kept ours on merge |
| `package.json` | Set by `scripts/series-bible-identity.js` |
| `.github/workflows/` | `follow-neo.yml` (new), `build.yml` (publishes), `pocket.yml` (by hand only) |
| `.github/workflows/series-bible-tests.yml` (new) | Runs `test:series-bible` on a Mac for every pull request and push to main (NEO's own `tests.yml` runs NEO's suites) |
| `scripts/series-bible.e2e.js` | End-to-end tests (`npm run test:series-bible`; `NEO_SHOT=dir` saves screenshots) |
| `scripts/series-bible-companion.test.js` | The companion module's tests (run by `npm test`) |

## Merging NEO by hand (when the daily job asks for a hand)

```
git remote add upstream https://github.com/hughhowey/neo.git   # once, if it isn't there
git fetch upstream --tags
git config merge.ours.driver true        # once: README.md stays this fork's (.gitattributes)
git merge v1.6.4                       # the NEO release named in the issue
# fix the conflicts; for package.json and package-lock.json just take NEO's:
git checkout --theirs package.json package-lock.json
node scripts/series-bible-identity.js --neo 1.6.4
npm install && npm test && npm run test:series-bible
git commit -am "Merge NEO v1.6.4" && git tag v1.6.400 && git push origin main v1.6.400
```

Conflicts will be in the hooks listed above; `app/series-bible.js` and the CSS block are self-contained. If NEO adds a file to `app/`, keep `series-bible` right after `tabs` in `scripts/app-files.js` and both pages.

NEO 2.0.0 (merged by hand, Nov 2026) split `app.js` into `app/*.js`; the Series Bible section moved to `app/series-bible.js` and each hook went to the file that now holds its function.

## Running and building

- Try it: `npm install && npm start`
- Signed, notarized Macs build: `./build-series-bible-mac.sh` (uses `~/.series-bible-signing`, same as the Series Bible app). For your own Macs only: `./build-series-bible-mac.sh --unsigned`.
