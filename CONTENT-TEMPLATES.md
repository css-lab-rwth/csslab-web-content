# CSS Lab website – content templates

How to add or update content. Every entry lives as JSON in the content
repository **`css-lab-rwth/csslab-web-content`** (in this project at
`src/assets/csslab-web-content/data/`). The pages read it from GitHub at
runtime, so a pushed content change shows on the live site without a new
build of the website.

**Reference:** for every type below, the file named under *Reference* is a
real, complete entry to copy from.

**General rules**

- One JSON array per file; add a new entry as a new `{ … }` object. Order
  in the file does not matter – lists are shown **newest first** by date
  (`src/utils/recentFirst.js`).
- Dates: `startDate` / `endDate` as `YYYY-MM-DD` (used for sorting and for
  "upcoming vs past"); `date` is the human text shown on the page
  ("16. Dec. 2025, 9:30 a.m.", "February 2026").
- Leave an optional field as `""` rather than deleting it.
- People are referred to by their **`ref`**: lower-case surname, the same as
  their file name (`wenz` → `employees/wenz.json`).
- Do not put HTML in fields, except `program` (events) and
  `publicationInfo` (projects), which are rendered as HTML.
- Check before pushing: the file must still be valid JSON (any JSON
  validator, or VS Code shows errors).

**Preview locally before pushing:** the dev server normally loads content
from GitHub. A git-ignored `.env.development.local` containing
`VUE_APP_LOCAL_CONTENT=true` makes it use the local files instead; restart
`npm run serve` after creating it.

---

## 1. Team member (profile)

**File:** `data/employees/<ref>.json` + portrait image in the same folder
**Shown on:** Team overview, Student Assistants or Alumni (by `status`),
profile page `/team/<ref>`
**Reference:** `employees/wenz.json` (full), `employees/rohde.json` (PhD)

```json
{
  "name": "Daniel Wenz",
  "ref": "wenz",
  "title": "Dr. phil.",
  "status": "Post-Doc",
  "field": "Philosophy of Mathematics and Logic",
  "email": "daniel.wenz@humtec.rwth-aachen.de",
  "tel": "+49 241 8025508",
  "img": "wenz.jpg",
  "pictureBy": "",
  "link_text": "ORCID",
  "link": "https://orcid.org/…",
  "researchInterests": "…",
  "cv": "Plain text biography …",
  "projects": [ { "name": "…", "description": "…" } ],
  "seminars": [ { "term": "WS 2024/25", "type": "Seminar", "name": "…", "in": "…", "description": "" } ],
  "publications": {
    "books": [], "reviewed": [], "contributions": [], "reviews": [],
    "reports": [], "popularJournals": [], "misc": [], "dissertation": []
  }
}
```

- `title` is shown after the name ("Daniel Wenz, Dr. phil."; "Gudrun Rohde, M.A.").
- `status` decides the page and the order: `Head of Chair`, `Post-Doc`,
  `PhD candidate`, `Student Assistant`, `alumni research assistant`,
  `alumni student assistant`, `alumni guest professor`.
- A publication entry: see §6.

**Not yet automatic (needs a code change, see "Hardcoded" below):** a new
person must also be added to the list in `TeamOverviewPage.vue` (or the
Student Assistants / Alumni page), to `store.js`, to the Team menu in
`App.vue`, and – if they give talks – to the speaker list in `TalksPage.vue`.

## 2. Lab event (workshop, conference, guest lecture)

**File:** `data/events/events.json` · **Shown on:** Lab Events, Events
overview ("upcoming"), Home "Events & Talks" cards
**Reference:** first entry of `events/events.json`

```json
{
  "name": "Reasoning in the Age of AI: Philosophical Perspectives",
  "date": "16. Dec. 2025, 9:30 a.m.",
  "startDate": "2025-12-16",
  "endDate": "2025-12-17",
  "type": "Workshop",
  "organizedBy": "Markus Pantsar, Daniel Wenz, Dawid Kasprowicz",
  "location": "Käte Hamburger Kolleg \"Cultures of Research\", Theaterstrasse 75, Aachen",
  "description": "",
  "program": "",
  "url": "",
  "links": [ { "name": "Programme (PDF)", "href": "https://…" } ],
  "done": ""
}
```

`endDate` decides upcoming vs past: an event counts as upcoming until its
end date arrives.

## 3. Talk

**File:** `data/events/talks.json` · **Shown on:** Talks and Panels (one
table per speaker), Events overview ("upcoming")
**Reference:** first entry of `events/talks.json`

```json
{
  "name": "Title of the talk",
  "by": "pantsar",
  "date": "7 April 2025",
  "startDate": "2025-04-07",
  "endDate": "2025-04-07",
  "type": "Workshop on Theorem Proving and Machine Learning",
  "in": "",
  "institution": "Heriot-Watt University, Edinburgh"
}
```

`by` is the speaker's `ref`; a talk given by two people is
`"kasprowicz, schuettler"` and then appears under both.

## 4. Panel

**File:** `data/events/panels.json` · **Shown on:** Talks and Panels
**Reference:** any entry of `events/panels.json`

