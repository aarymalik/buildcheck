# Buildcheck

A QA workflow for landing pages that are designed as HTML mockups and then built in any page
builder (GoHighLevel, ClickFunnels, HubSpot, Unbounce, Kajabi, WordPress/Elementor, Webflow, Wix,
Squarespace, Shopify, Framer and others) or hand-coded. For each builder it finds that builder's
own stable element IDs in the page, so fixes target them rather than new classes.

It runs inside [Claude Code](https://claude.com/claude-code) as the `/compare` command. Claude
opens the mockup and the builder preview in a real browser, compares them section by section
at desktop, tablet and mobile widths, and returns a numbered report with paste-ready fixes.

## How it works

```
/compare <mockup.html> <preview-url> <builder> [notes]
```

1. **Open both pages in a real browser** with the Playwright MCP server. Preview links need
   JavaScript and often a logged-in session, so a plain HTTP fetch doesn't work.
2. **Check fonts first.** A missing font makes every size and wrap comparison unreliable.
3. **Compare section by section** at 1440, 1024 and 390px:
   - screenshots side by side;
   - measured computed styles (size, weight, line height, spacing, width, borders);
   - content and behaviour: countdowns, sticky bars, popups, button actions.

   Popups count as sections and are measured at every width too.
4. **Choose the lightest fix for each issue:** a builder setting, scoped custom CSS, or custom
   code.
5. **Target the builder's own element IDs** (`#heading-…`, `#button-…_btn`, `#hl_main_popup-…`),
   never classes the user has to add.
6. **Test every fix before handing it over,** by injecting it into the live preview and
   re-measuring.
7. **Recheck rounds** re-measure everything against the mockup and report what is ✅ fixed,
   ⏳ still open, 🆕 new or 🙈 ignored.
8. **Close a page:** builder quirks are logged in `docs/`, and the page's QA folder can be
   deleted.

## What's in the repo

| Path | What it is |
|---|---|
| [`.claude/commands/compare.md`](.claude/commands/compare.md) | The `/compare` command: the full procedure, report format and builder notes |
| [`CLAUDE.md`](CLAUDE.md) | Project rules: browser setup, capture widths, fallbacks when a preview won't load |
| [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md) | Builder quirks found during QA, with the fixes that worked |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Non-obvious decisions and why they were made |
| `mockups/`, `qa/` | Inputs and per-page results. `qa/` is git-ignored: it holds client screenshots and preview links |

## Setup

1. Install the Playwright MCP server in Claude Code:
   `claude mcp add playwright -- npx @playwright/mcp@latest`
2. Install a browser: `npx playwright install chromium`
3. Restart Claude Code, then run `/compare` from this folder.

Client work done with this workflow is written up, anonymised, in
[case studies](https://github.com/aarymalik/case-studies).
