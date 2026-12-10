# CLAUDE.md

## Project

QA workflow using the /compare command in .claude/commands/compare.md to compare HTML mockups with builder previews.

- Put mockup HTML files in `mockups/`.
- Comparison results are saved under `qa/<page-name>/round-<n>/` (screenshots and `report.md`).
- Log non-obvious decisions in `docs/DECISIONS.md` (date, decision, why) and problems with
  their fixes in `docs/TROUBLESHOOTING.md`.

## Browser & preview links

- Never use WebFetch for builder preview or live page URLs from any builder
  (GHL/LeadConnector, ClickFunnels, HubSpot, Unbounce, Kajabi, Elementor, Webflow, Wix,
  Squarespace, Shopify, Framer, etc.). Always open them in the Playwright browser
  (Playwright MCP server `playwright`).
- Use a persistent browser profile so the user's logins are kept between sessions
  (Playwright MCP's default; never run it with `--isolated`).
- If a login page, captcha, or "access denied" page appears, stop and ask the user to
  log in or solve it in the open browser window, then continue once they confirm.
- Before taking screenshots or reading styles:
  1. Wait for the page to fully load.
  2. Wait for fonts to finish loading (`document.fonts.ready`).
  3. Scroll to the bottom slowly to trigger lazy-loaded images.
  4. Scroll back to the top.
  5. Close any popups or cookie banners.
- Capture at these widths unless the user says otherwise: desktop 1440, tablet 1024,
  mobile 390.
- If the preview still won't load, suggest in this order:
  a. Connect to the user's logged-in Chrome via Chrome DevTools MCP.
  b. The user publishes to a hidden test URL with indexing off.
  c. The user saves the page as "Webpage, Complete" and Claude opens the local file.