```json
{
  "name": "Panel title",
  "organizedBy": "Frank Piller (Aachen), Gabriele Gramelsberger (Aachen)",
  "date": "20 June 2019",
  "startDate": "2019-06-20",
  "endDate": "2019-06-20",
  "type": "",
  "in": "R&D Management Conference 2019",
  "institution": "Ecole Polytechnique Paris"
}
```

## 5. Colloquium, workshop or external lecture (by term)

**File:** `data/colloquiaEvents.json` · **Shown on:** CSS Colloquium
(Teaching) for `colloquium` and `external`, CSS Workshops (Events) for
`workshop`
**Reference:** the Winter Term 2025/2026 entries at the top of the file

```json
{
  "date": "January 2026",
  "name": "Colloquium of Philosophy of Computational Sciences",
  "semester": "W26",
  "type": "colloquium"
}
```

- `semester`: `W26` = Winter Term 2025/2026, `S25` = Summer Term 2025.
- `type`: `colloquium`, `workshop` or `external`.
- `date` as "Month Year" (the page splits it into month and year at the
  first space – "12 December 2025" would break).
- Two sessions in one month are two entries with the same text; that is
  correct, not a duplicate.

**Not yet automatic:** a **new term** needs a new block in
`ColloquiaPage.vue` (see "Hardcoded").

## 6. Publication (in a profile)

**File:** inside `employees/<ref>.json` → `publications` → group
(`books`, `reviewed`, `contributions`, `reviews`, `reports`,
`popularJournals`, `misc`, `dissertation`)
**Shown on:** the person's profile and the Publications page
**Reference:** `employees/gramelsberger.json`

```json
{
  "authors": "Wenz, Daniel",
  "year": "2024",
  "name": "Title of the article",
  "in_author": "",
  "in": "Journal or book title",
  "volume": "12",
  "pages": "1–20",
  "city": "",
  "publisher": "",
  "doi": "10.1000/xyz123",
  "url": "",
  "in_print": ""
}
```

`doi` may be the bare id; the site builds the `https://doi.org/` link.

## 7. Special issue / book series

**Files:** `data/publications/specials.json`, `data/publications/bookseries.json`
**Reference:** first entry of each file. Same fields as §6 plus `issue`.

## 8. Course (Philosophy teaching)

**File:** `data/teachingEvents.json` · **Shown on:** Teaching › Philosophy
**Reference:** first entry of the file

```json
{
  "name": "Course title",
  "heldBy": "Wulf Kellerwessel",
  "description": "",
  "type": "Seminar",
  "semesterTags": "S25"
}
```

`type`: Seminar, Lecture, Colloquium, Lektürekurs, Übung, Ringvorlesung …
**Not yet automatic:** a new term needs a block in `PhilosophyPage.vue`.

## 9. Funded project

**File:** `data/projects/external.json` (funded) or `internal.json` (PhD)
**Shown on:** Funded Research Projects, Research overview (current ones)
**Reference:** first entry of `projects/external.json`

```json
{
  "title": "Edition of Scientific Software",
  "description": "…",
  "collaborators": "…",
  "principalInvestigators": "",
  "fundedBy": "Union of the German Academies of Sciences and Humanities",
  "startYear": "2026",
  "endYear": "2041",
  "link": "https://…",
  "publicationInfo": "",
  "images": [ { "src": "https://…/logo.svg", "alt": "Funder", "href": "https://funder.example" } ]
}
```

A project shows on the Research overview while `endYear` ≥ the current year.
Logos: link a stable file; for broken remote logos the site keeps local
copies in `public/images/logos/` (map in `ProjectPage.vue`).

## 10. Downloads (GICAT)

**File:** `data/downloads.json` · **Shown on:** Tools › Downloads

```json
"platforms": [
  { "name": "Windows (x86_64)", "file": "/downloads/GICAT-Setup-1.1.1.exe", "ext": "EXE" }
]
```

Installer files go in the website's `public/downloads/`. An empty list
(`[]`) hides the download cards.

---

## Hardcoded in the website code (cannot be changed from the content repo)

| What | Where | Effect when content changes |
|---|---|---|
| Team menu names and titles | `src/App.vue` (Team dropdown) | New person or new title: edit the menu by hand |
| List of team members | `TeamOverviewPage.vue`, `StudentAssistantsPage.vue`, `AlumniPage.vue`, `PublicationsPage.vue`, `store.js`, `EventsOverviewPage.vue` | A new `employees/*.json` (and its publications) is not shown until added here |
| Speakers on Talks page | `TalksPage.vue` (`speakers`) | A new speaker's talks are not shown until added |
| Colloquium terms | `ColloquiaPage.vue` (one block per term, `W26` … `S18`) | A new term (e.g. `S26`) is not shown until a block is added |
| Philosophy terms | `PhilosophyPage.vue` (`W25` … `W17`) | Same for courses of a new term |
| GICAT guide text | `src/views/Tools/GicatPage.vue` | Text is in the code, not in content |
| Banner lines, footer links | `Banner.vue`, `Footer.vue` | Edit in code |
| Empty-state lines on Events overview | `EventsOverviewPage.vue` | Edit in code |
| Local copies of broken project logos | `ProjectPage.vue` (`LOCAL_LOGOS`) | Remove an entry once the content links a working logo |

The largest gains for future updates would be: reading the team list from
the employee files instead of listing them (Team, menu, speakers), and
generating the term blocks from the `semester` / `semesterTags` values.
