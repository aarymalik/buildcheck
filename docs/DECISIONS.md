# Decisions

Non-obvious technical decisions, newest last.

## 2026-11-20 — Playwright MCP instead of WebFetch for builder preview links

**Decision:** Open builder preview and live page URLs (GHL/LeadConnector, ClickFunnels,
HubSpot, Unbounce, Kajabi) in a real browser through the Playwright MCP server
(`npx @playwright/mcp@latest`, local scope) with a persistent profile. Don't use WebFetch
for these URLs.

**Why:**
- WebFetch makes a plain HTTP request with no browser and no cookies. GHL preview links
  answered it with `403 Forbidden`.
- These pages are rendered client-side by JavaScript, so even a successful raw fetch
  would miss most of the content, the fonts and the lazy-loaded images.
- A persistent profile keeps the user's builder logins between sessions, so they log in
  once instead of every time.
- Playwright can resize the viewport (1440 / 1024 / 390), take screenshots and read
  computed styles, which page checks need.

## 2026-11-20 — Dropped the Slack bot; project is now the /compare QA workflow

**Decision:** Stop building the Slack bot and delete `PROJECT_BRIEF.md`. The project is now
a QA workflow built around the `/compare` command in `.claude/commands/compare.md`. It
compares HTML mockups (in `mockups/`) with builder previews and saves each round under
`qa/<page-name>/round-<n>/`.

**Why:** The user decided not to build the Slack bot. The /compare workflow needs no
application code, only the command file, the Playwright browser and folders for inputs
and results. The setup docs planned for the bot (ARCHITECTURE.md, PROGRESS.md, README.md,
.env.example, slack-app-manifest.yml) were never created, so nothing else needed removing.

## 2026-12-10 — /compare: measure popups, keep media queries, full re-compare on recheck

**Decision:** Three rules were added to `.claude/commands/compare.md`:
- popups and modals count as sections, and are measured at every width;
- mockup CSS is lifted together with its @media context;
- "recheck" re-measures everything against the mockup, including popups.

**Why:** On one GHL page, a pricing popup's width and font sizes were
wrong for 5 rounds. Three things caused it:
- the popup was only compared visually, at desktop;
- a mobile-only rule (`.np b{font-size:17px}` inside `@media (max-width:480px)`) was
  applied at every width;
- rechecks only confirmed earlier fixes instead of comparing again.

## 2026-12-10 — /compare works with any builder

**Decision:** `/compare` no longer assumes GoHighLevel. It accepts any builder name (or "code"
for a hand-coded page) and detects the builder if none is given. Selectors come from the
builder's own stable hooks found in the DOM (IDs, data attributes, structural classes), checked
for stability on reload. If an element has no stable hook, the fix is an editor step that sets
an ID in the builder's own ID/attribute field; invented classes are still not used. GHL patterns
stay as the confirmed example; other builders' patterns and paste locations are marked "(check)"
until confirmed on a real page. Breakpoints come from the mockup, checked against the builder's.

**Why:** The user wants the workflow to work on any page in any builder. The earlier rules were
written around GHL element IDs and five builders.

## 2026-12-14 — /compare checks every link's target

**Decision:** Step 3.7 was added to `.claude/commands/compare.md`. Every link and button is listed with
its href/action and target and compared with the mockup's. Each anchor link is clicked to confirm
it reaches the right section and lands at the same offset. External links are checked for the same URL and
new-tab setting, and same-page links must not open in a new tab. The link table goes in the report.

**Why:** On one page, all the nav links pointed to the wrong sections, and two rounds didn't flag
it. The compare only checked that links existed and matched in text and style, not where they went.

## 2026-12-17 — Separate countdown per page instead of a custom timer

**Decision:** When two GHL pages on one domain each have a countdown, keep GHL's minute timer and add a
small head script that gives each page its own start time (stored per URL path) and writes it into
GHL's shared start-time cookie before the timer starts.

**Why:** GHL's timers share one start time, so opening one page restarted the others. Feeding GHL
its start time keeps its styling, expiry and expire action. Rebuilding the timer in custom code would
duplicate all of that.

## 2026-12-18 — Clean-URL script is standard on pages with scroll links

**Decision:** When a page has links that scroll to a section and leave the section's ID in the URL,
`/compare` always includes the script from `snippets/ghl-clean-url.html` in round 1. The script matches
GHL's ID patterns, so it needs no editing per page. Other hashes (e.g. `#popup`) are left alone.

**Why:** The user wants clean URLs on every page and shouldn't have to ask each time.
