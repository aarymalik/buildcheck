# Troubleshooting

## GHL/LeadConnector preview links return 403 with WebFetch

**Symptom:** Fetching
`https://sites.leadconnectorhq.com/preview/<id>?notrack=true` with WebFetch returns
`HTTP 403 Forbidden` with no page content.

**Cause:** Preview links need a real browser and, often, the user's logged-in builder
session. WebFetch sends a bare HTTP request with no JavaScript and no cookies.

**Fix:**
1. Add the Playwright MCP server (local scope):
   `claude mcp add playwright -- npx @playwright/mcp@latest`
   - In the VS Code extension, `claude` is not on the shell PATH. Use the bundled binary:
     `~/.vscode/extensions/anthropic.claude-code-<version>-darwin-arm64/resources/native-binary/claude`
2. Install a browser: `npx playwright install chromium`
3. Restart Claude Code (reload the VS Code window) so the `browser_*` tools load.
4. Open the link in the Playwright browser. If a login page appears, log in there once.
   The persistent profile keeps the session.
5. If it still fails, follow the fallbacks in CLAUDE.md → "Browser & preview links".

## GHL quirks found during a page QA (2026-12-10)

**Checkbox stays blue after `accent-color`.** GHL draws its own checkbox
(`appearance:none`) and sets the checked colour with `background` in a nested `&:checked`
rule. Fix: set `background-color` and `border-color` on `#hl_main_popup-… #_builder-form
input[type=checkbox]:checked`. If the box is resized, also reposition the tick
(`::after`), because GHL places it for its own box size.

**Email field keeps a 35px left padding.** GHL sets `padding-left:35px !important` inline
for the envelope icon, and CSS can't beat that. Don't hide the icon (it leaves a gap), and
don't use a negative `text-indent` (it clips the typed text).

**Arrow → looks different from the mockup.** Montserrat has no → glyph, so the browser
uses a fallback font: the system font in the mockup, Lucida Grande in GHL. Fix: give those
elements the mockup's stack, `Montserrat,-apple-system,system-ui,sans-serif`.

**Popups load lazily.** Only some `hl_main_popup-…` elements are in the DOM at load; the
others appear when their button is clicked. Click the button before reading popup IDs.

**Plan buttons are `<button>`, link buttons are `<a>`.** Target GHL's `#button-…_btn`
ID, which covers both, instead of `#button-… a`.

**A checkbox click doesn't register during testing.** GHL's "Submission in progress —
Start over / Continue" dialog (saved progress from earlier test typing) covers the form.
Click "Start over" first. Avoid typing into live forms during checks.

**Reading a style right after a change gives the old value.** Transitions (e.g. `.15s`)
mean computed styles change gradually; wait about 400ms before reading.

**"Page won't scroll" only in the user's normal browser.** It works in incognito, so the
cause is an extension or saved site data, not the page.
