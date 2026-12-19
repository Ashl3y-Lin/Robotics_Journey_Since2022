# How to update this site (WRO 2027 and every year after)

**For Ashley:** next season, open a new chat with Claude, attach this repo (or the zip of it) plus your new photos, PDFs, robot files, video links and notes, and say something like *"Add WRO 2027 to my robotics website. Follow UPDATING.md."* Claude does the rest and gives you back the updated files to upload.

**For Claude:** everything below is how this site works and how Ashley wants it. Read it before editing.

---

## 1. How the site is built

- One page: `index.html`. No build step, no framework. GitHub Pages serves the repo root.
- All content lives in the `EVENTS` array near the top of the `<script>` (comment: `CONTENT: edit everything here`). The timeline, cards and detail pages are rendered from it.
- `EVENTS` is in chronological order, oldest first. Add new events **at the end** (before the closing `];`).
- Routing uses the URL hash: `#wro-2027` opens an event; `#wro-2025~1` opens stage 1 of an event with `stages`.
- Folders:
  - `img/<event-folder>/…` photos (e.g. `img/wro2027/`, `img/wro2027n/`, `img/camp2027/`)
  - `img/<event-folder>/robots/…` robot pictures for team cards
  - `files/<event-folder>/…` PDFs (lesson plans, schedules, books)
  - `files/downloads/…` robot programs and 3D models (zips), big PDFs, spreadsheets
