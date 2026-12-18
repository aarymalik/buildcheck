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

**Setting `checked = true` on a GHL form checkbox isn't submitted.** GHL forms keep their
own state, so set the box with a real `.click()` instead. To pre-tick a box in a popup,
use a MutationObserver: the popup form is added late. Tick each box only once, so a
visitor who unticks it isn't overridden. Target it by popup ID plus the field's `name`
(the custom field ID). Same-plan buttons can share one popup.

**Testing a form submit without creating a contact.** Route all POST requests in Playwright
and abort them. The aborted request to `backend.leadconnectorhq.com/forms/submit` still
shows the JSON payload, so you can confirm which values would be sent.

## GHL quirks found during a page QA (2026-12-14)

**Phone picker changes the input's class.** Turning on the country picker swaps the phone
field's `.form-control` for `.countryphone` and wraps it in `.iti`, so form CSS stops applying
to it. Add `.countryphone` next to `.form-control` in the selectors, set `.iti{width:100%}`,
and give the input enough left padding for the flag (about 58px). On mobile the country list
(`.iti__country-list`) can be clipped by the card; open it upwards and give it a width in
`vw`, because `100%` resolves to the 56px flag container.

**Asterisks in required placeholders.** GHL adds "*" to the placeholder of every required
field, with no setting to turn it off. Remove it with a small footer script that strips the
trailing "*" and re-runs on placeholder changes (MutationObserver), because GHL resets it.

**Custom width on a column's inner wrapper is ignored.** GHL sets
`.c-column > .inner{width:100% !important}`. To change it (e.g. `max-content` for a
marquee row), use the column ID with `!important`: `#col-… > .inner{width:max-content !important}`.
A marquee whose row is 100% wide runs far slower than intended, because the animation
distance is a percentage of that width.

**Popup can't be centred with `inset:0; margin:auto`.** GHL's `#hl_main_popup-….popup-body`
rule sets `left:50%`, `transform:translate(-50%,0)` and `bottom:auto` with `!important`.
Use `body #hl_main_popup-….popup-body` with a calculated `top`/`left`, `transform:none` and
`margin:0`. Removing the transform also matters because a transformed parent turns
`position:fixed` children (e.g. a restyled close button) into ones fixed to the popup.

**Closed popups stay in the DOM.** Closing only hides the overlay (`display:none`), so an
embedded video keeps playing. With Vimeo, send postMessage `play` when the popup becomes
visible and `pause` when it hides (watch its size with a MutationObserver). This works
without `api=1` in the embed URL. Remove `loading="lazy"` from the iframe so the player is
ready on first open. Overlay click and Escape don't close GHL popups; only the × does.

**Scroll links add `#row-…` to the URL.** Anchor links and buttons that scroll to an
element leave its ID in the address bar. Remove it with `history.replaceState` after the
click (and on `hashchange`); scroll positions are unaffected.
Ready-made script: `snippets/ghl-clean-url.html`.

**Focus a form after a scroll link.** Focusing immediately interrupts the smooth scroll.
Wait until `scrollY` stops changing, then call `focus({preventScroll:true})` on the first
field. On phones this opens the keyboard.

## GHL quirks found during a page QA (2026-12-14, sales page)

**Countdown timer is three stacked boxes with labels.** The minute timer renders
`.time-grid-3 > .timer-box > .count + .label` as a grid. For compact inline boxes ("00h 46m 31s"):
make `.time-grid-3` flex, hide `.label`, and add the unit with `.timer-box:nth-of-type(n) .count::after`.
GHL doesn't zero-pad the hours ("0h"). To put text and timer on one line, make the column's
`.inner` a flex row.

**Text links can't open popups.** A paragraph link to `#popup` just navigates (and opens a
new tab if "open in new tab" is on). Use a footer script that, on click, calls `.click()` on a
button that opens the popup.

**Order form styling.** The order form uses `.order-form__label`, `.order-form__input`,
`.order-form__cta` (with a cart icon `.order-form__cta-icon`) and `.order-form__footer`. Its
colours come from CSS variables on `.order-form__surface` (`--of-accent` etc.). Override these with the
form ID. Labels of required fields get " *" as a text node, so CSS can't remove it.

