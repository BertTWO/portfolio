# Adding a project

Add a project object to `projects.json`. The page displays entries in the same order as the file.

- `title`: project name shown on the page.
- `kind`: short type such as `Website` or `Mobile app`.
- `description`: one sentence explaining what it is.
- `date`: year (`2025`), month (`2025-06`) or full day (`2025-06-15`); use `null` if unknown.
- `technologies`: array of technology names, or `[]` if you do not want to list them.
- `featured`: `true` shows the Featured label.
- `device`: `laptop` or `phone` selects the sketch frame.
- `media`: path to a preview in `public/`, or `null` for a blank sketch screen.
- `url`: live project URL, or `null` to omit the link.

Copy one of the existing entries as a starting point. Keep dates in `YYYY`, `YYYY-MM` or `YYYY-MM-DD` format.

## Side projects

`side-projects.json` feeds the "Side projects" column. Each card links to `url`.

- `image`: path to a screenshot in `public/` (for example `/audiograbber.png`), or `null` for a sketched placeholder.
- The other fields work like the ones above.

Every project with a `url` is clickable; the whole card is the link.
