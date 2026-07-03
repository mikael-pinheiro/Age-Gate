---
name: Static HTML landing pages in react-vite artifacts
description: How to handle a request to add a small feature (e.g. age gate) to a user-supplied fully-formed static HTML landing page inside a react-vite scaffold.
---

When the user attaches a complete, already-designed static HTML page (inline `<style>` + `<script>`, no componentization needed) and asks only for a small addition (e.g. an 18+ age verification gate) rather than a rebuild:

- Skip the design subagent entirely — the content and layout are already fully specified by the user, so there's nothing for the subagent to invent. This is a deliberate exception to the react-vite skill's "always use the design subagent for first build" rule.
- Create the artifact via the normal `react-vite` scaffold, then replace `index.html` wholesale with the original page's markup plus the new feature, and delete the scaffold's `src/` directory (the page never references `/src/main.tsx`).
- Verify `tsconfig.json`'s `include: ["src/**/*"]` still typechecks cleanly with no `src/` present (it does — `tsc --noEmit` finds zero inputs and exits 0, no error).
- Preserve all original tracking scripts (pixels, Utmify, etc.) verbatim; sandbox network errors for external tracking domains (`ERR_NAME_NOT_RESOLVED`) during preview are expected dev-sandbox noise, not a real bug.

**Why:** Building a full React component tree for a one-off static marketing page the user already designed is wasted work and risks introducing content drift from the source HTML.
