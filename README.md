# Accessible Task Builder v12

A static, single-page app for building accessible assessment task sheets — ready for GitHub Pages.
It runs entirely in the browser: no sign-in, no school network and no server. Tasks are kept in this browser's local storage.

## New in v12 (brought across from the version inside Dashi)
- Faculty organiser with a tab for each faculty; subjects and units grouped under each tab; published tasks highlighted green, with a show/hide toggle.
- "Your task is to…" (one sentence: what the task is) is now required; tasks missing it are flagged with a red ! until it's filled in.
- Editor: full width (the side menu is hidden while editing or viewing), a Back button, and a compact one-line title and step bar that fits any screen.
- The text-formatting bar pops up just above the box you're typing in and stays on screen as you scroll.
- An Edit button when viewing a task.
- Mark as published / Mark as draft in the editor.
- Imported conditions no longer carry stray "|" table separators into Word and PDF exports.
- QCAA standard elaborations picker (standards-bank.js).
- Everything from v11: centred reader screens, automatic reader pagination, keyboard navigation, tier-specific content (Standard / Guided / Extension), rich text, Word and fillable PDF exports.

## Publishing
Upload `index.html`, `standards-bank.js` and `.nojekyll` to the root of the GitHub Pages repository (replacing `index.html`), then commit.
Review it on a test branch or a private repository before making it public.

## Important
Data is stored locally in each browser, not shared. Use **Export ZIP** to back up tasks before upgrading or clearing browser data.
No school data, student records or school settings are included; the school name and logo are set in School settings.
