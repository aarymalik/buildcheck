---
description: Compare an HTML mockup with a page built in any builder (or hand-coded) and give paste-ready code for what can't be built in the builder
argument-hint: <mockup.html> <preview-or-live-url> <builder: any name, e.g. ghl, elementor, webflow, wix, or "code"> [notes]
---

# /compare — Mockup vs builder preview

Arguments: $ARGUMENTS

Expected: `<mockup file path> <preview or live URL> <builder> [optional notes]`.
The builder can be any page builder or CMS, or "code" for a hand-coded page. If the builder
isn't named, detect it from the page (generator meta tag, script/CSS URLs, class/ID patterns)
and confirm it with me.
If the mockup path or URL is missing, ask for it before doing anything else.
If the user just says "recheck" later in this conversation, re-run the comparison on the same
mockup and preview (see "Recheck" below).

## 1. Open both pages in a real browser
- Use the Playwright browser for both. Never use WebFetch for the preview.
- Mockup: open the local HTML file (file:// absolute path).
- Preview: open the URL (builder preview, hidden test URL, or published page). If a login page, captcha or "access denied" page appears, stop and ask
  me to log in or solve it in the browser window, then continue.
- For each page, before capturing anything:
  1. wait for the page to finish loading,
  2. wait for document.fonts.ready,
  3. scroll slowly to the bottom to trigger lazy-loaded images, then back to the top,
  4. close or hide popups, chat widgets and cookie banners,
  5. disable animations/transitions (inject *{animation:none!important;transition:none!important}).
- Capture at desktop 1440, tablet 1024 and mobile 390 unless the notes say otherwise.
  Take full-page screenshots and save them to qa/<page-name>/round-<n>/.

## 2. Check fonts first
- List the font families the mockup uses (computed font-family on visible text).
- On the preview, check the same fonts are actually loaded (document.fonts.check and computed
  styles), not a fallback.
- If a font is missing on the preview, report it as ONE critical issue at the top, with the fix
  (Google Fonts/Adobe embed or @font-face and where to paste it in this builder). Then continue,
  but note that text sizes/wrapping can't be judged reliably until it's fixed.

## 3. Compare section by section
Never compare the whole page as one image; the heights will differ.
1. Map sections: split both pages into sections (by <section>/major wrappers and headings) and
   match them using heading text, content and order. Note sections missing on the preview, or extra.
2. Compare matched sections visually (screenshot crops side by side) at each width.
3. Compare exact styles for matching elements (match by text content and position): font family,
   size, weight, line height, letter spacing, colour, background, padding, margin, gap,
   width/max-width, border, radius, shadow, alignment, and layout (flex/grid direction, columns,
   wrapping). Tolerances: ±1px font size, ±2px spacing, near-identical colours count as a match.
4. Check content: missing or different text, images, icons, links/buttons, form fields.
5. Check behaviour the mockup has (sliders, tabs, accordions, hover states, sticky header,
   countdowns, video embeds) and whether the preview has it.
6. Popups and modals are sections too. Find every popup in the mockup (overlays, dialogs,
   elements opened by buttons) and open each one on both pages, by clicking the button that
   opens it; builder popups often aren't in the DOM until then. For each popup, at every width:
   take screenshots, run the same measured style comparison as step 3 (width, padding, font
   sizes, weights, line heights, spacing), check its content, and check what each of its
   buttons does (opens, closes, scrolls, submits). A visual check alone is not enough.
7. Links are checked one by one, not just for being present. List every link and button on
   both pages with its href/action and target, and compare each with the mockup's:
   - anchor links: click each one and confirm it scrolls to the same section as in the mockup,
     and where that section's heading lands (compare the distance from the top, allowing for
     sticky bars);
   - external links: same URL (ignore tracking parameters) and same new-tab setting;
   - same-page links must not open in a new tab.
   Put the link table in the report.
   If any link or button scrolls to a section, also check whether the click leaves the
   section's ID in the address bar (e.g. `#row-…`). If it does, always include the clean-URL
   script in "Code to paste" in round 1, without being asked (see section 5).
Respect anything in the notes, e.g. "ignore footer", "only mobile", "gap in hero is intentional",
"give whole pricing section as code".

## 4. Decide how each difference should be fixed
For every issue, choose one:
- Builder setting: fixable with the builder's normal controls. Say exactly which element and
  which setting/value. Prefer this whenever possible.
