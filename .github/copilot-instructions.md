# Copilot / AI Agent Instructions for Portfolio Site

Summary
- Small static portfolio site (single-page HTML + CSS + assets). Primary files: `index.html`, `style.css`, `bage.css`, `queries.css`, and `images/`.
- No build/test scripts, no backend. Expect local edits + manual preview in browser.

Quick goals for AI Agents ✅
- Keep changes minimal and self-contained. Prefer small PRs with a clear visual or accessibility improvement.
- Do not add back-end services or deploy scripts unless explicitly requested.

Project architecture (big picture) 🔧
- index.html: single-page layout with main sections (nav, home, skill, projects, contact).
- CSS split across three files (order matters):
  - `style.css` — main layout, components, utilities.
  - `bage.css` — animations (keyframes) and entrance animations used by the site.
  - `queries.css` — media queries / responsive rules (currently sparse/commented).
- `images/` holds icons, gifs, videos used inline (videos are embedded using <video> tags).

Patterns & conventions to follow ✨
- Styles use CSS custom properties (e.g. `--main-color`, `--text-color`) in `:root` — prefer these for color adjustments.
- Animations are defined in `bage.css` and applied through classes in `style.css` (avoid moving animation definitions without updating both files).
- Project cards use a CSS variable `--progress` set on the element (example: <circle style="--progress: 75">) — change progress by updating that inline style or template value.
- Keep file order when adding or changing styles: `style.css` → `bage.css` → `queries.css` so animations and responsive rules apply correctly.

Notable implementation details / pitfalls ⚠️
- Contact form in `index.html` is static (no `action` attribute). Do not assume a mail server exists — if adding form handling, propose an integration and get approval first.
- Videos are embedded and set to `autoplay loop muted playsinline` — check accessibility and mobile behavior before changing autoplay.
- Some visible copy/typos exist (e.g., "Veiw" vs "View", possible email placeholder). Flag copy changes as suggestions rather than directly editing if you’re not sure.

Local dev & preview workflow 🧭
- No npm scripts or toolchain present. Recommended lightweight options:
  - Open `index.html` directly in your browser for quick checks.
  - For a local static server (if needed): run `npx http-server` or use VS Code Live Server extension.

When making changes (PR guidance) 📋
- Small, focused PRs: one visual or functional change per PR.
- Include before/after screenshots for CSS/visual changes.
- Add brief notes in the PR describing where changes are and why (link to specific elements in `index.html` and corresponding CSS).
- Respect the existing structure: prefer CSS edits over major HTML rewrites unless they simplify markup.

Files to reference for examples
- `index.html` — examples of: project card structure, `--progress` usage, video embedding, contact form.
- `style.css` — layout & component classes (nav, project grid, skill cards).
- `bage.css` — keyframe and animation sequences applied site-wide.

If you are uncertain
- Ask the repo owner for clarification before changing copy, adding a backend, or refactoring big layout decisions.

Feedback request
- Please review and tell me any additional patterns or workflows you want highlighted (build, CI, deployment, or accessibility checks) and I'll update this file.
