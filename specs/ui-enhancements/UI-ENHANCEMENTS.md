# Castillians Platform Engine: UI enhancements

Running log of UI decisions made while building **Performance Log 2.0**. It feeds a future Jira epic for bringing the Platform Engine UI (Channel & Billing, Engagements, Manager and Engineer dashboards) in line. No Jira key yet. When the epic exists, rename this folder to the key (per project conventions) and split items into stories.

**Reference build:** `Castillians Platform.dc.html` → `Performance Log 2.0.dc.html` (prototype). The Engine pages are shown inside Performance Log 2.0's internal side panel with these styles injected (`onNavFrameLoad` → `#pl-skin`). That stylesheet is a working preview of items 1–6 applied to the Engine, without changing the Engine file.

Each item gives the **standard**, then **what changes in the Engine today**.

---

## 1. Fields, filters, toggles and dropdown triggers
**Standard:** 40px tall, `padding: 0 14px` (search: `0 15px`), `border-radius: 4px`, **no border**, `box-shadow: inset 0 0 0 2px #E5E5E5`; text Bricolage 500 15px, ink. Focus: `inset 0 0 0 2px #141313`.
- **Toggle on:** `--warning-50` fill + `inset 0 0 0 2px var(--warning-border)`, with an 8px dot in `--warning-border` (off: `--gray-300`).
- **Toggle text weight never changes between states.** Switching weight changed the width and made the row jump.
- **Engine today:** DS `Select` and `Input` are 50px, `2px solid var(--border)`, radius 6px, Montserrat 14–16px. The "Approval required only" toggle is 50px, radius 6px.

## 2. Buttons: one size across the project
**Standard:** every action button is **40px**, `padding: 0 14px`, Bricolage 500 15px, `border-radius: 4px`, line-height 1. This covers filter-row, card CTA, tertiary and primary buttons.
- **Tertiary:** no border, `inset 0 0 0 2px #E5E5E5`, fill `#F8F8F8` (White variant `#FFFFFF`), hover `#F2F2F2`, 300ms `cubic-bezier(0.35,0,0.25,1)`.
- **Primary:** ink `#141313` fill, white text, hover `#2C2926`.
- **Accent CTA (Approve Review):** `#FFF4DC` fill, `inset 0 0 0 1px #F2D79A`, text `#8A5300`, hover `#FDEBC4`.
- **Icon + label buttons** (Action / Ignore / Trends / Edit action): 14px icon, 4px gap.
- Chips and pills (rating flags, quick-add engineer chips) are not buttons and keep their own sizes.
- **Engine today:** DS Button tertiary is 45px, Bricolage 16px, `2px solid` border. Card actions ("View Channel", "View Work Log") are 45px.

## 3. Search bars
**Standard:** the field box from item 1, plus:
- 16px magnifier `#828282`, then a 10px gap to the input. The input has `padding: 0`, because browser default padding shifts the text.
- Placeholder: Bricolage 400, `#787878`.
- No Search or Reset buttons. A 20px ✕ appears only when there is text.
- Engineer and client searches open a results dropdown: avatar, name, email. When a value is selected, the field shows its avatar and the name in ink.
- **Engine today:** DS `Input`, 50px, radius 6px, no icon.

## 4. Tab groups (segmented)
**Standard:** grey track `#F4F4F2`, `padding: 4px`, `border-radius: 10px`, gap 4px. Tabs are 36px, radius 7px.
- **Selected:** white with `0 1px 3px rgba(20,19,19,.10), 0 0 0 1px rgba(20,19,19,.04)`, ink.
- **Others:** transparent, `#5A5A5A`.
- 16px line icons sit before the labels where the screen has them.
- The group always stays on **one row**: no wrap, horizontal scroll, scrollbar hidden.
- **Virtual Bench selector:** 52px tabs showing a client tile (32px), the client name (Bricolage 600 16px) and the bench name (Montserrat 500 15px `#787878`). "All benches" comes first. The review count shows on hover.
- **Page tabs** (Clients / Engineers / Alerts / Actions) keep the existing Engine page-tab style: 24px, 15px padding, radius 10, active white with a 1px `--gray-150` border. Leave 28px below them.

## 5. Page frame and headers
- **Page background:** `#F9F9FB`.
- **Content:** max-width **1184px**, `padding: 40px 32px 80px` (sides 18px at ≤760px).
- **H1:** Bricolage 700 **42px**, `margin: 6px 0 8px`. **Subtitle:** Montserrat 16px `--gray-700`, max-width 640px, line-height 150%. No icon before the title. Every page puts its title and subtitle in the same position.
- **Engine today:** content max-width 1240px, `padding: 36px 32px 88px`.