- Custom CSS: the element exists but the builder can't style it this way.
- Custom HTML/CSS (+JS): can't be built in the builder at all, or the notes ask for it as code.

## 5. Write the code
- Lift from the mockup: take the relevant HTML/CSS/JS from the mockup file and adapt it, rather
  than writing new code from scratch.
- Keep each mockup rule's context. When extracting a rule, check whether it sits inside an
  @media (or @supports) block and keep it there, using the mockup's breakpoint. Never apply a
  mobile-only or desktop-only rule at every width. Check the computed value at each width
  before using it.
- Selectors (important): target the builder's own element hooks. Never invent custom classes
  for me to add in the builder. Find the hooks in the preview DOM in the Playwright browser:
  - Look at the element and its wrappers for per-element IDs, data attributes (data-id,
    data-block-id, …) and builder-generated classes.
  - Check they're stable: reload the page and confirm they don't change. Hashed or random
    classes that change on rebuild (CSS-in-JS, e.g. .css-1x2y3z, .sc-…) are not hooks.
  - Say in the report whether deleting, duplicating or moving the element changes its hook
    (if you don't know for this builder, mark it "(check)").
  In order of preference:
  1. the element's own builder ID or data attribute, then the tag inside it
     (e.g. GHL: #heading-AbC123xyz h1),
  2. the builder's fixed structural IDs/classes inside that element (e.g. GHL forms:
     #_builder-form, .form-field-wrapper, .form-builder--btn-submit),
  3. formatting I've already applied in the editor (e.g. bold text as a highlight hook:
     #paragraph-… strong). Scope it by the element's hook so other bold text isn't affected,
  4. if the element has no stable hook, give me an editor step to set one in the builder's own
     field ("CSS ID", "HTML ID", "Custom attributes", "Advanced › CSS classes"), and say
     exactly where that field is (check). Only fall back to a class if the builder has no
     ID/attribute field, and say why.
  If a heading's tag might change (H2 ↔ H3), cover both: #sub-heading-… h2, #sub-heading-… h3.
  Typical hooks (always confirm in the DOM; mark unconfirmed ones "(check)"):
  - GHL / LeadConnector (confirmed): #section-…, #row-…, #col-…, #heading-…, #sub-heading-…,
    #paragraph-…, #image-…, #button-… (the clickable element is #button-…_btn), #form-…
  - WordPress + Elementor: .elementor-element-<id> / [data-id="<id>"]
  - Unbounce: #lp-pom-…
  - HubSpot: #hs_cos_wrapper_<module>, .row-number-<n>
  - Wix: #comp-…
  - Squarespace: [data-block-id="…"], [data-section-id="…"]
  - Shopify: #shopify-section-…
  - Webflow / Framer: class names set by the designer, or IDs/attributes set in the element
    settings; generated .framer-… classes may change on publish (check)
  - Hand-coded ("code"): the page's own IDs/classes; editing the source is the fix, so give a
    patch for the source file instead of override CSS where that's simpler.
  Builder rules often use IDs and !important, so match or beat their specificity and check the
  computed style in the browser after injecting the CSS.
- Scope all CSS so it can't affect other parts of the page. Put viewport-specific fixes in
  @media blocks. Use the mockup's breakpoints, and check the builder's own breakpoints (from its
  stylesheets' @media rules) so a fix doesn't fight a builder rule at the edge. If they differ,
  say which you used. (GHL: tablet max-width 1024px, mobile max-width 767px.)
- Custom HTML sections must be self-contained: one wrapper with a unique id or class inside the
  code itself, CSS scoped to it,
  JS wrapped in an IIFE with no globals, no external libraries unless needed (say which and why).
- Clean-URL script (standard for every page with scroll links): use
  `snippets/ghl-clean-url.html` for GHL; it needs no IDs edited. Paste it in the page's footer
  tracking code. For other builders, change the ID pattern in it to match that builder's
  anchors. Skip it if the page already has one, and test on the preview: the URL stays clean,
  and each link still lands in the same place, including when clicked twice.
- Fonts and images: use the same font names as the mockup; for images, say which file from the
  mockup to upload to the builder's media library and where its URL goes.
- Group all CSS fixes into ONE combined CSS block at the end.

## 6. Where to paste (builder notes)
Tell me where each piece goes (page CSS, head/footer code, an HTML/JS block in place) for the
builder I named. Builder UIs change, so mark anything you haven't confirmed "(check)".
Starting points:
- GHL / LeadConnector: page or funnel step custom CSS in page settings; HTML/JS via a Custom
  JS/HTML element where the section should appear; site-wide code in header/footer tracking
  code. Element IDs stay the same when the page is republished.
- ClickFunnels: page custom CSS and head/body tracking code in page settings; HTML via a custom
  HTML/JS element.
- HubSpot: custom CSS in the page's head HTML or theme stylesheet; HTML via rich text source
  code or a custom module.
- Unbounce: page Stylesheets and Javascripts panels; HTML via a Custom HTML element.
- Kajabi: custom CSS in theme/page settings; HTML via a Custom Code section or block.
- WordPress + Elementor: Page/Site Settings › Custom CSS (Pro) or Appearance › Customize ›
  Additional CSS; per-element CSS ID under Advanced; HTML via the HTML widget.
- Webflow: page or site settings › Custom code (head/before </body>); HTML via an Embed element;
  IDs and custom attributes in the element settings panel.
- Wix: Custom code in site settings (head/body); HTML via Embed HTML (an iframe, so page CSS
  won't reach it); CSS overrides only with Wix Studio's CSS editor.
- Squarespace: Custom CSS in the Design/Website panel; Code Injection for head/footer; HTML
  via a Code block.
- Shopify: theme editor custom CSS (section or theme settings) or the theme's CSS asset;
  HTML via a Custom Liquid section.
- Framer: page or site settings › Custom Code; HTML via an Embed component.
- Leadpages, Systeme.io, Kartra, Instapage, Carrd and others: look for page settings custom
  CSS/tracking code and an HTML/embed element (check).
- Hand-coded: give a patch for the source files.
- If the builder isn't listed or you're unsure, ask me where custom CSS, head code and HTML
  can go. If the builder only allows HTML in an iframe, say that CSS for the rest of the page
  can't go there.
After a page closes, add any builder quirks you found to docs/TROUBLESHOOTING.md under that
builder's name, so the next page in that builder starts from them.

## 7. Report format
Reply in this order and keep it scannable:
- Heading: "Compare: <page> — <builder> — round <n>"
- Summary line: X critical, Y major, Z minor · fonts OK / font issue · widths checked
- Sections "Critical", "Major", "Minor": numbered issues, each as
  "[Section › element] what's wrong (desktop/tablet/mobile)" + "Fix: builder setting | custom CSS | custom code"
- "✅ Matching": short list of sections that already match
- "Code to paste": combined CSS block → where to paste; custom HTML/JS blocks, one per section
  → where to paste; builder IDs used (element → ID); any editor steps needed (e.g. "make this
  phrase bold")
Number issues so I can refer to them ("ignore 4", "redo 2 as CSS only").
Be honest about confidence; mark anything uncertain with "(check)".

## 8. Save the round
Save the report to qa/<page-name>/round-<n>/report.md next to the screenshots.

## Recheck
When I say "recheck":
1. Re-open the preview (section 1) and re-run sections 2–5 in full against the mockup,
   including every popup (section 3, step 6) at every width. Don't only confirm that the
   previous fixes are live: re-measure everything, because the earlier round may have missed
   something or a fix may have changed something else.
2. Compare against the previous round's report and list: ✅ Fixed, ⏳ Still open (refer to the
   old number, don't repeat code unless it changed), 🆕 New, 🙈 Ignored.
3. Only give code for new issues or ones whose fix needs to change.
4. Save as the next round.

## Close
When I say the page is done ("close", "we can close this"):
1. Mark the last round's report as closed (date and final status).
2. Log anything worth keeping in docs/ before anything is deleted: builder quirks and their
   fixes in docs/TROUBLESHOOTING.md, decisions in docs/DECISIONS.md. Keep client names, preview
   links and IDs out of docs/.
3. Ask me whether to delete this page's QA folder, qa/<page-name>/ (all rounds: reports,
   screenshots, CSS/JS files). Show its size and number of rounds, and suggest copying out any
   code I still need first. Only delete after I say yes; otherwise keep it.
4. Either way, qa/ is listed in .gitignore, so QA files never go to GitHub.
