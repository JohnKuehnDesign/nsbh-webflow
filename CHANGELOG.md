# Changelog

Versions are jsDelivr release tags. The live site only moves when the version in
the Webflow custom code is updated by hand.

Note: jsDelivr strips the leading `v` from semver tags. Tag `v1.0.1` is served
at `@1.0.1`.

## v1.32.0 — 2026-12-04

### Added

- **Menu row on the map.** Chips can sit in groups: `data-map-tag-group` on a row's
  wrapper (`amenity`, `menu`). A shop must carry every chosen tag across both rows to
  be highlighted (AND). Each `tag-clear` inside a group clears only that group; one
  outside any group clears everything (`map-embed.js`).
- **Dimming.** While any tag is chosen the viewport carries `.is-tag-highlighting` and
  shop dots that do not match fade to `--map-marker-dim-opacity` (default `0.35`).
  They stay clickable and come back on hover, focus and while their card is open.
  `!important` because MapLibre writes an inline opacity (`map-embed.css`).
- **Cards skip the Menu row.** Chips inside `[data-shop-card-tags="off"]` drive the
  map highlight but never show on a card (`shop-card.js`).

### Changed

- **Tag pages load per tag.** `loadTags(options, slugs?)` reads only the given tags'
  pages and caches each one; the map reads the chosen tags' pages, a card only the
  pages of the chips that show on cards. A page that fails is tried again next time.
  A chip pressed while pages are loading wins over the earlier press.

### Designer (Beef Map page)

- Highlight section: the amenity row gets `data-map-tag-group="amenity"` and its
  Shop Tags list a Tag Group = Amenity filter. A duplicate becomes the Menu row:
  Tag Group = Menu Category filter, `data-map-tag-group="menu"`,
  `data-shop-card-tags="off"`.
- Already live: the card templates component's hidden Shop Tags list is filtered
  Tag Group = Amenity, and the inline-card templates hide non-amenity items
  (see README "Inline cards").

To deploy: on the Beef Map page (Page settings → custom code), bump `map-embed.css`,
`shop-card.js` and `map-embed.js` to `@1.32.0`, set the Seafood and Bowls Shop Tags
to ready, then publish. The Fall and Spring Guides can stay on their `shop-card.js`
version (no chips there); bumping them only trims which tag pages a card reads. Ship the script
with the Menu row: the older `shop-card.js` would show menu chips on map cards.

## v1.31.0 — 2026-12-03

### Added

- **Things to Do key follows the switch.** `[data-map-element="legend-destinations"]`
  (the key in each legend) is hidden while the destinations switch is off and shows
  when it is on (`map-embed.js` + `map-embed.css`), so the legend never names dots
  that are not on the map. The switch is off by default.

### Designer (Beef Map page, staging)

- The Things to Do key in both legends (on the map, and under it on phones) carries
  `data-map-element="legend-destinations"`.
- The phone status line is plain text again (not a `locate-chip`): it sits right under
  the Use my location button, so a tap there set the place by accident. Only the chip
  on the map is a button.
- The address field reaches the row's right edge, in line with Clear. Webflow adds an
  empty div to every form once the page loads (its Cloudflare spam check), and the form's 0.5rem gap was applied
  before it too. The form has no gap now; the button keeps 0.5rem with a margin
  (`map-location_button`).

To deploy: on the Beef Map page, bump `map-embed.js` and `map-embed.css` to `@1.31.0`
(page custom code), then publish.

## v1.30.0 — 2026-12-03

### Added

- **Location chip.** `[data-map-element="locate-chip"]`, the "Your location is not set"
  box on the map (`map-embed.js`). While nothing is set, or after a problem, the whole
  chip is a button that asks the browser for the visitor's place, as the locate button
  does (`role="button"`, Tab stop, Enter and Space). Once set it reads "Your location:
  Beverly, MA" (`data-map-location-prefix` + the place). The chip carries
  `data-map-location-state` (`unset`, `locating`, `set`, `error`) and the classes
  `is-locating`, `is-set`, `is-error` and `is-action` for Designer. Every `locate-chip`
  on the page is wired; the attribution lift and width cap apply only to the one over
  the map (`data-map-chip-inset`, set by the script).
- **Legend on the map.** `[data-map-element="legend-inset"]` becomes a map control,
  bottom-right, 10px above the attribution (`map-embed.js` + `map-embed.css`).
- **Chip stays clear of the attribution and legend.** While the open attribution
  would cover the chip (small desktop, phone), the chip sits above it (`is-lifted`) and
  drops back when it closes; the chip never runs under the legend, wrapping instead.
- `data-map-locate-error-text` and `data-map-locate-unavailable-text` for the two
  browser-location messages.

### Changed

- Every `[data-map-element="locate"]` is wired, not only the first, and every
  `locate-status` is written (each keeps its own Designer text for "not set").
- Browser-location messages now point below the map: "Couldn’t get your location. Enter
  an address below." (was "Could not get your location. Enter an address instead.").
- `data-map-location-label` defaults to "Current position" (was "Your location", which
  would read "Your location: Your location" in the chip).
- `locate-status` gets `aria-live="polite"` when Designer has not set one.

### Designer (Beef Map page, staging)

- Chip bottom-left on the map (`map-location_chip`, combo `is-action` for cursor, hover
  and focus ring), plain text: "Your location is not set" until set.
- Legend inset (`map-legend_inset`) with the dots stacked (`map-legend-keys-inline
  is-stacked`), left-aligned.
- Under the map, one line at 1280px and up and on tablet (label above it from 992 to
  1279px and on phones): "Show My
  Location", the "Use my location" button (`map-location_button`, the chip's look with a
  small crosshair), the address field (2.5rem tall) and Clear, 1rem
  from the field as Search is from the search field. On phones the chip and the legend
  inset are hidden: a phone-only legend (`map-legend-keys-inline is-mobile`) sits under
  the map, Clear moves beside the label (as in the settings panel), and a plain status
  line (`map-location_status`, a second `locate-status`) sits under the controls. Clear
  sits outside the form now, in a small form of their own
  (`map-location_form-block` / `map-location_form`, form name "Map Location"). The Show
  My Location group left the settings panel.
- The phone status line is wrapped in a second `locate-chip` (`map-location_status`,
  combo `is-action` for the cursor and focus ring), so tapping "Your location is not
  set" asks the browser, as on the map.
- The address field and its form grow to fill the line, pushing Clear to the right
  edge at every width (`map-location_form-block` and the field's combo: flex-grow 1).
- Green location pin: the crosshair sat about 1px low (the SVG was inline, on the
  text baseline). `my-location_svg` is now `display: flex`.

To deploy: on the Beef Map page, bump `map-embed.js` and `map-embed.css` to `@1.30.0`
(page custom code), then publish.

## v1.29.0 — 2026-12-03

### Added

- **`?shop=` map link.** Opens one shop's card, as picking it from the suggestions does
  (`map-embed.js`). Takes the shop's CMS slug (`?shop=110-roast-beef-haverhill`,
  case ignored) or its display name or Name in full (`?shop=110 Roast Beef`,
  `?shop=Kelly's Roast Beef (Revere)`). A name two shops share matches neither: the
  plain map opens with a console warning. Comes first: a link with `?shop=` ignores
  `?place=`, `?near=` and `?region=`.
- **`?near=` takes a shop slug.** Same lookup as `?shop=`, after the town and region
  names, so a town or region still wins and anything unmatched is looked up as before.

### Unchanged

- Typed searches (the slug match is for links only), `?place=`, `?region=`, `&r=`.
- `webflow/map-link-embed.html` still adds only `place`, `near` or `region`.

