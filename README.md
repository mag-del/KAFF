# KAFF AI Team Builder

This is a drop-in frontend module for KAFF.

## Files

- `index.html` — AI Team Builder interface
- `style.css` — responsive design
- `app.js` — create/delete/export AI employees and save them in browser storage
- `README.md` — instructions

## What it does

Each AI employee has six configuration layers:

1. Context
2. Memory
3. Skills
4. Tools
5. Schedule
6. Guardrails

The current version is frontend-only. It stores AI employee definitions in the browser using localStorage and can export each employee as JSON.

## Upload to KAFF

If your KAFF project already has an `index.html`, `style.css`, and `app.js`, do not blindly replace the whole project. First back up your existing files. You can copy the interface and JavaScript into your existing KAFF app.

For a real AI backend, connect the exported configuration to your chosen AI API/server. Do not put private API keys directly in `app.js`.
