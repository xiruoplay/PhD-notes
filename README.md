# PhD-notes: supervision talk notes

Talk notes for each supervision meeting, one page per session, published with GitHub Pages.

## Layout

```
index.html                 list of all sessions (the home page)
notes/2026-12-03/index.html  notes for one session
notes/2026-12-17/slides/   slide deck for that session (photos in img/)
notes/_template.html       blank page to copy for a new session
```

## Adding a new session

1. Copy `notes/_template.html` to `notes/YYYY-MM-DD/index.html`.
2. Fill in `DATA` near the bottom of the file: each line is `["English", "中文"]`.
   For an opening section before the papers, add `intro: { h: ["Opening", "开场"], lines: [...] }`.
   For extra sections before the papers or after "Overall" (same layout as a paper),
   add `before: [ {...} ]` or `after: [ {...} ]`;
   `extH` / `askH` rename the two dropdowns.
   If the session has a slide deck in `slides/`, add `slides: "slides/"` to show a ▶ Slides link.
3. Add a link at the top of the list in `index.html`.
4. Commit and push. The site updates in a minute or two.

## Edits made on the page

Clicking a line to edit it, or highlighting text, saves the change only in that browser.
To keep the edits in the repository, use **Download copy**, then replace the session's
`index.html` with the downloaded file and commit it.

## Slides

Open a session's `slides/` page to present it. Keys: ← → to move, **F** full screen,
**N** speaker notes (English + 中文) at the bottom, **P** a separate presenter window
that stays in sync, so you can share only the slides window and read the notes in the other.
Click a photo to see it full size. Printing the page (to PDF) gives one slide per page.