To deploy: on the Beef Map page, bump `map-embed.js` to `@1.29.0` (page custom code,
before `</body>`), then publish.

## v1.28.0 — 2026-12-02

### Added

- **"Beefs near here" links.** URL parameters that open the Beef Map already searched
  (`map-embed.js`). The page scrolls to the map unless the visitor has already scrolled.
  - `?near=<text>`: the text goes in the search box and runs as if typed and Enter
    pressed, but strictly: a region, town (with shops) or shop name typed in full is
    picked; anything else is looked up and shows every shop within the radius ("6 shops
    within 10 mi of Rockport"). The lookup adds ", MA" when the text has no state, ZIP
    or comma (`data-map-near-state`, empty turns it off), and tries the bare text if
    that finds nothing.
  - `?region=<slug>`: selects the region, as its button does.
  - `?place=<destination slug>`: turns the Things to Do dots on, marks that dot and
    measures the radius from its own coordinates, with its name as the label. No lookup.
  - `&r=<miles>`: sets the radius first; only a value the radius select offers.
- **Link builder for CMS templates** (`webflow/map-link-embed.html`, Webflow only, not
  served from jsDelivr). Its own HTML Embed in the Global Styles component. A wrapper
  with `data-map-link="place|near|region"` and `data-map-link-value` (bound to a CMS
  field) adds the parameter to every link inside it that points at `/beef-country-map`.
  Wired on the Destinations Template (Plan your visit buttons: new R2 Button "Beefs
  near here", value = Slug) and the Towns Template general CTA (value = Name).
- `launch-audit/map_link_params_check.mjs` (outside this repo): 18 link cases.

### Unchanged

- Typed searches behave as before (the strict matching is for links only).

To deploy: on the Beef Map page, bump `map-embed.js` to `@1.28.0` (page custom code,
before `</body>`), then publish. `shop-card.js` and `map-embed.css` stay where they are.

Tested 2026-12-02 against staging with the local file swapped in: Rockport (no shops),
Beverly (town with shops), Cape Ann (as text and as `?region=`), Newburyport, MA,
Topsfield Fair, `&r=5` and `&r=25`, an unknown slug, and the nine general-CTA towns.

## v1.27.0 — 2026-11-30

### Added

- **Distance on the phone map chip.** Once the visitor sets a place, the chip shows the
  same "X.X miles away" flag as the card: the shop template's
  `[data-map-slot="distance"]` element (`shop-card_distance-flag`), cloned and placed in
  front of the chip, so the popup's content box sets it on the chip's top edge, 1.75rem
  in. Hidden until a place is set; filled and cleared by the existing popup-open and
  `refreshDistances` paths. No Designer change.
- `shop-card.js`: `NSBHShopCard.distanceFlagHtml(kind)` returns the template's flag on
  its own (hidden).

### Unchanged

- Desktop card, region-list and guide cards, and the full card the chip opens.
  `map-embed.js` with an older `shop-card.js` (no helper) shows the chip without a flag.

To deploy: on the Beef Map page, bump both `shop-card.js` and `map-embed.js` to
`@1.27.0` (page custom code, before `</body>`), then publish. Other pages can stay on
their current `shop-card.js`.

Tested 2026-11-30 against staging with local files swapped in
(`launch-audit/map_chip_distance_check.mjs`, 15 checks): phone and desktop, place
set/cleared with a chip open, breakpoint rebuild, chip → modal, old `shop-card.js`.

## v1.26.0 — 2026-11-28

### Changed

- consent.js can load async. Head code puts a 3-line inline stub first: a style that
  keeps `[data-consent="banner"]` hidden until consent.js decides, and a
  `window.nsbhConsent` stub whose `on()` queues callbacks. consent.js runs the queued
  callbacks when it arrives. As a blocking script on a second origin it held first
  paint ~750 ms on mobile PSI (2026-11-28). It still works as a plain blocking script
  with no stub (1.15.0 head code).
- Webflow embeds (not served from this repo): the merch script defers the Shopify SDK
  for the Merch CTA Polaroids until they're near the screen or the visitor first taps or
  presses a key (cart visitors and /merch still load it right away). It drops the hidden
  stash card image (no more `_550x825` duplicates) and sizes the Polaroid photo to its
  displayed width. PostHog: surveys off; replay starts on the first scroll, tap or key press.

To deploy: replace the consent `<script>` in Site settings → Head code with the stub +
async tag from `webflow/site-analytics.html` (Block A), then publish.

## v1.25.0 — 2026-11-18

### Changed

- shop-card.js: Order now follows the Order Link field alone. It used to show only
  when the shop had no Website; now a shop with both shows Visit site and Order now,
  and a shop with a Website and no Order Link shows no Order now. Agreed with the
  client 2026-11-17. No CMS changes: a shop that wants its website as its order page
  gets the same URL pasted into Order Link.
- Shop card design (Webflow, not this repo): Visit site is a text link beside
  Directions and Call now, in the component and the three inline copies
  (Destinations, Regions, Log post). The inline templates' head code drops the rule
  that hid Order now beside a real Visit site link; the empty-link rule stays.

To deploy: publish the Designer changes and bump `shop-card.js` to `@1.25.0` on The
Map, Fall Guide and Spring Guide (Before `</body>`). The bump and the publish go out
together: the old script with the new design would still hide Order now for shops with
a website.

## v1.24.0 — unreleased (2026-11-17)

### Changed

- places.js: finds the cards by `.places_list.w-dyn-items` (falls back to the first
  `.w-dyn-items`), so a Regions Collection List in the same section no longer gets
  taken for the cards. Same on the fetched pages.
- places.js: rebuilds the phone `<select>` region options from the chips (order and
  labels), keeping its "all" option. The Regions CMS Sort Order now drives both.

To deploy: the native chip row (Regions Collection List, `data-places-filter` bound
to Slug) must be in the Destinations Index, then bump the script embed there to
`@1.24.0`. Publishing the chip row with `@1.19.1` breaks the filter.

## v1.23.4 — 2026-11-11

### Changed

- Map shop chip now clones a `[data-map-template="chip"]` element built in Webflow
  (`map-chip_*` classes, `data-map-chip` on the button, `data-map-slot` name and town),
  so its look is edited in Designer. With no template, the popup falls back to the full
  card.
- Map dots: `--map-marker-size` from 1rem to 1.5rem.

To deploy: publish the template first, then bump `map-embed.css` and `map-embed.js`
on the map page together.

## v1.23.3 — 2026-11-11

### Changed

- Map popup close: floats just above the card's top right corner, matching the shop
  modal's close (36px, 1px border, no shadow).
- Search settings on tablet and phone: the close is now a small "Done" button, since
  settings apply as they're tapped. The panel's large top right corner radius is gone.

To deploy: bump `map-embed.css` and `map-embed.js` on the map page together.

## v1.23.2 — 2026-11-11

### Changed

- Map shop chip: the name is back in the heading font over the muted town, and the
  expand control is a full-height panel in the active tag chip colors. CSS only.

To deploy: bump `map-embed.css` and `map-embed.js` on the map page together.

## v1.23.1 — 2026-11-11

### Changed

- Map shop chip: name first, town underneath in the Shops by region type, and a square
  expand button matching the Search settings button.

### Fixed

- Popup caret: drawn with `clip-path` instead of a border triangle, and overlaps past
  the card's border, so no line shows across it. Applies to every popup card.
- A two-line name no longer leaves the chip off center from the caret.

To deploy: bump `map-embed.css` (map page head) and `map-embed.js` (map page footer).

## v1.23.0 — 2026-11-11

### Added

- Map, 767px and below: a shop's popup is now a small chip (town, name, expand icon)
  instead of the full card. The whole chip is a `[data-shop-card-open]` trigger, so
  `shop-card.js` opens the full card in the same modal as the region lists and guide
  chips. Things To Do keep their popup card. Popups rebuild when a rotation crosses
  the breakpoint. The zoom buttons now only step aside for a full card.

### Changed

- Seasonal Guides, tablet and phone: tapping anywhere on a closed Live panel opens it.
  An open panel still closes only from its chevron.

To deploy: bump `map-embed.css` (map page head), `map-embed.js` (map page footer) and
`seasonal.js` (hidden embed in the Seasonal Guides component). `shop-card.js` is
unchanged and can stay on its current version.

## R2 Hero image anchor tester — 2026-11-08 (inline embed, no release tag)

- Added `webflow/hero-anchor-test-embed.html`, made by the same script. When
  `data-anchor-test` has a value, it overrides both anchors with a dashed outline.
  This only happens on the Designer canvas (`html.wf-design-mode`); published pages
  ignore it. It sits in a second embed next to the first, in the R2 Hero component and
  on the Destinations Template. `hero-anchor-embed.html` is unchanged.
- The phone anchor now has CMS fields on Regions and Destinations (see README).

## R2 Hero image anchor — 2026-11-08 (inline embed, no release tag)

- Added `webflow/hero-anchor-embed.html`, generated by
  `tools/hero-anchor/make-hero-anchor-embed.py`. CSS only: it maps the hero image's
  `data-anchor` / `data-anchor-phone` values to `object-position`. It accepts "X Y" in
  percent (0–100, `%` optional) or words (`top`, `bottom-left`, `left top`), and
  anything empty or unreadable falls back to center. The phone value applies at 767px
  and below.
- Pasted into two Code Embeds (class `hero-r2_anchor-css`): one in the R2 Hero
  component, one on the Destinations Template, whose hero is an unlinked copy. The
  props and CMS fields that feed the attributes are listed in the README. Live on
  staging; John published.

## v1.22.0 — 2026-11-08

### Added

- PostHog, behind the same consent as GA4. `webflow/site-analytics.html` Block A has a
  third script that replaces the plain PostHog snippet: PostHog loads only while
  analytics is on. Decline (or Global Privacy Control) means it never loads; declining
  mid-page opts it out (no more events or session replay) and removes its `ph_`
  cookies and storage; Got it from Cookie Settings turns it back on. Session replay
  masks form inputs.

### Changed

- `src/analytics/analytics.js`: sends `shop_click` (`link_type`, `shop_id`,
  `shop_name`) to PostHog as well as GA4. GA4 events are unchanged; PostHog gets
  `shop_click` only (its insights filter on `link_type`). Sent by beacon, since the
  click may leave the page.

### Unchanged

- Every other file, `consent.js` included (head code keeps `@1.15.0`). To ship: swap
  the PostHog snippet in Head code for the new script, and move the footer
  `analytics.js` line to `@1.22.0`.

## v1.21.0 — 2026-11-08

### Added

- `src/guide-menu/guide-menu.js` + `guide-menu.css`: the floating section menu on the
  seasonal guides (991px and below; Figma 9657:1285). It copies the page's "In this
  guide" contents nav into a fixed dropdown that appears when the first numbered
  section reaches the top and leaves after the last one. The closed bar shows the
  current section ("03 Farms") with a chevron; opening it lists every section over a
  scrim with the current one highlighted. A row scrolls to its section, closes the
  list and moves focus there; Escape and the scrim close it. It sits below the R2 Nav
  pill bar while that bar shows. The script loads the CSS from the same version.

### Unchanged

- Every other file. To ship: add one line to the Before </body> code of the Fall and
  Spring Guides:
  `<script defer src="https://cdn.jsdelivr.net/gh/JohnKuehnDesign/nsbh-webflow@1.21.0/src/guide-menu/guide-menu.js"></script>`

## v1.20.2 — 2026-11-05

### Fixed

- `shop-card.js`: on desktop, a shop card opened from a link near the right side of
  the window slid left over its own link (every Fall and Spring Guide chip, and the
  right-hand column of Shops by region). The card now opens beside the link on the
  right when it fits, else on the left, still overlapping the link by half a rem so
  the pointer can cross into it. If neither side fits, it opens below the link (or
  above). Phone and tablet modals are unchanged.

### Unchanged

- Every other file, including `map-embed.js` and `map-embed.css`, is the same as
  v1.14.4. To ship: on the map page move the head CSS link and both footer scripts
  from `@1.14.4` to `@1.20.2` (versions stay matched); on the Fall and Spring Guides,
  move `shop-card.js` to `@1.20.2`.

## Guide FAQ static content support — 2026-11-04 (Webflow only)

- Reuse Guide FAQ on For Shop Owners through a Questions slot and a **Use FAQ field**
  toggle (on by default for existing CMS instances). Static questions use the same
  `data-faq-source` hook, styles, and v1.20.1 interaction.
- Add Standalone component variants for FAQ and Note band spacing; no new CSS classes
  or script release. The nine existing owner questions, paragraphs, and links are preserved.

## v1.20.1 — 2026-11-04

### Changed

- Keep only one answer open per R2 Guide FAQ. The first opens on load; opening
  another question closes its siblings, including keyboard activation. Separate
  FAQ sections remain independent, and the active answer can be collapsed.

## Guide FAQ style isolation — 2026-11-04 (inline embed, no release tag)

- Scope R2 accordion styles to `data-faq` and clear inherited legacy gradients,
  rounded borders, coral icon color, and flex-row answer layout. Preserve CMS text,
  headings, and native details/summary interaction.
- Match the Figma item padding, question/answer gap, full-width answers, and exact
  plus/minus SVG exports. Add no Webflow classes.
- Hide only the style embed marked `data-faq-code` to remove an extra flex gap.
  The existing one-third/two-thirds column ratio is preserved.
- Source: `webflow/guide-faq-styles.html`; installed inline in Guide FAQ. No script
  change, CDN version switch, or agent publish.

## Destination intro Preview refinement — 2026-11-04 (inline embed, no release tag)

- Hide only the embed marked `data-destination-code`, replacing script-parent hiding
  that could target a different wrapper in Designer Preview. Preview cause remains
  unverified until checked in Designer.
- Preserve John's shared `text-rich-text` About class and remove intro-specific About
  paragraph/heading overrides. No CMS copy was edited.

## Destination intro staging fixes — 2026-11-04 (inline embed, no release tag)

- Use data attributes for generated list labels, values, and formatted state.
- Hide the inline embed wrapper to prevent an extra flex gap; align the visit card's
  first-row padding with Figma and enforce hidden state on an entirely empty intro.
- Document four required wrapper hooks. In Webflow, remove three empty placeholder
  blocks that had added extra gaps around the About copy and glance heading.
- Intro only; no Shopify or shop-card code changes. Agent publishes nothing.

## Destination intro rollout — 2026-11-04 (inline embed, no release tag)

- Added the R2 Destination intro style/script source in `webflow/destination-intro-embeds.html`.
- About the Place, Plan Your Visit, and At a Glance are editable rich-text fields.
  Lists support variable row counts, first-bold labels, automatic numbering, links,
  and empty-section hiding. Original CMS fields and draft states are retained.
- Existing Shopify section and nearby shop cards remain; an R2 static Merch CTA is
  placed beside the Shopify reference pending integration. Nothing published.

## v1.20.0 — 2026-11-04

### Added

- **`src/faq/faq.js`: accordion for the R2 Guide FAQ** (Log post template). Wraps each
  H3 question in the FAQ Rich Text and its answer in `<details>`/`<summary>`, first item
  open. The title comes from its own CMS field; a leftover H2 in the rich text is
  removed (used as the title only if that field is empty). Answers stay in the DOM for the FAQPage
  schema. Loaded by a hidden embed inside the component.

## v1.19.1 — 2026-11-04

### Fixed

- **`places.js`: "Show more destinations" no longer jumps to the top of the section.**
  The button is an R2 Button link to `#places`, and Webflow's same-page smooth
  scroll caught the click. The handler now stops the click from reaching it, so
  the page stays put and focus moves to the first new card.
- `webflow/places-index-embeds.html`: the Eyebrow sits inline with the chips
  (`.places_filter-main > .eyebrow_component { width: auto }`); the script embed
  loads `@1.19.1`.

### Changed

- **Wording: "destinations", not "places".** The count reads "30 destinations"
  ("1 destination"), and the button label (set in Webflow) is "Show more destinations".

## v1.19.0 — 2026-11-03

### Added

- **`src/places/places.js`: region filter and load more for the R2 Destinations
  Index** (Things to Do). Hides Webflow's pagination, fetches the remaining list
  pages in the background, then filters by region (chips, the phone select, or
  `?region=<slug>`) and reveals 12 places at a time with a count and an
  `aria-live` status. "Show more places" moves focus to the first new card.
- **`webflow/places-index-embeds.html`**: source for the component's three embeds
  (filter controls, styles, script tag).

## v1.18.0 — 2026-11-03

### Added

- **`src/seasonal/seasonal.js`: behavior for the R2 Seasonal Guides.** Opens the
  current season's panel (`data-current` on the section, matched to each panel's
  `data-season`) when the row scrolls into view; on desktop, hover or keyboard focus
  opens a panel and leaving the row returns to the current season; on tablet and
  phone, the chevron button toggles a Live panel (`aria-expanded` kept in sync). It
  only adds and removes `is-open`; the styles are in the component's style embed.
  Loaded by a hidden embed inside the component.

## v1.17.2 — 2026-11-03

### Changed

- **`region-map-v5.svg`: BOSTON label** is smaller (70, was 84) and centred further
  right, so it clears the Greater Boston edge and runs a letter into the water.
- `webflow/regions-section-embed.html` loads `@1.17.2`.

## v1.17.1 — 2026-11-03

### Fixed

- **`region-map-v5.svg`: town lines no longer double up.** Neighbouring towns don't
  share exact edges in the source, so stroking each town drew two offset white lines
  with a sliver of colour between them. Town fills now keep a seam stroke in their own
  colour (as in v4), and a separate outline layer on top draws each town edge once,
  1px wide at any map size (`vector-effect: non-scaling-stroke`). The file grows from
  123 KB to 237 KB (the outline layer repeats the town paths).
- `webflow/regions-section-embed.html` loads `@1.17.1`.

## v1.17.0 — 2026-11-03

### Added

- **`webflow/region-map-v5.svg`: map-only Regions map for the R2 Regions section.**
  The title block and the in-map legend are gone (the heading and legend rows are
  Webflow HTML beside the map now), and so are the region names on the map. Town
  outlines are white, the BOSTON label uses the Eyebrow style, the background is the
  R2 Ground colour, and the viewBox is cropped to the map and ocean. Region links and
  hover/focus dimming are unchanged.
- `webflow/make-region-map-v5.py`: rebuilds v5 from v4, so the change is repeatable.

### Unchanged

- `region-map-v4.svg` is untouched. The archive site and anything still on the old
  embed keep loading v4 from commit `fc194b6`.
- Every other file is the same as v1.16.0.

## v1.16.0 — 2026-11-02

### Added

- **`src/nav/nav.js`: scroll and menu behavior for the R2 Nav component.** Adds
  `is-visible` to the pill bar on scroll up past the hero, and `is-open` to the phone
  and tablet menu from either menu button. The menu works as a dialog: Escape and the
  close button close it, focus stays inside and goes back to the opener, page scroll
  is locked, and it closes on widening to desktop. The pill stays shown while it holds
  keyboard focus, and fades without sliding under Reduce Motion. Hooks are
  `data-nav-r2="bar|open|menu|close"`; see the README.
- `webflow/site-nav.html`: the Site settings footer line. Replaces the old inline
  logo-shrink script, which targeted `.navbar_logo-link` and matches nothing on the
  site any more.

### Unchanged

- Every other file is the same as v1.15.0; `consent.js` and `analytics.js` can stay on
  `@1.15.0`, and the map and guide pages on `@1.14.4`.

## v1.15.0 — 2026-10-23

### Added

- **`src/consent/consent.js`: our own cookie consent, replacing Finsweet Cookie
  Consent.** Opt-out (the client's call, 2026-10-23): analytics is on unless the
  visitor clicks Decline or their browser sends Global Privacy Control. One category,
  so no Preferences modal: the footer Cookie Settings link reopens the banner, which
  then says whether analytics is on and marks the current button (`is-current`).
  Decline stops GA on the current page (`ga-disable-<ID>`), removes the `_ga` cookies,
  and keeps gtag from loading on later pages. Banner hooks are `data-consent="..."`
  attributes; see the file header.
- `webflow/site-analytics.html` Block A rewritten around `nsbhConsent.on()`: delete the
  Finsweet script and the old `type="fs-cc"` gtag block when pasting it.

### Changed

- `analytics.js`: header comment only (opt-out). Same behavior as v1.14.4.

### Unchanged

- `shop-card.js`, `map-embed.js`, `map-embed.css`: same as v1.14.4; the map and guide
  pages can stay on `@1.14.4`.

## v1.14.4 — 2026-10-23

### Removed

- **`destination_click`.** The map's destination card has one button, Explore, which
  opens the Hub's own destination page. GA4 already counts that as a page view with
  the map as referrer, so the event only duplicated it. Destination cards keep their
  `data-track-*` attributes; `analytics.js` ignores them.

### Unchanged

- `shop-card.js`, `map-embed.js`, `map-embed.css`: same as v1.14.3.

## v1.14.3 — 2026-10-23

### Added

- **Slug as the stable shop / destination key.** Every event now also carries
  `shop_id` or `destination_id`: the CMS slug, read from `data-track-id` on the card.
  A slug stays put when a Name is edited (a prime mark swapped for an apostrophe), so
  counts never split. `shop-card.js` sets `data-track-id` from `data-id`; static cards
  bind it to Slug in Designer. Missing → `(not set)`.

### Changed

- **`data-track-name` is the shop's Name, not its Display Name.** Display Name repeats
  across a chain's locations (124 unique for 163 shops on staging); Name carries the
  town. Matches the static Destinations Template cards. Falls back to Display Name
  when a source has no `data-name`.

### Unchanged

- `map-embed.js`, `map-embed.css`: same as v1.14.2.

## v1.14.2 — 2026-10-23

### Added

- **`shop_website` key event.** A Visit Site click also sends `shop_website` (with
  `shop_name`). Most shops show Visit Site as their main link, and Order Now only
  replaces it for shops with no website, so both count as key actions. Directions
  stays a plain `shop_click`.

### Unchanged

- `shop-card.js`, `map-embed.js`, `map-embed.css`: same as v1.14.0.

## v1.14.1 — 2026-10-23

### Added

- **Key events sent directly.** An Order click also sends `shop_order`, a Call click
  also sends `shop_call` (both with `shop_name`), next to the usual `shop_click`.
  GA4's no-code "Create an event" only triggers on `page_view` and `form_submit`, so
  it can't derive these from `shop_click`'s `link_type`; both are registered in GA4
  "with code" and marked as key events.

### Unchanged

- `shop-card.js`, `map-embed.js`, `map-embed.css`: same as v1.14.0.

## v1.14.0 — 2026-10-23

### Added

- **GA4 click tracking.** New `src/analytics/analytics.js`, loaded site-wide: one
  capture-phase listener for `click` and middle-click that sends `shop_click`
  (`link_type`, `shop_name`) or `destination_click` (`link_type`, `destination_name`)
  when a `[data-track-link]` inside a `[data-track-card]` is clicked. Does nothing
  while `window.gtag` is missing, so it sends nothing before consent.
- `shop-card.js` marks every card it builds: `data-track-card` (shop / destination)
  and `data-track-name` on the card, `data-track-link` on each filled button
  (directions, call, website, order; the destination link is `explore`). Map popups,
  guide popovers and region lists all get them.
- `webflow/site-analytics.html`: gtag behind Finsweet (`type="fs-cc"`,
  `fs-cc-categories="analytics"`), with `debug_mode` on `*.webflow.io` only so
  staging stays out of reports; plus the footer tag for `analytics.js`.

### Unchanged

- `map-embed.js` and `map-embed.css`. Card markup and behaviour are the same apart
  from the new attributes.

## v1.13.0 — 2026-10-15

### Added

- **Order button when a shop has no website.** The shop template can hold a second
  link button marked `data-map-slot="order"`, filled from `data-order-link` (bound to
  **Order Link**). It shows only when `data-website` is empty; with a website, Visit
  Site shows and the order button is removed; with neither, both are removed. Same
  http(s)-only check as the other links.
- Shop lists and the map's hidden shop items take `data-order-link` (14 attributes).

### Unchanged

- `map-embed.js` and `map-embed.css` are the same as v1.11.0. A template without the
  order button behaves exactly as v1.12.0.

## Rollout, no release — 2026-10-13

No code change; the site still loads `@1.12.0`.

- **Fall and Spring Guides** load `shop-card.js@1.12.0` and place
  `shop-card-template_component`. Their Nearby Beef Shops chips are
  `data-shop-card="source"` items with 11 bound attributes (no `data-lat`/`data-lng`)
  and sr-only description/address. The old per-chip popovers (Fall 34, Spring 53) and
  each page's inline popover script are gone. Fall page HTML 167.5 KB → 144.0 KB.
- **Destinations Template** shop cards restyled in Webflow to the template design
  (static markup, no script): Region / Town, address row, template tags, and
  Directions / Call Now / Visit Site in place of Order Now. Page head hides buttons
  whose CMS link is empty.
- Site head comment names `shop-card-template_component` (was `card-templates_component`).
- README: where cards come from per page, optional lat/lng, binding through the MCP,
  "Inline cards (Destinations Template)".

## v1.12.0 — 2026-10-12

### Added

- **Cards show tags on pages without a map.** `shop-card.js` also reads tag icons and
  names from a hidden Shop Tags list marked `data-shop-card="tag"` (with `data-slug`)
  inside the card templates component. The map's filter chips still count; the first
  element per slug wins.
- **`data-shop-card-premium`** on the shop template sets the premium seal (`all`,
  `cms`, `none`) for every page. It wins over the map's `data-map-premium`.
- README: "Adding cards to a page" checklist.

### Unchanged

- `map-embed.js` and `map-embed.css` are the same as v1.11.0.

## v1.11.0 — 2026-10-12

### Removed

- **The list-item popup fallback.** Popups come only from the shared card in
  `shop-card.js`; without it the popup shows the place's name. Gone with it:
  `data-map-popup-omit`, `data-map-omit="popup"`, `data-map-popup-actions`,
  `data-map-directions-label`, `data-map-order-label`, and the generated
  Directions / Order Now buttons with their `--map-action-*` variables.
- **List sync.** Hovering or clicking a hidden list item no longer drives the map,
  and opening a dot no longer scrolls its list item into view. The list it served
  is hidden. The open dot still gets `.is-active`.

### Changed

- Page head code: removed the CSS rules for `.map-item_show-modal`,
  `.cms-map-popup-card .map-item_wrapper` and the active list item outline.

## v1.10.0 — 2026-10-12

### Added

- **`src/shop-card/shop-card.js`**, the shop card on its own. It builds a card from
  the `[data-map-template="shop|destination"]` template, fills the tags row and the
  distance flag, and opens cards from list links. It loads before `map-embed.js` on
  the map page and alone on other pages. API: `window.NSBHShopCard`.
- **Region lists use the template card.** A Collection Item marked
  `data-shop-card="source"` and carrying the shop's data attributes, with its link
  marked `data-shop-card-open`, opens one shared popover built from the template:
  hover beside the link on desktop, full screen on tap below 992px. The 163 hidden
  per-shop popovers and the inline footer script (Block 2b) go away; on staging that
  is about 5,000 fewer elements and about 280 KB less HTML.
- Keyboard: the list popover opens on Enter with focus in the card; Escape returns
  focus to the link. The card is a named `role="dialog"`.
- The list cards show the distance flag once a place is set on the map.

### Changed

- `map-embed.js` no longer builds cards, loads tag pages or measures card
  distances itself; it calls `shop-card.js`. Without it the popup falls back to a
  clone of the list item, as before templates existed.
- The visitor's place is handed to the card with `setOrigin`. Card distances use a
  built-in haversine (same result as Turf); Turf still runs the radius search.

## v1.9.0 — 2026-10-11

### Added

- **Region boundary overlay.** Pressing a region tints its shape on the map (Harbor
  Blue, `#35798c`, 20% opacity, with a thin outline) and fits the camera to the shape
  instead of to its dots. The tint sits under the map's labels; pressing the region
  again, Clear (`region-clear`) or choosing a region in the search suggestions all go
  through the same path. Only the pressed region is drawn.
- `src/map/regions.geojson` (62 KB, about 15 KB gzipped): the five region shapes, keyed
  by region slug. It is fetched on the first press, or when a region button is hovered
  or focused, so nothing is added to first paint. If the file cannot load, the region
  fit falls back to the dots as before.
- Config: `data-map-region-color` (default `#35798c`), `data-map-region-opacity`
  (default `0.2`; `0` turns the overlay off), `data-map-region-shapes` (default: the
  file beside the script).
- `tools/regions/` rebuilds the shapes from MassGIS town boundaries and the town to
  region list taken from the Towns CMS collection.

## v1.8.1 — 2026-10-11

### Added

- **The GPS button names the place.** After it sets the pin, one Nominatim reverse
  lookup replaces "Your location" in `locate-status` with "Town, ST" (the ZIP when there
  is no town). If the lookup fails or is slow, the plain label stays.

## v1.8.0 — 2026-10-11

### Changed

- **The address field beside Use my location no longer refocuses the map.** It, and the
  GPS button, now set the visitor's own place only: a pin on the map, the
  `locate-status` text and a distance flag on the cards. The camera stays put and the
  radius search is not run. Clear (`locate-clear`) forgets the place only; it no longer
  clears the search bar's results.
- The status for a location lookup now shows in `locate-status`, not `search-status`.

### Added

- **Location pin:** a clone of `[data-map-template="location"]` is drawn at the place
  (a plain dot when the template is missing).
- **Distance flag on cards:** `data-map-slot="distance"` / `"distance-text"` in the shop
  and destination templates, e.g. "4.2 miles away", hidden until a place is set.

## v1.7.5 — 2026-10-11

### Fixed

- **Escape closes a card opened with a mouse click.** A click leaves focus on the page,
  not the dot, so the key never reached the card. Escape on the map or the bare page
  now closes the open card; Escape in a field or the suggestions is unchanged.

## v1.7.4 — 2026-10-11

### Fixed

- **Closing a card with Escape no longer reopens the search suggestions** when focus
  returns to the search input.

## v1.7.3 — 2026-10-11

### Fixed

- **The suggestion list closes after an address search** (it stayed open over the map).
- **A shop name typed in full wins on Enter** even when longer names contain it
  ("110 Roast Beef" no longer ties with "Route 110 Roast Beef").

### Accessibility

- **Map dots leave the tab order** (they stay clickable). Tab now goes search, map,
  settings instead of through every dot. Shops are reachable by keyboard through the
  search suggestions and the list below the map.
- **Cards opened from the keyboard** (the search, or Enter on a dot with a screen
  reader) take focus, so Directions, Call and Visit are reachable. Escape or the
  close button closes the card and returns focus to the search or the dot.
- **Search, Clear, Use my location and Reset links** get `role="button"` and respond to
  Space as well as Enter.

## v1.7.2 — 2026-10-11

### Changed

- **Enter no longer picks a place on a partial match.** Typing "Boston" used to pick
  Greater Boston. A region or town is now picked only when typed in full or when the
  text starts exactly one place name; text that only matches shop addresses (a town
  outside the CMS, a ZIP) goes to the address search. Shops matched on name still
  open (one) or keep the list open (several). This replaces the digit rule.
- **Up to 25 shop suggestions** (was 5), scrolling inside the list.

## v1.7.1 — 2026-10-11

### Fixed

- **Shops with a number in the name** ("110 Roast Beef") now act as suggestions on
  Enter. Text with a digit still goes to the address search, unless a region, town
  or shop name matches it.

## v1.7.0 — 2026-10-11

### Added

- **Search suggestions.** The search input is now a combobox: regions, then towns
  that have shops, then shops matched on name or address (five of each at most),
  with keyboard support and a screen-reader count. A region press goes through the
  region button, a town fits its shops, a shop opens its card. Enter with no row
  highlighted picks a place hit, opens a lone shop hit, keeps several shop hits in
  the list, and sends no hits, or any text with a digit, to the address search as
  before. Needs the `suggest`, `suggest-list` and `suggestion` template markup from
  the README; without it search stays address-only.

## v1.6.19 — 2026-10-11

### Changed

- **Shops outside a tag choice no longer get `is-tag-dim`.** The class was set on every
  non-matching dot but carried no style, so it is gone. Highlight is unchanged
  (`is-tag-match`); the class can come back with a rule if dimming is wanted later.

## v1.6.18 — 2026-10-11

### Added

- **Tag names on the shop card.** Put `data-map-slot="tag-name"` on the text element
  inside the card's `data-map-slot="tag"` element; each tag shows its own name from
  the matching panel chip. With no tag-name element the tags stay icon-only and carry
  the name as an accessible label and hover title instead.

## v1.6.17 — 2026-10-11

### Fixed

- **Chips start unpressed.** On load every region button and tag chip is set to
  not-pressed, so an `is-active` combo left on a button in Designer (to preview the
  pressed look) no longer shows on every button until the first click.

## v1.6.16 — 2026-10-11

### Added

- **`is-active` on pressed chips.** Tag chips and region buttons get an `is-active`
  class together with `aria-pressed`, so the pressed look is a Designer combo class
  (`map-UI_chip-button` + `is-active`). The code no longer paints a redwood background
  on pressed chips.

### Changed

- **Highlight glow is mint.** Matching dots get a very light green ring
  (`--map-marker-highlight-ring`, `#e6faef`) and a mint glow (`--map-marker-highlight`,
  `#7ddfae`).
- **An open card sits above every dot.** `.maplibregl-popup` has `z-index: 2`, above
  highlighted dots (`z-index: 1`).

### Fixed

- **Card tag icons no longer depend on a class name.** The icon is the SVG the chip
  holds, whatever its wrapper is called, so renaming `shop-tag_svg-embed` in Designer
  no longer empties the card's tags.

## v1.6.15 — 2026-10-11

### Changed

- **Tag highlight is a green ring and glow, not a fade.** Shops that carry every
  chosen tag get a green ring and glow (`--map-marker-highlight`, default `#2f9e5b`)
  and sit on top. Other dots are no longer faded; `is-tag-dim` is still set on them
  as a hook but has no style.

## v1.6.14 — 2026-10-11

### Added

- **Tag highlight.** The Highlight chips (`[data-map-element="tag"]`, each with
  `data-slug` bound to the Shop Tag's slug) toggle `aria-pressed`; shop dots that do
  not carry every chosen tag fade back (`is-tag-dim`). `tag-clear` drops them all.
  No match shows the empty-text status.
- **Tags in the shop popup.** The card's `data-map-slot="tags"` row is filled when the
  popup opens: one copy of its `data-map-slot="tag"` element per tag, with the icon
  and name copied from the chip with the same slug. Hidden when the shop has no tags.
- **Where the shop-to-tag link comes from.** A multi-reference cannot bind to an
  attribute, so each Shop Tag's page lists its shops in hidden Shops lists
  (`[data-map-element="tag-shop"]`, `data-id` = shop slug; a second list starting at
  item 101 covers tags with more than 100 shops). The script fetches those pages once,
  on first use, from `data-map-tag-page-path` (default `/shop-tags/`).

## v1.6.13 — 2026-10-10

### Added

- **"My Current Location" shows the place.** `[data-map-element="locate-status"]`
  keeps whatever text it has in Designer ("Not set") until a place is chosen with
  "use my location": the GPS button shows `data-map-location-label` (default
  "Your location") and a typed address shows what was typed. Locate Clear, or a new
  search from the search bar, puts "Not set" back.

### Changed

- **The results status can carry placeholder text in Designer.** On the published
  page `[data-map-element="search-status"]` starts empty and is filled with search
  results. The stylesheet hides it until the script has emptied it, so the
  placeholder never flashes.
- A new radius, Reset and Clear keep the "My Current Location" text in step with the
  place the radius is measured from.

## v1.6.12 — 2026-10-10

### Added

- **Regions Clear.** `[data-map-element="region-clear"]` deselects the region and
  flies the map back to the view of everything, matching the Clear links on
  Highlight and Use My Location.

## v1.6.11 — 2026-10-10

### Added

- **Region buttons work.** `[data-map-element="region"]` (with `data-slug`) flies the
  map to that region's dots and marks the button `aria-pressed`. Pressing the active
  one again returns to everything.
- **"Show Things To Do" switch works.** `[data-map-element="destinations-toggle"]`
  hides only the destination dots (open destination cards close with them). It is
  keyboard operable (Space or Enter). Searches and region fits leave destinations
  out while it is off, and the "N shops within…" count is shops only.
- **Use My Location.** `locate` asks the browser for a position only when pressed,
  `locate-input` looks up an address on Enter, and `locate-clear` forgets the place
  and shows everything again. Both fields measure the radius from the same place as
  the search bar.
- **Radius Reset.** `[data-map-element="radius-reset"]` puts the radius back to the
  default.
- Pressed and off states for the region buttons and the switch, driven by the ARIA
  attributes (Designer cannot style on them).

### Changed

- **The default radius is shown.** Every radius `<select>` starts on
  `data-map-search-radius` (set it to `10` on the map div) while the list keeps its
  ascending order. The search bar's select and the panel's select now move together,
  and changing the radius re-applies to the place already found instead of looking
  it up again.
- **An option with an empty value still works.** Its miles come from its label
  ("10 miles"), so it no longer reads as `NaN`.

## v1.6.10 — 2026-10-10

### Changed

- **Popup width is relative to the map, not the screen.** `data-map-popup-max-width`
  now defaults to `min(30rem, calc(100% - 2.5rem))`. On a phone the card leaves
  1.25rem on each side, enough for the close circle that overhangs its corner by
  1rem, so the circle is no longer clipped by the map edge.
- **Zoom buttons step aside on phones.** At 767px and below, the +/- control fades
  while a card is open (it collided with the card's close circle) and returns when
  the card closes. Pinch zooms on touch.

## v1.6.9 — 2026-10-10

### Added

- **Settings panel opens.** At 991px and below, the settings button
  (`data-map-element="quick-picks-open"`) opens the panel
  (`data-map-element="quick-picks"` form's `.w-form` wrapper) as a dialog:
  backdrop, a close button, focus moves in, Tab stays inside, Escape / backdrop /
  close dismiss it and focus returns to the opener, page scroll is locked while
  open, and `aria-expanded`, `aria-controls` and `role="dialog"` are kept in sync.
  Growing past 991px closes it and restores the desktop column. The panel is only
  hidden once JavaScript has tagged it, so it stays visible without JS.

### Changed

- **Popup cards use their own designed width.** `data-map-popup-max-width` now
  defaults to `min(30rem, calc(100vw - 3rem))` instead of 320px, so the three shop
  buttons (Directions, Call Now, Visit Site) sit on one row and only wrap under the
  tags when there is no room.

## v1.6.8 — 2026-10-10

### Added

- **Premium seal.** `data-map-premium` on the map div: `all` (default, the seal
  shows on every shop card), `cms` (only shops marked Premium; the hidden item
  holds a `[data-map-field="premium"]` element whose visibility is bound to the
  Premium switch, because a switch cannot bind to an attribute), or `none`.

### Changed

- Reference head-code block rewritten for the current design: removed the rules
  for list-item cards that the templates replaced (`.map-item_show-modal`, the
  popup card padding, the active list outline).

## v1.6.7 — 2026-10-10

### Fixed

- **Broken image on destinations with no Featured Image.** An empty CMS image falls
  back to the asset the hidden element was created with, and the script treated
  that as a real photo. Webflow marks the empty case with `w-dyn-bind-empty`, which
  the script now checks; `data-map-placeholder` (the fallback asset id) is a second
  check. With no image, the slot and its wrapper are removed.

## v1.6.6 — 2026-10-10

Includes everything in v1.6.5.

### Changed

- **Close button is a circle on the card's corner.** A white 32px circle centred on
  the card's top-right corner point, in the cut-out of the rounded corner, so it
  never overlaps anything inside the card (the premium badge). Variables:
  `--map-popup-close-inset` (default half the size, negative), `-bg`, `-shadow`,
  `-hover-bg`, `-radius`.

### Added

- **Destination images.** An image field cannot bind to an attribute, so the hidden
  destination item carries `<img data-map-field="image">` bound to Featured Image.
  Its `src` and alt go onto the template's `data-map-slot="image"`. With no image,
  the slot and its empty wrapper are removed.

## v1.6.5 — 2026-10-10

Includes everything in v1.6.4.

### Fixed

- **Caret hidden under the card's shadow.** MapLibre puts the popup tip before the
  card in the DOM and leaves it unpositioned, so the card and its large drop
  shadow painted over it. The tip is now positioned with `z-index: 2` and nudged
  up 1px to overlap the card edge. Its colour is `--map-popup-tip-color`
  (default white, matching the card).

## v1.6.4 — 2026-10-10

Includes everything in v1.6.3.

### Changed

- **Clicking a dot centres the card.** The map flies to the dot and the card
  opens centred in the map, with the dot just below it. The offset is measured
  from the real card height, so a taller card sits correctly without tuning, and
  the dot is kept inside the map on short maps. A non-zero
  `data-map-focus-offset` still overrides the measured value. Clicking the dot
  of an open card closes it and leaves the camera alone. Honors
  `prefers-reduced-motion` (no flight).
- **Card stays above the dot.** The popup anchor is fixed to the bottom, so the
  card no longer flips below the dot while the map is moving.
- List-row clicks use the same behavior.

## v1.6.3 — 2026-10-10

### Fixed

- **Close button hidden under the card.** The shop card has its own `z-index: 1`
  and painted over MapLibre's absolutely positioned close button, hiding it and
  swallowing the click. The button now has `z-index: 2`.
- **Dots announced as "Map marker".** MapLibre sets that label when a marker is
  added, replacing the place name. The name is now applied after the marker is
  added.

## v1.6.2 — 2026-10-10

Popups are built from static card templates instead of the list items.

### Added

- **Template cards.** `[data-map-template="shop"]` and `[data-map-template="destination"]`
  blocks hold one designed card each, marked `data-map-card`, with fields marked
  `data-map-slot`. The popup clones the card and fills the slots from data
  attributes on the hidden Collection Item (`data-name`, `data-display-name`,
  `data-region-name`, `data-town-name`, `data-description`, `data-address`,
  `data-phone`, `data-website`, `data-google-map-link`, `data-directions-link`).
  Empty values remove their slot. With no template on the page the old
  list-item clone still runs.
- **Marker names.** The marker's accessible name comes from `data-display-name` or
  `data-name`.

### Not yet filled

Tags, the premium seal, destination images and nearby shops have no data source on
the hidden items, so those slots are dropped from the popup.

## v1.6.1 — 2026-10-10

Shop-icon pins replaced by centered dots: Redwood for shops, Harbor Blue for
items with `data-map-kind="destination"`. Popup offset default 18 -> 14.

## v1.6.0 — 2026-07-21

Popup presentation fixes, all three visible in the card.

### Fixed

- **No focus ring on the Directions link when a popup opens.** MapLibre's
  `focusAfterOpen` is on by default and moves focus to the first focusable
  element, which is the first link in the card. Now off. Verified against a
  control: with it on, `document.activeElement` is the Directions anchor; with it
  off, focus stays on `body`.

  This is a mild accessibility trade — keyboard users are no longer moved into
  the popup on open. Set `data-map-popup-focus="true"` to restore it.

- **No more double edge around the card.** The popup shell drew its own white
  background, 12px radius and drop shadow, and the cloned card drew its own on
  top — two nested boxes. The shell is now chrome-less by default
  (`--map-popup-bg: transparent`, radius `0`, shadow `none`, padding `0`), so the
  card's Designer styling is the only edge. `overflow` on the shell also changed
  from `hidden` to `visible`, which was clipping the card's own drop shadow.

  Restore a styled shell by setting the `--map-popup-*` variables if a card ever
  has no styling of its own.

- **Bigger close button, sitting inside the card.** Was 16px in a 21×26px box at
  the very corner — which was out in the shell padding that no longer exists.
  Now 24px in a 32×32px target, inset 4px, with a hover background. Driven by
  `--map-popup-close-*` variables.

### Head-code block (re-paste required)

- Adds inner padding on the popup card (`.cms-map-popup-card .map-item_wrapper`),
  since the shell no longer supplies any. Scoped to the clone, so list rows keep
  their tighter spacing.

## v1.5.0 — 2026-07-21

Stops the component fighting the card styling set in Webflow. The popup is a
clone of the Collection Item and carries its Designer classes, but several rules
here out-specified them.

### Fixed

- **MapLibre's typography no longer leaks into the card.** MapLibre sets its own
  font stack on the map container; the popup lives inside it, so a cloned card
  inherited Helvetica Neue 12px instead of the site's type. The container's font
  is now reset to `inherit`, and MapLibre's own controls/attribution are pinned
  back to 12px so they stay the size the library expects.
- **The card root is no longer restyled.** `display: block`, `font: inherit`,
  `color: inherit` and the padding were all overriding Designer. The rule is
  gone; only a `max-width: 100%` image guard remains. Popup padding moved to
  `.maplibregl-popup-content`, so the card keeps whatever padding it has in
  Designer.

### Changed — head-code block (re-paste required)

- Dropped the rules that were overriding Designer: `font-weight: bold` on the
  popup, `text-decoration: none; color: inherit` on card links (this was what
  flattened the Directions / Order Now link styling), the card `max-width`, and
  the image margin/radius.
- **Popup-only content is now hidden in the list instead of revealed in the
  popup.** Previously `.map-item_show-modal` was Display: None in Designer and a
  head-code rule forced it back with its own flex/gap, dictating layout. Now the
  wrapper is styled freely in Designer and hidden only in the list copy via
  `[data-map-element="item"]:not(.cms-map-popup-card)` — the popup clone is the
  only copy carrying that class, so it goes untouched.

  **Action needed:** remove Display: None from `.map-item_show-modal` in
  Designer, or it stays hidden everywhere.

## v1.4.0 — 2026-07-21

### Added

- **`data-map-focus-offset`** — pixels to drop the focused pin below the map's
  vertical centre when flying to it from a list click, so a tall popup card has
  room above instead of running past the bottom of the frame. Defaults to `0`,
  which keeps the previous dead-centre behaviour.

  Sizing it: a card needs about `card height + 18px popup offset + padding` of
  space above the pin, and a centred pin only has half the map height. On this
  site (320px map, 134–168px cards) a centred pin has 160px against the ~190px a
  tall card wants — hence the clipping. `70` clears it on both the mobile and
  desktop map heights.

### Known, not addressed

- Clicking a marker directly doesn't recentre the map, so a pin near the top or
  bottom edge can still open a clipped card. Popups already anchor-flip to sit
  above or below the pin depending on room, but neither side fits when the pin is
  hard against an edge. Fixing it means panning the popup into view on open,
  which risks fighting MapLibre's own anchor recalculation — deferred until it
  actually bites.

## v1.3.0 — 2026-07-20

### Added

- **Pin image from a Webflow element.** An Image element tagged
  `data-map-element="marker-image"` (Display: None) has its `src` read on load
  and used as the marker icon, then stays hidden. Lets the pin be set from the
  Asset Manager with no URL-pasting. The `data-map-marker-image` attribute and
  `NSBH_MAP_CONFIG.markerImage` still take priority.

### Fixed

- **Mobile horizontal scroll.** The map's flex-item ancestor had the default
  `min-width: auto`, so it refused to shrink below the map canvas's pixel width
  and pushed the page wider than the phone screen. The component stylesheet now
  sets `min-width: 0; max-width: 100%` on the viewport, and the head-code block
  adds `min-width: 0` to the site's `.map_panel` flex ancestor. `map.resize()` is
  also called once on load as insurance for containers whose width settles after
  init.

## v1.2.0 — 2026-07-20

### Added

- **`data-map-cooperative-gestures`.** Requires a modifier to zoom or pan the
  map — two fingers on touch, ctrl/⌘+scroll on desktop — so a plain scroll or
  one-finger drag passes through to the page instead of being captured. This is
  the fix for a map embedded mid-page; `data-map-scroll-zoom="false"` only
  covered the desktop wheel and did nothing for one-finger touch.

### Changed

- Cooperative gestures and `scroll-zoom="false"` don't compose: the former gates
  the scroll-zoom handler behind a modifier and needs it enabled, the latter
  disables it. When both are set, cooperative gestures wins — scroll-zoom is
  forced back on and a warning is logged — so the gesture hint never tells users
  to ctrl+scroll while nothing happens.

## v1.1.0 — 2026-07-20

### Added

- **Marker styling as attributes.** `data-map-marker-image`, `-size`, `-color`
  and `-active-scale` on the map div write the matching CSS custom properties
  inline. Webflow's style panel has no field for setting a custom property, so
  the variables alone weren't reachable from Designer. A bare URL is wrapped in
  `url("…")`; a complete CSS value is passed through.
- **Directions and Order Now links in the popup.** Built from CMS fields bound
  as data attributes on the Collection Item: `data-google-map-link` with
  `data-directions-link` as the fallback, and `data-website` for Order Now. Both
  open in a new tab with `rel="noopener noreferrer"`. A link is dropped when its
  field is empty; the whole bar is dropped when both are.
  Only `http(s)` URLs are accepted — CMS fields are free text and a
  `javascript:` URL would execute on click. Rejected values log a warning.
- **Popup omissions.** `data-map-popup-omit` takes a CSS selector, defaulting to
  `.map_town-name` so the town no longer repeats above the address that already
  contains it. Elements can also be tagged `data-map-omit="popup"` directly,
  which survives class renames. An invalid selector warns instead of throwing.
- `data-map-popup-actions="false"`, `data-map-directions-label` and
  `data-map-order-label`.

### Changed

- A present-but-empty config attribute is now honored as written rather than
  treated as unset, so blanking `data-map-popup-omit` in Designer omits nothing
  instead of silently reverting to the default.
- Corrected the marker icon URL in the stylesheet. It pointed at an older
  upload of `PhMapPinFill.svg` copied from a stale local snippet; it now matches
  the asset the live page uses.

## v1.0.1 — 2026-07-20

No code change. `v1.0.0` is unusable: files were requested from the CDN within
seconds of the tag being pushed, before jsDelivr had built its file index for
that version, and the resulting 404s were negative-cached. `map-embed.js`
resolved but `map-embed.css` and `README.md` did not. Re-tagged to get a clean
version namespace.

Lesson for future releases: after pushing a tag, wait a minute or two before
requesting any URL at that version. A premature request poisons the cache.

## v1.0.0 — 2026-07-20

First GitHub-hosted release. Behavior on the page is unchanged from the Webflow
asset-hosted version it replaces.

### Changed

- Moved hosting from a Webflow asset `.txt` upload to GitHub + jsDelivr, pinned
  to a release tag. Previously each edit produced a new asset URL that had to be
  pasted back into the footer code; the URL is now stable within a version.
- Extracted every hard-coded value into a config layer: `data-map-*` attributes
  on the map div, with a `window.NSBH_MAP_CONFIG` fallback. Defaults reproduce
  the previous behavior exactly. See README for the full table.
- Split the CSS. The repo stylesheet now covers only the runtime-injected marker
  and popup DOM; site-side styles moved into the Webflow head-code block where
  they can be edited without a release.
- Marker and popup appearance now driven by CSS variables so Webflow classes can
  override them.

### Added

- `data-map-filter-mode="filter"` — hides non-matching markers and list items on
  a radius search. The previous behavior (re-fit the map, hide nothing) is kept
  as the default, `highlight`.
- `data-map-scroll-zoom="false"` — stops the map capturing page scroll.
- `data-map-nav-control="none"` — hides the zoom buttons.

### Fixed

- Removed the `User-Agent` header from the live geocoding request. Browsers
  forbid scripts from setting it on `fetch`, so it never left the page — the
  previous README's claim of UA-policy compliance for the live search was wrong.
  The Node backfill script, which can set it, is unaffected.
- Documented that radius search did not actually filter anything in the shipped
  version, contradicting the old README.
- `fitToMarkers` now returns early on an empty item list instead of building an
  empty bounds object.