**A thin bar at the top of a rounded popup.** A 5px `::before` with `border-radius:20px 20px 0 0`
pinches at the ends. Instead, draw it as the popup's top background
(`background: linear-gradient(...) top / 100% 5px no-repeat, #fff`) so the popup's own radius clips it.

**Popup overlay.** Each popup sits in its own `#overlay` element (the ID repeats across popups).
Target one with `#overlay:has(#hl_main_popup-…)`.

**Mixed formatting in one paragraph.** The editor puts unformatted text as bare text nodes
next to spans, so a symbol can end up in the wrong item (e.g. an icon typed after the
previous item). Making the `p` flex spaces the items, but check which node each symbol is in.

**Anchor links land under a sticky bar.** Set `scroll-margin-top` on the target row IDs
to match the mockup's offset. Also check every anchor's target and new-tab setting: the editor
lets same-page links open in a new tab.

## GHL quirks found while duplicating a page (2026-12-17, sales page)

**Duplicating a page gives its elements new IDs.** Sections, rows, columns, text and buttons get
new IDs. Popups and the order form keep theirs. GHL updates the IDs in the page's custom CSS
automatically, but not in scripts: change every ID in the scripts by hand. Rules for elements you
delete afterwards stay in the CSS and do nothing. After duplicating, check each ID in the
custom code exists on the new page, and recheck links (one nav link pointed to the wrong row
after duplicating).

**Countdown timers on one domain share one start time.** Every minute timer counts from one
cookie, `hl_timer_arrival`. Each timer also sets its own `hl_timer_<id>` flag. On a visitor's
first view of a timer they haven't seen, GHL sets `hl_timer_arrival` to now, which restarts
the timers on every other page of that domain. Fix: a head script on each page that keeps a
start time per page (localStorage, keyed by URL path) and writes it into `hl_timer_arrival`
before the timer starts. GHL's own timer, styling and expire action keep working. Skip
iframes (`window.top !== window`). GHL renders head code inside a div, but it still runs before the timer.

**Timer revisit settings.** "Auto Reset Timer" restarts the countdown on every visit; use
"Auto Expire For X Days" to keep it running across reloads. An expire action of "Redirect To URL"
with `#` does nothing.

## GHL quirks found during a popup edit and CSS cleanup (2026-12-18)

**Deleting text can change a paragraph's markup.** After part of a formatted paragraph was deleted in
the editor, a separate price span ended up inside the bold text next to it, and inline styles
(float, colour) were dropped. CSS using `p > span:first-child` stopped matching. Use a descendant
selector (`p span:first-child`), set colours in the CSS, and recheck after any text edit.

**Some popups aren't in the DOM until opened.** An ID missing from the page doesn't prove its CSS is
unused. Open the popup, or search the page's HTML outside `<style>` for the ID, before
removing rules.

**Checking a CSS cleanup.** GHL puts the page's custom CSS inside its own large `<style>` tag. Swap just
that part for the new CSS in the browser, then compare before/after screenshots pixel by pixel
at each width, with popups captured separately. Embedded video players can cause a few different pixels.

## GHL quirks found during a page QA (2026-12-18, video page)

**Text scales but its line height doesn't.** GHL line heights can come out as fixed px, so a `clamp()`
font size on tablet leaves tall lines. Set a unitless `line-height` (and `letter-spacing` in em) with it.

**Anchor to a paragraph that has a top margin on its inner element.** The margin counts as part of
the paragraph, so the link stops too high above the text. Set `scroll-margin-top` to the wanted
offset minus that margin (it can be negative), at each breakpoint where the margin changes.

**Paragraph `::before` has a hidden 5px right margin.** GHL styles `p:first-child:before`. When using
`p::before` for a divider line, set `margin-right:0` or the gaps are uneven.

**The native video element has no iframe at first.** It shows a poster and loads the player on
click, so click it before checking the video ID.

**Links styled as pills in one paragraph.** The editor can leave a `<strong> </strong>` between two
links; in a flex `p` it becomes an extra item and doubles the gap. Hide it with `p > strong{display:none}`.