## 6. Back links
**Standard:** 14px left arrow (masked `arrow-left.svg`, `currentColor`), 8px gap, Bricolage **600 13px**, `--gray-700`, hover ink.
- **Engine today:** some are Montserrat 500 16px with a 12px arrow.

## 7. Internal navigation: collapsible side panel (Internal only)
Replaces the Engine's top header dashboard switcher and sub-tabs for internal users.
- **Width:** 280px expanded, 76px icon rail when collapsed. It is always the rail at ≤900px. Sticky, full height, white, 1px `#EDEDED` right border.
- **Header:** Castillians logo and a collapse button (36px, panel icon).
- **Items:** 46px, radius 8px, 20px line icon, Bricolage 16px. Selected: `#F2F2F2` fill, ink, 600. Everything else: `#8A8A8A`, 500.
- **Top:** Performance, Manage V Benches, Channel & Billing, Engagements, Vetting, Managers & Clients.
- **Bottom** (after a divider): Admin.
- **Not built yet:** Manage V Benches, Vetting, Managers & Clients and Admin are placeholders.
- **Footer:** the signed-in user, shown as avatar (initials) and full name, with no highlight.
- **Page switching:** panel pages stay loaded, so switching is instant and keeps state.

## 8. Cards, tables and dividers
- **Cards:** white, `border-radius: 12px`, `inset 0 0 0 2px #E5E5E5`. Nested cards use the same stroke.
- **Tab-card rhythm:** cards that open with a tab group (Clients, Engineers, Alerts, Actions) stack tabs → search/filters → content with a single **16px** gap, inside 24px card padding.
- **One gutter per card:** every section in a card uses the same padding (32px; 20px at ≤760px).
- **Dividers:** 1px `#EDEDED`, inset to the card padding (never full-bleed). Use them only between categories, not between rows of ratings.
- **Combined page card:** when sections belong together (header, chart and list), join them into one card with inset dividers rather than stacking separate cards.
- **Tables:** fluid columns (`minmax(0, …fr)`). When the table's own width is under 900px, rows switch to labelled two-column cards.

## 9. Avatars
- **Client avatars are rounded squares** on every dashboard: about 22% radius, i.e. 6px at 28px, 8px at 40px.
- **People** (engineers, managers, users) stay round. Engineers carry the 11–17px vetted badge bottom right.

## 10. Responsiveness
- **Layouts respond to the content column's width** (CSS container queries), not the viewport. This way the internal side panel never pushes content out of its card.
- **Breakpoints:** 1100, 1000, 900, 820, 760, 640 and 600px. They measure the content column, and the matching `@media` rules stay in place for anything outside it.

## 11. Overlays and feedback
- **Tooltips:** always the top layer. White, 1px `--gray-150` border, radius 16px (or the 12px hover card for lists of people), `0 8px 30px rgba(0,0,0,.10)`, Montserrat 500 12px at 160%.
- **Info icon:** use the platform's existing tooltip icon asset, not a redrawn SVG.
- **Closing:** a click anywhere outside closes any open dropdown or popover. Modals keep their own close.
- **Hover lists of people:** a label (11px uppercase `#787878`), then one row per person: 24px avatar, name (Montserrat 600 12px) and email (500 11px `#787878`).
- **Confirmations:** bulk actions such as "Mark all as read", "Dismiss all" and "Mark all as resolved" open a confirm modal or popover. Toasts appear top right, under the menubar, and dismiss themselves.

## 12. Charts
- **Load animation:** the line draws left to right (1.2s), the area rises and fades in behind it, points pop in as the line reaches them, and the latest point and its tooltip arrive last. It replays only when the data changes. Under `prefers-reduced-motion` it is off.
- **Hover chip:** shows the value and its % change.

## 13. Copy and labelling conventions (UI-wide)
- **Sort toggles:** "Top Performing" / "Needs Improvement", not "Highest first" / "Lowest first".
- **Rating scale:** 1–2 are low ratings (red), 3 is "Needs improvement" (amber), and an alert fires on any 1–3.
- **Periods:** "Mar 2021 to Jun 2024 (3 years 4 months)". Write "to", not "–", and spell out years and months.