- Style: navy + cream "observatory" theme, yellow (#f6e84a) for scores and the Coach badge. Header "AVOCADO · Robotics". Don't restyle; reuse the existing parts.

## 2. Adding a new event

Copy the shape of a similar past event and change the values. Kinds: `wro`, `tiger` (TigerBot), `camp`, `mile` (milestone).

```js
{coachHL:1,                       // shows the yellow ★ Coach badge (use for every event since Ashley became coach)
 id:"wro-2027", kind:"wro", year:"2027",
 title:"Regional WRO 2027",
 cover:"img/wro2027/cover.jpg",   // pick a photo where no face is covered or cut off
 result:"1st place",              // short, shows on the timeline card
 summary:"One or two sentences for the timeline card.",
 overview:["Paragraph 1", "Paragraph 2"],
 strategies:["…"], lessons:["…"],
 reflection:["Paragraph 1", "Paragraph 2"],   // or one string
 scores:[ … see section 4 … ],
 teams:[ … see section 5 … ],
 videos:[{label:"Robot run", kicker:"Competition day", url:"https://youtu.be/ID", poster:"img/wro2027/frame.jpg"}],
 photos:[{src:"img/wro2027/podium.jpg", cap:"Caption"}],
 dls:[{group:"Materials"},{ext:".pdf",label:"Schedule",note:"What it is",url:"files/wro2027/Schedule.pdf",name:"Schedule.pdf"}],
 links:[], hide:[]
}
```

- Text starting with `?` shows as a writing prompt ("?What did you learn?"). Replace prompts as soon as Ashley gives the text.
- `agenda:{src, cap}` shows a competition-day schedule picture at the end of the Overview.
- `rerank:[{t:"Team",a:1,b:3,f:1}]` shows a before/after podium change (used for National 2026).
- `scoreLink:"https://…"` adds an "Official results ↗" link to the scoreboard.
- Multi-stage seasons (Regional → National → International in one season) can use `stages:[{ "id": "regional", "name": …, "photos": [], "videos": [], "scores": [], "teams": [], "overview": [], "strategies": [], "lessons": [], "reflection": …, "agenda": …, "dls": [] }, …]` like `wro-2025`. Separate events (like `wro-2026` and `wro-2026-national`) are also fine and simpler.

## 3. Ashley's rules (always follow)

1. **Hide sections that have no content.** Put the section name in `hide` (e.g. `hide:["Videos","Downloads"]`). Never leave an empty section showing.
2. **No duplicate photos.** Before adding a photo, compare it with the photos already on that event (same moment, same shot, or a BeReal front/back swap counts as a duplicate). Tell her which ones were skipped.
3. **Even galleries and rows, no empty spaces.** The gallery stretches the last row automatically; scoreboards with 5 cards use one row. Check with a screenshot.
4. **Never cover or cut faces** with logos, badges, covers or crops. Use `pos` on videos (e.g. `"pos":"center 20%"`) to move the visible part.
5. **She is a visual person:** prefer scoreboards, photos, bars and badges over long text.
6. **Keep her voice:** clean up spelling and grammar, but keep her meaning and her wording. Write in first person ("Yuslly and I…"). Don't invent facts; if something is unclear (a date, a place, a score), ask.
7. **Coach badge:** set `coachHL:1` on every event where she coached.
8. Captions are short and say what happens in the photo; credit posts ("(WRO Nicaragua post)").
9. Sideways phone photos and BeReal screenshots: crop to the photo, rotate the main picture upright, and put the selfie back upright in the corner.

## 4. Scoreboard (`scores`)

Big yellow numbers under the hero. Ashley wants scores to be **very noticeable**; for WRO she has asked for the **podium / top places** (top 5 when available).

```js
scores:[
 {who:"Avocabros", mine:1, place:"1st of 40", pts:115, max:255, runs:[40,20,115,0,0], note:"Bronze medal · time 105 s"},
 {who:"Other School · Team", place:"2nd", pts:110},
 {who:"Some Team", unit:"%", pts:60, place:"1st"},   // percentage scores
 {who:"Team", mine:1, big:"1st"}                       // place only, when there are no points
]
```

- `mine:1` = an ANS / Ashley team (gold outline). The first `mine` team with points also shows a "★ score" tag on the timeline.
- `runs` = scores per round → small bar chart (5 runs are labelled Day 1 / Day 2).
- `max` = maximum points → fill bar. The 2026 Elementary challenge "Robot Rockstars" was 255 max; look up the 2027 maximum.
- Team cards can show a badge too: add `score:95` to the team object.

## 5. Robot team cards (`teams`)

```js
{name:"Avocabros", alias:"Avocado Jr.", coach:"Ashley", mine:true, result:"1st place", score:95,
 img:"img/wro2027/robots/avocabros.jpg", photo:1,
 files:{llsp:{url:"files/downloads/Avocabros-2027-SPIKE-program.zip", name:"Avocabros-2027-SPIKE-program.zip"},
        io:{url:"files/downloads/Avocabros-2027-Studio-model.zip", name:"Avocabros-2027-Studio-model.zip"},
        pdf:{url:"files/downloads/Avocabros-2027-Robot-Design.pdf", name:"Avocabros-2027-Robot-Design.pdf"}}}
```

- `.llsp3` (SPIKE) and `.io` (Studio) files are **zipped** before adding (one file per zip).
- Big PDFs (over ~15 MB) can be shrunk with Ghostscript before adding.
- Name files `Team-Year-What.ext`.
- Robot pictures: clean, centered; remove the background if it is messy.

## 6. Photos and videos

- Save photos as JPG, max 1600 px wide, quality ~85. Put them in the event's `img/` folder.
- YouTube videos: `url` is the youtu.be link. The cover (`poster`) should be **a frame from the video** (Ashley asks for this); if no frame was sent, use the best matching site photo and tell her she can send a screenshot.
- If a link is repeated, ignore the repeat.

## 7. Before handing it back

1. Open the page in a browser (local server) and check the new event, its stage pages and the home timeline: no script errors, nothing empty, galleries even, faces visible.
2. Check every `img/` and `files/` path in `index.html` exists.
3. Remember GitHub limits: no file over 100 MB (keep files under 25 MB if she uploads in the browser); the browser upload takes 100 files at a time, so a full re-upload should use GitHub Desktop.
4. Give Ashley the changed files (or the whole folder zipped) and list what changed, plus anything still missing (scores, places, files, video covers).

## 8. Still open from 2026 (ask her when updating)

- WRO 2022 top 5 scoreboard (needs the official results).
- Scores for TigerBot 2024 (and runner-up), TigerBot 2025, her students at TigerBot 2026, and point scores for Regional WRO 2026.
- Places for Spikey and Farewell Christopher at Regional WRO 2026; missing robot files for StickmanWorks, Flaming Pickles and Farewell Christopher.
- Most video covers still use site photos instead of video frames.
- Whether the 2025 "Regional Managua" schedule (Aug 9, 2025) belongs on National or Regional 2025.
