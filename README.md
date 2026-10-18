# Andrew's Apps

A single-page dashboard of personal projects. Each card links to the
project's live GitHub Pages site when it has one, otherwise its GitHub repo.

Open `index.html` directly, or host it with GitHub Pages.

To add a project, edit the `APPS` array in `index.html`.

## Planner

`planner/` is a shared kanban board (installable PWA) for Andrew and Rachel.
It uses the existing Supabase project (tables prefixed `pl_`) and the
`planner-push` edge function for notifications. Config lives in
`planner/config.js`. Bump `VERSION` in `planner/sw.js` when the shell files change.