## 14. Virtual Bench engineer card: Trust Rating + bench rating (Manager dashboard)
Prototype: `Engineer Card - Trust Rating.dc.html`. Card shell, avatar, skills rows and spacing are unchanged from today's card (`data-efcard`); only the items below change. Status: design in progress, scoring rules pending exec sign-off.
- **Header rating line:** name → **Trust Rating** → divider → **bench-specific rating**, on one wrapping line.
  - **Trust Rating:** one filled star (20px, `#F5B301`) + score (Bricolage 700 20px). No label text. Tooltip: "the engineer's overall rating across performance reviews for all Virtual Benches they've serviced, and their qualifying references."
  - **Bench-specific rating:** today's 5-segment bar (18.201×11.845px, radius 2.373, empty `#EDEDEF`, rating band colours 1 `#C62F1F` · 2 `#DD632D` · 3 `#E3A70C` · 4 `#5BC957` · 5 `#19BF97` by rounded score) + score + "&lt;Bench&gt; · Based on n reviews" (Montserrat 11px, `--gray-700`). The divider is a 1px `--gray-150` left border with 16px padding on the bench block, so it wraps with it. Tooltip: "Rating from approved reviews on this Virtual Bench only." No approved reviews on this bench yet: the whole bench block (divider, bar, score, label) is hidden; only the Trust Rating shows.
  - Name never wraps (`nowrap`). The rating line keeps 270px right clearance for the Castillian badge.
- **Chip row order:** Availability · Seniority · AI Ready · Based in &lt;country&gt; · UTC offset · Working from Anywhere. All share the existing chip style (1px `--gray-150`, `--radius-md`, `--gray-50`, `7px 10px`, Montserrat 500 11px, nowrap, 6px icon gap).
  - **Seniority:** 12×11px signal-bar icon, 3 bars, filled ink `#141313` per level (Junior 1, Intermediate 2, Senior 3), unfilled `#D9D9D9`. Tooltip with the level definition (copy TBC: placeholder Junior ≤2 yrs, Intermediate 2–5 yrs, Senior 5+ yrs).
  - **AI Ready:** moved from the top-right SVG label into the chip row. 12px line sparkle (four-point star + small plus; 2.2 stroke, ink), same line style as the globe. Keeps the existing tooltip.
  - **Based in:** 14px round country flag (fixed 14×14, never squashed) + "Based in &lt;Country&gt; · **UTC ±n**" (offset in 600). The separate time-zone chip with the city list is removed.
  - **Working from Anywhere:** moved from the top-right SVG label into the chip row; label changed from "Work from Anywhere". 12px line globe (circle, equator, meridian; 2.2 stroke, ink). Keeps the existing tooltip.
- **Top technical / interpersonal skills:** each skill shows one star + its average (one decimal) instead of the 5-segment bar. Technical: plain text, no chip (same as interpersonal), name then star + average inline (12px star, Bricolage 700 12px, 4px gap after the name). Interpersonal: same, inline after the label, because these are averages across all reviews, like the Trust Rating. Segment bars stay for bench-specific and single-review scores.
- **Spacing:** card padding 28px top and bottom (was 40px), 24px sides; 22px above and below the skills block (was 30px).
- **Top right:** only the Castillian badge remains; the WFA and AI Ready labels are removed. The badge glyph changes from a star medal to a **shield with a check** (pennant lightened `#FCF5E2` → `#FFF8E5`; glyph a deeper gold `#D49500`, was `#F6BD2A`, for clearer contrast while staying gold) so it is not confused with the Trust Rating star. New asset needed: `badge-castillian.svg` updated.
- **Actions:** View Profile, white with black outline (see the 2026-11-25 change).
- **Engine today:** one segment-bar rating + "Based on n reviews" beside the name (no Trust/bench split); WFA and AI Ready as SVG labels top right; seniority chip has no icon or tooltip.

## 15. Manager → Performance page engineer card: Trust Rating + bench cards
Prototype: `Engineer Card - Trust Rating.dc.html` (top two sections). Shell, avatar, name + diagonal arrow and CTA row unchanged from today.
- **Beside the name:** name → Trust Rating → diagonal arrow (opens the profile in a new tab). Trust Rating only, one star (18px, `#F5B301`) + score (Bricolage 700 16px), with tooltip. The segment-bar overall rating is removed here.
- **"Latest Performance" heading and the latest-three review cards are removed.** In their place, one grid (auto-fit, min 260px, 12px gap):
  - **Pending review cards**: one per review awaiting this manager (an engineer can have several, on different benches under the same manager); they come first in the grid. Each card carries its own **View & Approve Review** button (35px, `#FFF4DC` / `#8A5300`, `#F2D79A` ring) at the bottom, acting on that review only; the card-level View & Approve button is removed. fill `#FFFCF3`, 1px `#F2D79A` ring, radius 12. Client tile + client / bench (no "Pending approval" chip; the yellow card and its View & Approve button carry that), the pending review's own overall score (segment bar + figure), the three flag chips (low ratings / declining / improving) scoped to this pending review only, then "Submitted by &lt;who&gt; · &lt;date&gt;" as the last line above the button.
  - **When any review is pending, only the pending review cards show** (no bench cards). Bench cards appear only when nothing awaits this manager.
  - **One bench card per bench** the engineer is on (no-pending state): client tile + client / bench, every manager on that bench on one line (22px avatar + name each, 16px apart, wrapping only when out of room), and the bench-specific rating (segment bar + figure + "Based on n reviews", tooltip).
- **Card CTAs:** Create Review and View Profile. With no pending review the grid holds bench cards only.
- **Engine today:** overall segment-bar rating beside the name, "Latest Performance" heading with chips across all benches, and the latest three review cards.

## 16. Internal → Engineers → Inbox card: Trust Rating
- **Beside the engineer's name:** name → Trust Rating → diagonal arrow. Trust Rating is one star (17px, `#F5B301`) + score (Bricolage 700 15px), with the Trust Rating tooltip. Nothing else on the card changes; the review row keeps that review's own score.
- **Engine today:** no rating beside the name.

## 17. Engineer profile header: Trust Rating only (all dashboards)
- **Beside the name:** Trust Rating only, one star (24px, `#F5B301`) + score (Bricolage 700 22px), with the Trust Rating tooltip. The 5-segment overall bar is removed. Bench-specific ratings live in the Performance Reviews tab, per bench.
- **Name:** Bricolage 700 **28px** (was 40px), same as the tab section titles ("Aham's performance on your Virtual Benches").
- Meta rows (seniority, Based in + flag, time zone, phone, email) unchanged.
- **Engine today:** 5-segment bar + overall score beside the name.

---

## Change log
- **2026-12-11:** Finance reports (SD-3670): Client Billing + Payroll Checklist report calendar months, Subscribed Hours and Subscription pro-rated in the start month (Back End Nov 3.33h / 480.00). Client Billing "Capacity Hours Worked" → "Normal Hours". Payroll Checklist gains Subscribed Hours + On Call / Emergency Hours Worked in the prototype. Specs: `specs/finance-reports-11dec/`.
- **2026-12-11:** Manager dashboard mobile sweep (390px): no horizontal overflow on Performance, profile, Virtual Benches, bench page, Subscriptions, Organisation. Fixes: tooltips on platform pages pin to 16px side margins on mobile (one opened off-screen on the bench page); "Requested …" chip on pending bench requests 10px → 12px; its dismiss (×) to the 1px / 12px standard. Clients list (mobile): avatar spans the name + meta rows so client type · engineers · benches sits directly under the name.
- **2026-12-11:** All UI enhancements to existing Engine pages consolidated into one work item: `ENGINE-UI-WORK-ITEM.md` (22 criteria). To be raised in Jira with the Engine V2 stories (group F).
- **2026-12-07:** Engineer Work Log → Overview: info tooltip on HOURLY RATE (<currency>), standard 18px tip dot; also aligns the Overview titles. Copy in `specs/hours-type/SD-3666/FE.md` (SD-3666).
- **2026-12-07:** Hours type raised in Jira: epic SD-3665 (SD-3666 field, SD-3667 labels, SD-3668 report columns). Label text "On Call" / "Emergency".
- **2026-12-07:** Hours type reporting changed: the separate On call & Emergency month-end email/report is removed. Client Billing gains On Call Hours + Emergency Hours (included in the total); Engineer Invoicing splits hours into Normal / On Call / Emergency. 0 not blank; on-demand downloads to date. Spec: `repo/specs/hours-type/REQUIREMENTS.md` §4, SD-3468 BE.
- **2026-12-07:** Overage rate (BE-06) corrected with John: overage hours **always** bill at 1.25× the blended rate. The first-3-months window and the 1.0× rate from month 4 are removed. Manager bench page Overage Rate tooltip now reads "They cost 1.25x the hourly rate, so they bill at … / h." Specs updated (Brief BE-06, SD-3468 BE, SD-3472 FE/BE, SD-3495 FE), old wording kept as Outdated. Work item to follow.
- **2026-12-07:** Work log entries: new **Hours type** design-system dropdown under Hours (Log Hours + Edit entry): Normal (default), On call, Emergency. On call / Emergency entries carry a red StatusBadge (danger) beside the approval label on Engineer, Internal and Manager work log lists; Normal shows none. Spec: `repo/specs/hours-type/REQUIREMENTS.md`.
- **2026-12-03:** Internal → Clients view tabs (All subscribed clients / Action Required / Top Performers / Previously subscribed): at content width ≤760px the segmented tabs are replaced by a full-width design-system dropdown (40px field + chevron, same labels with counts, selected row #F2F2F2 / 600). Wider: unchanged.
- **2026-12-03:** Side panel (Internal + Manager): **Log out** added as the last item, under the signed-in user. Exit icon + "Log out" (icon only when the panel is collapsed), same 44px row style as nav items. Ends the session and returns to the login page. Also shown in the tablet/mobile drawer.
- **2026-12-03:** Side panel (Internal + Manager), ≤1024px (tablet + mobile): replaces the 76px rail / bottom tab bar. A 60px sticky top bar (panel toggle + logo only; the user lives in the drawer) sits above content; the toggle slides the full side panel in from the left as an overlay drawer (min(320px, 86vw), labels shown, soft shadow, light scrim). Choosing a page, the scrim, or the toggle closes it. Desktop unchanged.
- **2026-12-02:** Review cards (engineer profile → Performance Reviews, and the "Find a review" modal), all dashboards: client column reads "Client • Bench" on one line with "Bench rating" (12×8px pills + figure) beneath; the large 22px score is replaced by the review rating as pills + 15px figure, matching Inbox cards.
- **2026-12-02:** Alerts rows: expanded detail (description + flagged-criteria tables) sits on its own line under the header and row actions, spanning the full row width at every breakpoint (indented to the title; no indent ≤640px). The 720px cap on the tables is removed. Trust Rating star added beside the engineer name in alert rows.
- **2026-12-02:** Items 14–16 and the profile header implemented in `Performance Log 2.0.dc.html`: Trust Rating star on the Inbox row, Performance card (both dashboards), Engineer Finder card and profile/review headers; profile header and Engineer Finder use the shared chip row; Manager Performance card swaps the latest-three cards for pending-review cards (own score, chips, submitted line, View & Approve) or bench cards; Engineer Finder skills show star + value. Internal Performance card keeps the latest-three cards and its Pending approval rows for now.
- **2026-12-01:** Profile header: the meta line becomes the engineer-card chip row (Availability · Seniority · AI Ready · Based in &lt;country&gt; · UTC · Working from Anywhere), same chip style, icons and tooltips. The phone and email line stays below.
- **2026-12-01:** Profile header: "Based in &lt;country&gt;" and the time zone combine into one item, "Based in &lt;country&gt; · **UTC ±n**" (UTC in 600), matching the engineer card. The map icon and the city list are removed.
- **2026-11-30:** Virtual Bench engineer card: top skills switch from segment bars to star + average.
- **2026-11-30:** Engineer profile header (item 17): overall segment bar replaced by the Trust Rating star + score.
- **2026-11-30:** Manager → Performance engineer card: with a review pending, show only pending review cards (one per pending review, each with its own View & Approve Review); bench cards show only when nothing is pending.
- **2026-11-30:** Internal → Engineers → Inbox card (item 16): Trust Rating star + score beside the engineer name.
- **2026-11-30:** Manager → Performance engineer card (item 15): Trust Rating star beside the name; latest-three review cards replaced by a pending-review card (score + its three flag chips) and one bench card per bench (client, bench, managers, bench rating). "Latest Performance" heading removed.
- **2026-11-30:** Virtual Bench engineer card (item 14): Trust Rating as a single star + score beside the name, bench-specific rating in the existing segment bar after a divider; AI Ready and Working from Anywhere moved into the chip row as chips with ink icons and their tooltips; seniority chip gains a signal-bar icon and tooltip; country chip gains its flag.
- **2026-11-25:** All native `<select>` fields in Performance Log 2.0 replaced with the design-system dropdown (`Dropdown.dc.html`): field-style button + chevron, white panel with 2px #E5E5E5 inset + soft shadow, 14px rows (13px in compact table/chip cells), selected row #F2F2F2 / 600 with a check, closes on outside click, Escape or scroll. Covers Add/Edit action modal, Actions board Owner / Priority / Status, Virtual Bench filter, time zone, internal user role / team / email domain and the manager "Signed in as" switcher.
- **2026-11-25:** Sector / vertical group headings inside criteria and skill lists (profile Skills, Vetting References, Engineer dashboard) are subtitles, not tags: Bricolage 700 12px uppercase, 0.05em tracking, #787878 (same as card subtitles), full-width line, reading "<SECTOR> · AVERAGE n.n" — each sector / vertical carries its own average (never pooled). Inline sector labels beside individual rows keep the white tag.
- **2026-11-25:** Sector and vertical tags (all dashboards) are distinct from skill tags: white fill (#FFFFFF), 1px #E5E5E5 inset ring, Montserrat 500 12px, radius 4px — matching the sector tag on the Performance Reviews tab. Skill tags keep #F8F8F8 / #EDEDED, 11px.
- **2026-11-25:** Manager → Virtual Benches engineer cards: View Profile, Request to Activate and Remove all 45px. View Profile white with black outline (secondary); Request to Activate black (primary, was red); Remove unchanged. **BE/FE:** an existing-product change shipped with the P Log release as an exception.
- **2026-11-25:** Rating 1 colour changed from crimson #BB3D42 to a deeper true red **#C9301F** (bars #C62F1F) — same family as the 2 red-amber #E0662E, clearly the worse score. Hover on review-page rating pills no longer fades between colours (instant switch).
- **2026-11-25:** Rating pills: 1 #BB3D42, 2 #E0662E (new red-amber), 3 #EDAF05, 4 #6ACC5A, 5 #0BC498 — aligned with alert chips (1–2 red, 3 amber, 4–5 green). Applies platform-wide, all historic ratings, including client and reference (vetting) review forms.
- **2026-11-25:** Flag colours refined: a rating that is not getting better but is still 4–5 (e.g. Declined 5 → 4, Slight decline) uses **lime** (#F4F9DA / #4F5E0A), never green. Green is kept for Improving / Top rated. 1–2 red, 3 amber unchanged.
- **2026-11-25:** Alert / flag chip colours, everywhere (Alerts, Clients drivers, Flagged to the manager, review page flags, review cards): rating 1–2 red (#FDECEC / #C0362C), 3 amber (#FFF1E0 / #B4560B), 4–5 green (#EAF7EF / #1B7D44). Colour follows the rating now, whatever the flag type. Supersedes the earlier 1 red / 2 amber / 3 yellow-green mapping.
- **2026-11-25:** Alert flag chips use one colour rule everywhere (Flagged to the manager, Lower than last review, Low ratings, consecutive lows): rating now 1–2 → red (#FDECEC / #C0362C), 3 → amber (#FFF1E0 / #B4560B), whatever the flag type. Pill radius on all.
- **2026-11-24:** Mobile sweep (≤640px). Side panel becomes a fixed bottom tab bar (icons only, 48px targets, scrolls sideways if needed); prototype bar scrolls sideways; profile/review header cards wrap the text column under the photo; dense criteria rows drop the 5-segment bar and keep the figure; filter/sort rows and the Actions header wrap; 11px text steps up to 12px; long chips wrap instead of overflowing. No horizontal page scroll on any dashboard page at 390px.
- **2026-11-18:** "Latest review" chips are blue (#1F5FBF on #EAF1FC, #B9CFF2 ring) on every dashboard, so they are never confused with yellow "Pending approval".
- **2026-11-18:** Flag labels (Declined, Low rating, Low … months running, Needs improvement) are coloured by the rating they describe, matching the rating pills — 1 red (#9E2A2F on #FBEAEB), 2 amber (#7A5300 on #FEF4D6), 3 lime (#4F5E0A on #F4F9DA). Text tones darkened for ≥ 6:1 contrast. Applies to reviews, Client Awareness, CX actions, client drivers and emails.
- **2026-11-18:** Paging rule: changing page on any arrow pager keeps the pager at the same position on screen (no jump when the new page is shorter or taller).
- **2026-11-17:** Side panel never moves on scroll: pinned under the app bar, height = viewport minus bar.
- **2026-11-17:** Card corner radius unified to **12px** platform-wide — top-level cards and every inner card/box (review cards, pending-approval box, alert tables, client tables, CX action cards, empty-state boxes, modal profile row). Chips, fields and buttons stay 4px; segmented tab tracks 10px; tooltips unchanged.
- **2026-11-17:** Hover cards standardised: engineer avatar + name → profile card (avatar, name, email, phone, Based in + flag); manager name/avatar → manager card (avatar, name, email). Client tile (20px rounded square) precedes "Client • Bench" text in list rows. Review cards: client name bold over bench.
- **2026-11-16:** Internal dashboard: when the side panel is collapsed, page content widens on desktop (≥1100px) to max 1520px with 40px gutters; with the panel open it stays at 1184px. Channel & Billing and Engagements (embedded Platform Engine pages, 1240px containers) widen the same way, applied from Performance Log 2.0 only.
- **2026-11-16:** All field placeholders unified: Bricolage 500 at the field's size, #787878 (was a mix of 400/500 and #D3D3D3/#787878). Fields whose placeholder stands in for a selected value ("All engineers") stay #141313.
- 1 Dec 2026: Legal pages revised: no side panel, print button, read-next card, menubar or footer. Tabs are a white active pill with grey inactive text, there is no red text, lists are lettered (a./i.), and the table is open with rules only. Epic SD-3659 (SD-3660, SD-3661).
- 1 Dec 2026: Added public legal pages (Legal Pages.dc.html): /terms-and-conditions and /privacy-policy.
- 13 Nov 2026: Upload your own invoice modal changed to one upload per bench (SD-3657).
- **2026-11-12:** Manager dashboard scoped to the signed-in manager's own client only (channel-related clients no longer shown).
- **2026-11-12:** Tab cards (Clients, Engineers, Alerts, Actions) unified to a 16px vertical rhythm. Side panel order: Performance, Manage V Benches, Channel & Billing, Engagements, Vetting, Managers & Clients.
- **2026-11-12:** Tertiary card/row actions reverted to 35px (height only); filter-row and header actions stay 40px. Removed Support from the internal side panel. Client list meta uses dotted-underline text instead of chips. Added client search under the Clients tabs.
- **2026-11-11:** File created. It captures items 1–13 as decided during the Performance Log 2.0 build, including today's unification of all action buttons to 40px and the side panel.


## Upload your own invoice: one upload per bench (SD-3657)
- **Standard:** the modal lists one upload slot per bench the engineer worked on that period, labelled bench · client · currency. Each slot takes one PDF (under 10MB) and replaces only that bench's generated invoice. Submit needs at least one file.
- **Engine today:** a single "Invoice file" drop zone covering all benches. Copy updated to explain one invoice per bench, each in its bench's currency.


## Legal pages: Terms & Conditions and Privacy & Cookie Policy
- **Standard:** one legal template serves both documents, each at its own URL (`/terms-and-conditions`, `/privacy-policy`, deep links `/<slug>/<section-id>`). Grey #F8F8F8 header band with a LEGAL eyebrow, a 52px Bricolage title and the last-updated date. The document switcher uses the field-style toggle (40px, active = --warning-50 + --warning-border inset). Print is a 40px secondary action. A sticky "On this page" contents list highlights the current section (#F2F2F2 / 700). Body is Montserrat 15px/175%, H2 is Bricolage 26px with a red section number, lettered clauses sit in a 40px gutter with #EDEDED rules, and tables use the 2px #E5E5E5 inset card. Emails and URLs are auto-linked. The page ends with a "Read next" card that links to the other document.
- **Engine today:** Terms and Privacy open only as modals (manager-sign-up, My profile). These pages become the source those modals link to.

- 2026-12-03 — Mobile: trend charts use a compact view (larger type, whole-number axis, fewer x labels, single change chip); pending-review card stacks without dividers, full-width View & Approve Review; pagers centred; manager Performance header no longer clipped; engineer card top padding restored; tooltips on touch devices toggle on tap and close on tap elsewhere.
- 2026-12-03 — Mobile (≤640px): page gutters halved 18 → 9px on every page; criteria sections drop their card frame (hairline divider instead); reference review modal becomes a full-screen sheet; inbox/alert row actions stack full width; Send reminder on alerts opens the required message box; touch tooltips toggle on tap; toasts dock above the bottom tab bar.

- 2026-12-03 — **Platform-wide icon standard (BE/FE note):** the outline info icon (16px circle, 1.4px stroke, "i" glyph, #787878 on light UI) used for tooltips, and the outline padlock icon (14px, 1.5px stroke, #787878) used on locked fields, become THE icons for those purposes across the whole platform (Engineer, Manager and Internal dashboards, profiles, review pages, reference/vetting pages). Every existing tooltip/info icon and lock icon must be replaced with these; no solid-fill variants. SVG source: `Performance Log 2.0.dc.html` (search `aria-label="About these criteria"` for the info icon, `<title>Locked</title>` for the padlock).
- 2026-12-03 — Rating display rule: overall / aggregate ratings (Trust Rating, category averages, client-review and reference averages) use the single star + score. Segmented pills are only for bench-specific ratings and individual review ratings.
- 2026-12-03 — Analytics rating display: Clients tab (Internal) and Manager dashboard Analytics show bench / client performance, so their overall figure and criteria list use pills. Engineer-level views (Internal → Engineers analytics with an engineer, Engineer dashboard Analytics) are the engineer's overall client-review ratings that feed the Trust Rating, so they use the star.
- 2026-12-03 — **Platform-wide stroke & radius standard** (all dashboards): every outlined component — cards, panels, fields, dropdown triggers and panels, filters, toggles, tertiary/outline buttons, chips with outlines, modals' inner cards — uses a **1px #E5E5E5** outline (inset box-shadow or border) and **12px** corner radius. Replaces the previous 2px outline / 4–8px radius. Active toggle and ink outline buttons follow the same 1px weight. Design-system components that ship a 2px border are overridden to 1px / 12px. Update every existing instance in the Platform Engine.


## Platform visual standard (3 Dec 2026) — strokes, corners, hover

Applies to **every dashboard** (Engineer, Manager, Internal) and every page of the Platform Engine. Update all existing instances.

### Strokes & corners
| Component | Outline | Radius |
|---|---|---|
| Cards, panels, modal inner cards, list containers | 1px #E5E5E5 (inset box-shadow or border) | 12px |
| Fields, search bars, dropdown triggers, dropdown panels | 1px #E5E5E5 | 12px |
| Filters / toggles (active: --warning-50 fill + 1px --warning-border) | 1px | 12px |
| Tertiary / outline buttons (35px and 40px) | 1px #E5E5E5 (ink outline buttons: 1px #141313) | 12px |
| Primary (ink fill) and all other buttons, incl. disabled | — | 12px — every button shares one radius |
| Outlined chips | 1px | 12px (pills stay fully round) |
| Design-system components shipping a 2px border | overridden to 1px | 12px |
Replaces the previous 2px outline with 4–8px corners. Avatar-stack white rings (2px #FFFFFF) are intentional and unchanged.

### Hover / focus
- Outlined buttons, dropdown triggers, filters, toggles, clickable cards: outline darkens **#E5E5E5 → #CFCFCF** on hover, 300ms, easing cubic-bezier(0.35,0,0.25,1). Existing fill hovers (#F8F8F8 → #F2F2F2) stay.
- Fields / search bars: #CFCFCF on hover, **#BDBDBD on focus**.
- Ink outline buttons: fill #F2F2F2 on hover.
- Info-icon tooltips show on icon hover/focus only; tooltip blocks never move or lift on hover.
- Disabled controls get no hover state.

### Icons (see also 3 Dec entry)
- Outline info icon (16px, 1.4px stroke, #787878) and outline padlock (14px, 1.5px stroke, #787878) are the only tooltip / locked-field icons platform-wide.

### Ratings
- Overall / aggregate ratings (Trust Rating, category and skill averages, reference ratings): single star + score.
- Pills only for bench-specific ratings and individual review ratings (incl. per-criterion scores inside a bench review).
- 2026-12-03 — Added subtle hover/focus states to every outlined component; consolidated strokes, corners, hover, icons and rating display into the dedicated "Platform visual standard (3 Dec 2026)" section.

- 2026-12-03 — Engineer profile (existing Manager dashboard + public vetted profile): align to Performance Log 2.0 profile — no Skills tab; skills shown under Vetting References (by references) and Performance Reviews (by clients). See HANDOFF-LOG §4a.

- 2026-12-03 — Engineer dashboard Performance, mobile (≤640px): Analytics / Reviews / References tabs share one row (equal widths, 18px); tab-card header wraps with "How it's calculated" full width (40px) under the name; "How it's calculated" modal tightens padding and caps tooltip width to the viewport.

- 2026-12-03 — Tooltip triggers: the filled grey "i" dot is replaced everywhere by the outline info icon (16px circle, 1.4px #787878 stroke, as in Performance Log 2.0). Manager → V Bench page: the divider above "Bench usage per engineer" now sits inside the card's 30px side padding.

- 2026-12-11 — Internal → Engagements: "Download Engineer Invoicing" moves from the page header to the tab row, right-aligned and centred on the Virtual Benches / Work Logs tabs. Internal → Channel & Billing: "Download a Report" moves onto the search row, right of the search bar (40px, same height). On narrow widths (mobile) each wraps onto its own line beneath.
- 2026-12-07 — Design-system dropdown (all dashboards): field triggers 40px, 1px #E5E5E5 inset, 12px corners (open: 1px ink); panel 12px corners, 1px stroke; rows 8px corners. Admin modal fields 40px, buttons 35px (Cancel = tertiary grey), close 35px grey square.
- 2026-12-07 — Internal → Admin table: Edit / Remove always fully visible at every width. Desktop columns: name and email flex (email wraps), Role / Team / Actions size to their content. Stacks into cards at ≤1100px of content width (was 1000px); ≤560px one column with Edit and Remove sharing the row.
- 2026-12-04 — Engineer dashboard Performance, mobile: profile tabs (Analytics · Reviews · References) use the same horizontal scroll strip as the other dashboards (reverts the 3 Dec equal-width row).
- 2026-12-04 — Bench rating on cards (Manager Performance pending + bench cards, Internal Engineers inbox, review headers, alerts, find-a-review): figure only — "Bench rating 4.2", no pill bar. Review scores keep their pills; the bench/engineer pickers keep theirs.
- 2026-12-04 — Lists under the trend graphs (Clients bench engineers, Manager Analytics benches, Engineer Analytics benches, Engineers-tab Analytics benches), mobile (≤640px): two-row layout — avatar + bench/engineer name (with client / trust rating) on row 1; rating pills, score and change on row 2, aligned under the name. No word-by-word wrapping.
- 2026-12-04 — Manager Performance engineer cards, mobile (≤640px): pending-review card and each bench card lay out as client avatar + client name (row 1), bench name on its own line (15px Bricolage 600, no "•"), then "Bench rating" pills + figure beneath (label never wraps). Rest of the card follows unchanged.
- 2026-12-03 — Modal close (×), every modal on every dashboard: 35px square, #F8F8F8 fill, 1px #E5E5E5 inset, 12px corners, 12px glyph, hover #F2F2F2 over 300ms (as on "How it's calculated"). Modal dropdown fields use the 40px field style. Search bars keep the 41px left inset for the magnifier icon.
