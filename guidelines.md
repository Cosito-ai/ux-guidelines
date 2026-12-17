# Cosito UX Guidelines — full text for people and AI assistants

> Source of truth for how every Cosito app looks and behaves (web console and mobile app).
> Human version: https://cosito-ai.github.io/ux-guidelines/ · This file: https://cosito-ai.github.io/ux-guidelines/guidelines.md · Tokens: https://cosito-ai.github.io/ux-guidelines/tokens.json, https://cosito-ai.github.io/ux-guidelines/tokens.css, components CSS: https://cosito-ai.github.io/ux-guidelines/components.css

**For Claude Code / AI assistants:** follow these rules when building or changing any Cosito screen. Use the tokens (never hardcode colors), the components listed below, and the "Where actions go" placement rules. If a request conflicts with these guidelines, say so before building.


One look for every Cosito app: Plant Inspections, Production Formats, Goods Movement, the console and the mobile capture app, on web and on phones. It is built from **Plant Inspections** (`Cosito-ai/plant-inspections-prototype`), whose tokens and `src/components/ui` primitives are the production console's. When this kit and an app disagree, the kit wins; when the kit says nothing, copy Plant Inspections web.

## Why this exists (what the audit found, 17 Dec 2026)

The apps are forks of one codebase: Tailwind config, tokens and almost all `ui/*` primitives are byte-identical across Plant Inspections, Production Formats and Goods Movement. The drift is not between apps. Inside every app there are **three visual systems for the same things**:

| | A · Console (Tailwind + shadcn) | B · `GM` inline-style object | C · Mobile capture app |
|---|---|---|---|
| Where | console, inspections-v2 | `goodsMovementTokens.ts`, GM pages, Production Formats (`pfUi.tsx`) | `mobile/index.html`, `capture.js` (from ux-mobile-test v85) |
| Purple | `#7C3AED` | `#7c3aed` / `#6d28d9` | `#8647E8` / `#6B2FC9` |
| Ink | `#1F2937` | `#20243f` | `#1F1A2E` and `#1A1B2F` |
| Border | `#ECECF1` | `#ece7dd`, `#e3ddd1` | `#EAE6F2` and `#E5E7EB` |
| Success / danger | `#065F46` / `#991B1B` | `#1f8a4c` / `#c0392b` | `#1D9A6C` / `#E5484D` |
| Font | Poppins | Poppins (+ JetBrains Mono) | **Roboto** |
| Icons | lucide-react | lucide-react | **Material Icons** |

And inside system A:

- **756 hand-styled `<button>` vs 355 `<Button>`**; Goods Movement has 201 raw buttons and 2 `<Button>`. Production Formats has its own private Button, Select, Pill and Card in `pfUi.tsx`.
- **Dropdowns:** `CositoSelect` is the standard (109 uses), but native `<select>` remains (HistoryPage, StartFromPaperPage, ManageEquipmentPage, `pfUi.tsx`, `pfPhone.tsx`) and GM uses chip filters.
- **Four modal patterns:** `ui/dialog` (overlay 80% black), raw Radix (40%/30%), hand-rolled `fixed inset-0` divs, and GM inline modals (`rgba(32,36,63,.42)`).
- **1,835 arbitrary font sizes**: 9, 9.5, 10, 10.5, 11, 11.5, 12, 12.5, 13, 13.5, 14, 15, 16, 18, 26px.
- **Control heights don't line up:** Button 40px sits next to Input and Select 44px; call sites override to 28px and 32px.
- **Status chips:** `<Badge>` used 6 times, ~70 ad-hoc chips, 435 raw Tailwind palette classes (`bg-amber-50`, `text-emerald-700`…).
- **Three empty-state components, 22 tables each styled locally, 14 hand-rolled tab bars.**
- Goods Movement alone still has the grid background; the others removed it.
- Production Formats simulates mobile with its own phone (solid violet header, bottom tab bar, 10–12px text, 36px buttons), which does not match the real mobile app.

## The decisions

1. **One token set.** System A's tokens (this kit's `tokens.json`) are the only colors. `GM.*` and the mobile `--Purple/--Ink/--Line…` variables get mapped onto them and then deleted. One UI purple everywhere, web and mobile: `primary` = **#8647E8**, the logo's purple (decided 17 Dec 2026). It replaces the console's #7C3AED and GM's #7c3aed/#6d28d9; hover is `primary-deep` #6B2FC9.
2. **One font: Poppins.** Mobile moves off Roboto. Numbers people measured use tabular numerals.
3. **One icon set: lucide**, 16px on web, 20–24px on mobile, stroke 2. No Material Icons, no emoji.
4. **One component per job.** Use the React primitive from `src/components/ui`; a `className` may set layout (width, margin), never color, radius, height or font size. Private kits (`pfUi.tsx`, inline `GM` buttons) are retired.
5. **One type scale**: 8 web steps, 7 mobile steps (see Typography). Half-pixel sizes are gone: 12.5 → 13 (or 12), 11.5 → 12, 10.5 → 11, 13.5 → 13 or 14. Nothing below 10px.
6. **One modal**: `ui/dialog` / `ConfirmDialog`, overlay at 40% black (`overlay` token). On mobile: bottom sheet.
7. **One status vocabulary** (Badge on web, StatusChip on mobile): OK = success, Review/Partial = warning, Attention = danger, Note = info, Pending = neutral, In progress = primary. State colors appear only in badges, chips and alerts.
8. **Plain cream background** (`background`, no grid) in every app.
9. **One place for Save.** Anything that edits saves top-right (page SaveBar, drawer header, mobile sheet header); a dialog answers bottom-right; a phone sends with one full-width button at the bottom of the review screen. Labels: Save, Discard changes, Save draft, Submit, Finish. Details and the list of screens to fix: **Where actions go**.

## Content and voice

- English UI (this is the product's language), sentence case everywhere: "New route", "Inspection points".
- Buttons are verbs ("Delete route", "Start inspection"), never "OK", "Yes", "Submit".
- Name the plant's own things: equipment, component, inspection point, route, work order. Don't invent synonyms per app ("asset", "item", "check").
- Errors say what to do: "Enter a number." not "Invalid input".
- Numbers carry their unit ("92.4 °C"); empty values show "—".

## Visual foundations

**Color.** Cream `background` (#FAF7F2) behind every page; white `card` for anything that holds content; `inset` for input fills; `border` for every hairline. Purple `primary` (#8647E8) marks the one primary action, the active nav item, selection and focus. `primary-muted` tints icon tiles and selected rows. Never use raw Tailwind palette colors (`amber-50`, `emerald-700`, `violet-100`) or hex in a component.

**Type.** Poppins 400/500/600/700. Web: display 28 (page H1), title 18, subtitle 15, body 14, body-sm 13, caption 12, overline 11 uppercase, badge 10 uppercase. Mobile: m-title 24, m-hero 26, m-value 44, m-header 16, m-body 15, m-meta 13, m-chip 12. Anything tappable on mobile is at least 15px.

**Shape.** `radius-lg` (14px) is the default for buttons, inputs and mobile cards; web cards and tables 18px (`radius-xl`); dialogs and sheets 20px; pills and badges full. No `rounded-[Npx]`.

**Depth.** Cards have no border: `shadow-card` is their edge. Popovers `shadow-popover`, dialogs `shadow-dialog`, the mobile dock `shadow-dock`. No colored glows except the documented hover.

**Sizes.** Controls: 32 (xs) · 36 (sm, filter bars) · 40 (button default) · 44 (inputs, selects; also the minimum touch target) · 48 (lg) · 52 (mobile buttons) · 68 (mobile shutter). In a form row, put the Button at the same height as the Input beside it.

**Spacing.** 4px grid: 4 · 8 · 12 · 16 · 20 · 24 · 32 · 48. Web page padding 24 top / 32 sides; card padding 24; mobile side padding 16.

**Focus.** Every interactive element shows the 4px soft purple ring (`ring-4 ring-primary/15`) on keyboard focus.

## Which component? (the questions that keep coming up)

| I need to… | Web | Mobile |
|---|---|---|
| Save an edit | **SaveBar**, top-right of the page or drawer | Save, top-right of the sheet / top bar |
| Send a record (submit, send inspection) | SaveBar: Save draft · Submit | MobileButton primary, bottom of the review screen |
| Trigger the page's main action | Button `default` (one per view) | MobileButton primary, bottom of screen |
| Trigger a secondary action | Button `outline` | MobileButton secondary |
| Pick one value from a list | **Select** (`CositoSelect`) | **MobileOptionCard** list, or **MobileSheet** |
| …from a long list (> 8) | Combobox (searchable Select) | MobileSheet with search |
| Run an action on a row | ⋯ ghost icon Button → **DropdownMenu** | Swipe or ⋯ → MobileSheet |
| Filter a list by status | **Pill** row (≤ 5 options) or Select `sm` | Chips row |
| Switch views of one object | Tabs | Segmented tabs (44px) |
| Turn a setting on/off now | Switch | Switch |
| Confirm a destructive action | ConfirmDialog | MobileSheet with danger MobileButton |
| Show a status | Badge | MobileStatusChip |
| Show a list of records | Table | InspectionPointCard / list rows |
| Show "nothing here yet" | EmptyState | EmptyState (same parts, 16px padding) |

## Iconography

lucide-react only (already the only library on web). Size 16px in buttons, menus and tables; 20px in dialog headers; 22–24px in mobile bars and the dock. Icon-only buttons always have an `aria-label`. Inspection point types use letter tags (M measurement, C condition, O observation), not icons.

## Logo and mascot

The brand purple of the logo is **#8647E8**, and it is also the UI `primary`. See the Logos and Mascot asset groups for files and rules.

- **Symbol** (`cosito-symbol.png`, flat purple C): app icon, favicon, sidebar, mobile splash.
- **Wordmark** (`cosito-wordmark-purple.webp` on light grounds, `cosito-wordmark-white.webp` on purple or dark): login, PDFs, documents, website.
- **Castor Cosito** (the beaver mascot): onboarding, first-run empty states, "route finished" success, the AI voice assistant's avatar, login and videos. Never in tables, forms, menus or errors; one per screen; on `background` or `card`, not on purple.
- **Retired:** the old gradient C and the "Cosito · AI-Powered Sensors" lockup. "AI-Powered Sensors" is no longer used anywhere; the console's `public/logo.svg` and `public/icon.svg` must be replaced with the files above.


## Where actions go

The same action is always in the same place, in every app. This page decides where. It formalises the rule Andrea set on 1 Nov 2026 in inspections-v2 ("one title per page, never a second Save bar") and extends it to Production Formats, Goods Movement and the mobile app.

### The rule in one line

**Anything that edits saves top-right. A dialog that asks a question answers bottom-right. A phone sends at the bottom.**

### Web

| You are in… | Where the commit action goes | What it looks like |
|---|---|---|
| **A page that edits something** (editor, settings, template, hierarchy, attributes, layout, master list, record) | **SaveBar** in the page header, **top-right**, sticky while you scroll | `[Unsaved changes]  [Discard changes]  [Save]` — status text, outline Discard (only when there are edits), primary Save last |
| **A record that is filled and then sent** (GM record, production format, inspection sheet) | The same SaveBar slot, top-right | `[Save draft]  [Submit]` — draft is outline, Submit is primary |
| **A side drawer that edits** (field editor, reusable items, hierarchy alias) | Drawer header, **top-right**, like a page | `[Discard]  [Save]` |
| **A dialog** (a question or a short form: confirm delete, create group, PO form) | Footer, **bottom-right** | `[Cancel]  [Delete route]` — Cancel outline on the left, the verb on the right |
| **A wizard** (step 1 → 2 → 3) | Footer of each step: Back left, Next right; last step's primary says what it does ("Publish format") | Saving is automatic: an "Auto-saved · 2 min ago" badge sits top-right next to the H1 |
| **One row edited in place** (history, comments, a cell) | At the end of the row | ✓ save · ✕ cancel icon buttons |
| **A switch or toggle** | Nowhere: it saves itself | A "Saved" toast confirms |

Never:
- Save twice on one screen (top **and** bottom), or a second sticky Save bar that appears on scroll.
- Save at the end of a long page, where nobody sees it.
- Save styled as outline. Save is always the primary (purple) button of its bar.
- Page-level actions mixed into the SaveBar. Export, Duplicate, Delete go in the ⋯ menu or to the left of Discard as ghost buttons; New … lives on list pages, not editors.

### Mobile

| You are in… | Where | What it looks like |
|---|---|---|
| **A sheet or screen that edits one thing** (a row card, a photo, a field) | **Top-right of the sheet/top bar**, text button | `Cancel          Edit reading          Save` — same corner as web |
| **Capturing an inspection** | Top bar: ← leaves (asks to confirm); **Finish** text button top-right, next to the recording pill. The bottom dock is only for capture (photo · record · note) | Finish takes you to the review screen; it never sends anything by itself |
| **The review screen / end of a form** | **Bottom**, full-width primary MobileButton, pinned above the safe area | `Send inspection` (one primary). Secondary above it as outline: `Keep recording` / `Save draft` |
| **A confirmation** | Bottom sheet, buttons stacked at the bottom | primary on top, Cancel below |

Why mobile sends at the bottom: on the review screen you read down the list and end at the button, and a full-width 52px button at the bottom is what a gloved thumb hits. Saving an edit, which you do many times, stays top-right as on web.

### One word per action

| Use | Not |
|---|---|
| **Save** | Save changes, Save hierarchy (3), Save route, Save list, Save layout, Save columns, Confirm route, Add and update |
| **Discard changes** (pages) / **Cancel** (dialogs, sheets) | Reset, Back, Close when it throws work away |
| **Save draft** + **Submit** (records) | Save as draft, Finish and submit, Submit inspection |
| **Finish** (mobile capture) → **Send inspection** (review) | Done, back arrow that secretly finishes |
| **Next** / **Back** (wizards), last step = the real verb | Next → on the last step, Save & continue later twice |

A count of pending edits goes in the status text ("3 unsaved changes"), not in the button.

### Screens to fix (from the 17 Dec 2026 audit)

**Plant Inspections (web)**
- Hierarchy builder: Save hierarchy is a raw button in a 5-button toolbar, not sticky, no Discard → use SaveBar.
- Equipment attributes, Before Cosito, Report-style editors: "Cancel" → "Discard changes"; move into SaveBar.
- Route builder and View picker: Save at the bottom of a side panel → SaveBar top-right.
- Custom attribute form, Severity scale card, Correlation note: Save at the end of a section → if it is a page section, SaveBar; if it is a small card, make it a dialog.
- Work order detail: "Save changes" is outline → primary, in SaveBar.
- Sheet review: Save changes in a non-sticky card → SaveBar.
- Reusable items drawer: Save in the footer → drawer header, top-right.
- Legacy wizard: "Save & continue later" twice → remove both, auto-save badge.
- Start-from-paper wizard: outline Save beside Next → remove, auto-save.

**Goods Movement**
- Template editor: header Save **plus** a second sticky Save pill on scroll, no Discard → one sticky SaveBar.
- Field editor drawer: Save + Discard at the top ✓ (this is the drawer pattern).
- Record fill: Save draft + Submit inspection already top-right ✓ → rename to Save draft + Submit.
- Print layout, Master list, Report header: OK in the header; make it sticky and add Discard.

**Production Formats**
- Template editor (edit mode): Save at top **and** bottom → keep top only.
- New template wizard: OK (Back / Next / last step "Save production format" → "Create format").
- Filling a format on the web: Save as draft + Finish and submit at the bottom of a long form → SaveBar top-right: Save draft + Submit.
- Simulated phone: keep the bottom pair, renamed Save draft / Submit.

**Mobile app**
- Default layout (D) has no visible Finish, only a back arrow labelled "Finish" → add Finish top-right; ← only leaves.
- Layouts A–C put Finish in the dock → move to top-right; dock is capture only.
- Unclear-value and Photo sheets put Save at the bottom → top-right, like the row-card sheet.

## Migration order (suggested)

1. **Primitives first** (one PR per app, same diff): set `--primary` to `#8647E8` (hsl 264 78% 59%), `--primary-deep` `#6B2FC9`, `--primary-muted` `#F3EBFE`, `--primary-soft` `#D6C4F9` in `src/index.css`, and `GM.violet`/`violetDeep` to the same; Button gets an `md` size of 44px for forms; `ui/dialog` overlay → 40%; remove the `paper/violet/blue` tones from `CositoSelect` after their call sites move; add the `info` tone to Badge.
2. **Mobile app (system C):** swap its `:root` variables to this kit's values, Roboto → Poppins, Material Icons → lucide SVGs.
3. **Goods Movement + Production Formats (system B):** replace `pfUi.tsx` and inline `GM` buttons/selects/modals with the shared primitives; point `GM.*` colors at the tokens, then delete them.
4. **inspections-v2:** replace native selects, ad-hoc chips and the 14 hand-made tab bars; collapse the three EmptyStates into one; map font sizes onto the scale.
5. Add a lint rule that fails on `text-[`, `rounded-[`, `bg-[#`, raw palette classes and `<select` in feature code.

## Open questions for the team

- Button default stays 40px (toolbars) with a new 44px `md` for forms, or move the default to 44px everywhere?
- Mobile route progress uses green (`success-fg`); web progress uses purple. Keep both meanings (done-ness vs. step) or unify?
- `info` (blue) is new on web; confirm it is wanted, or fold "Note" into `neutral`.


## Components

### Badge

Status of a thing, read-only (`@/components/ui/badge`): pill, 10px uppercase, dot in front.

| Tone | Words (always these) |
|---|---|
| `accept` | OK, Done, Accepted, Active |
| `review` | Review, Partial, Pending approval |
| `reject` | Attention, Rejected, Out of range, Overdue |
| `info` (new) | Note, Measured |
| `neutral` | Pending, Draft, Not started |
| `primary` | In progress, New, Beta (no dot) |

State colors live ONLY in badges, status chips and alerts: never as a button color, a heading color or a card background. The same status uses the same tone in every app, web and mobile.

### Button

The one clickable action on web: `<Button>` from `@/components/ui/button`, never a hand-styled `<button className="bg-… rounded-…">`.

| Variant | Use for | Rule |
|---|---|---|
| `default` (primary) | The action the page exists for: Save, New route, Start | **One per view.** |
| `outline` | Second actions next to the primary: Export, Edit | Default choice when unsure. |
| `secondary` | Neutral actions inside cards | |
| `ghost` | Cancel, icon buttons in table rows, toolbar icons | |
| `destructive` | Delete, Discard, Remove | Soft red fill (`danger-bg`), never solid red. Always behind a ConfirmDialog. |
| `link` | Inline "View history" inside text | |

Sizes: `sm` 36px (filters, toolbars), `default` 40px, `lg` 48px (auth, single-action screens), `icon` 40×40 (needs `aria-label`).

- Labels: verb first, sentence case, 1–3 words ("New route", not "Create New Route" or "OK").
- Icons: lucide-react at 16px, left of the label. No emoji.
- Order in a row: Cancel/secondary on the left, primary on the right.
- Loading: keep the width, swap the icon for `<Spinner>`, disable.

### Card

White surface on the cream background: `rounded-xl` (18px), `shadow-card`, **no border**, padding 24px (16px when dense). Clickable cards lift to `shadow-card-hover`. Title 18px/600; description 13px muted. An `IconSquare` (28px, primary-muted) may lead the title. Never: colored left stripes, gradients, nested cards.

### Combobox

A searchable Select for long lists (equipment, users, timezones, master data). It is `CositoSelect` with `searchable`; use `<Combobox>` when values are not strings (ids). Group options with a section label (area, plant) when the list has a natural grouping.

### Dialog

Modal for a decision or a short form (`@/components/ui/dialog`, `confirm-dialog`). Max 420px (`max-w-md`) for confirms, 560px for forms; `rounded-2xl`, scrim `overlay`.

- Confirm: tone icon in a 40px tinted square, title as a question ("Delete this route?"), one sentence of consequence, optional `inset` note naming the object.
- Footer right-aligned: Cancel (`outline`) then the action, labelled with the verb ("Delete route", never "OK"/"Yes").
- Long forms are pages, not dialogs. On mobile use a bottom sheet.

### DropdownMenu

A list of ACTIONS behind a button, never a list of values (`@/components/ui/dropdown-menu`).

- Trigger: an `outline` or `ghost` icon button with ⋯ (`MoreHorizontal`/`MoreVertical`), `aria-label` "Actions".
- Items: lucide icon 16px + verb ("Edit route"). Destructive items go last, after a separator, in `danger-fg`, and open a ConfirmDialog.
- Max ~7 items. If you need a value picker, that is a Select.

### EmptyState

When a list has nothing yet: centred inside a card, 48px IconSquare, 15px/600 title saying what is missing ("No work orders yet"), one 13px sentence saying when it will appear, and at most one primary Button.

**First-run variant:** when the user has never done this (no routes, no inspections yet), replace the IconSquare with Castor Cosito (`castor-cosito-compact.webp`, 120–160px tall) and make the title an invitation ("Start your first inspection"). Use it once per product area, not for filtered lists that happen to be empty.

### Input

Text and number entry, 44px, `inset` fill that turns white on focus with a 4px soft purple ring (`@/components/ui/input`).

- Label always above (13px, 500), never placeholder-as-label.
- Helper text below in `muted-foreground`; error text below in `danger-fg`, and the field gets `aria-invalid`.
- Numbers a person measured use `type="number"` + `.no-spinner` (no arrows a thumb can nudge).
- Textarea uses the same class, min 88px tall.
- Same height as the Select next to it (both 44px, `md`).

### InspectionPointCard

One inspection point in the mobile checklist: white card, `radius-lg`, 12px padding. Header: type tag (M measurement / C condition / O observation) + component tag + status chip at the right. Name 15px/500, hint 13px muted, captured value 16px/700 tabular. The point being captured now gets a primary outline. Condition options are 36px segmented buttons; the chosen one turns ink (or danger for a bad condition).

### Logo

The three logo files and the ground each one goes on. The white wordmark is invisible on white: it only goes on `primary` (#8647E8), `primary-deep` or a dark photo. Symbol for icons and the sidebar; wordmark for login, PDFs and documents. Never recolor, stretch or add a tagline (the old "AI-Powered Sensors" line is retired).

### MobileButton

Full-width, 52px tall, `radius-lg`, 15px/500. `primary` for the action that sends (Send inspection, Submit): one per screen, pinned at the bottom of the review screen, in reach of the thumb. Saving an edit is not a MobileButton: it is the top-right Save of the sheet, `secondary` (white + border) for the alternative, soft `danger` for discard. Same purple as web: `primary`, #8647E8.

### MobileDock

Bottom capture bar during an inspection: white, top hairline, `shadow-dock`, respects the safe area. Center: 68px round primary shutter (record/capture) with a 5px primary-muted halo. Sides: icon + 12px label (Photo, Note). Nothing else lives here.

### MobileOptionCard

Choosing one item from a short list on mobile (route, equipment, layout): a white card per option, 40px icon tile, 15px title, 13px sub-line, radio at the right. Selected = primary outline + soft tint. Languages and other tiny choices use chips (32px). This replaces dropdowns on phones.

### MobileSheet

Bottom sheet = the mobile dropdown and the mobile dialog. White, top corners `radius-2xl`, grab handle, 16px/700 title, rows at least 48px with the selected one marked by a primary ✓. Opens over the `overlay` scrim; closes on swipe down or scrim tap.

### MobileStatusChip

The mobile form of Badge: 24px pill, 12px/500, sentence case (no uppercase on small screens). Same tones and words as the web Badge table: OK = success, Attention = danger, Partial = warning, Note = info, Pending = muted.

### MobileTopBar

Fixed white bar: 44px back/close icon button, equipment name 16px/700 with route name 12px muted below, and on the right the recording pill (`danger-bg`/`danger-fg`, tabular timer) and the **Finish** text button (primary color, 44px tap area). On edit screens the right slot is **Save**. The back arrow only leaves (with a confirm); it never finishes. Under it an optional sub-bar with "8 of 21" and a 6px progress bar.

### PageHeader

Every web page starts the same: breadcrumb (12px muted, `Org › Plant`), H1 28px/700 (24px on small screens), one muted lead line, and actions on the right (outline first, primary last). Page padding 24px top, 32px sides. One H1 per page.

### Pill

Rounded 32px chips for filters and quick toggles above a list (`@/components/ui/pill`). Selected = `primary` variant; others `outline`. Show the count inside. A row of Pills replaces a dropdown when there are ≤5 options that people switch between often. Not for actions that change data: use Button.

### PlacementMap

Where the commit action goes on each kind of screen. Anything that edits saves **top-right** (page SaveBar, drawer header, mobile sheet header, mobile Finish). A dialog that asks a question answers **bottom-right**. A phone **sends** with one full-width button at the bottom of the review screen. Full rules, labels and the list of screens to fix: the "Where actions go" section.

### Progress

Progress bar: 8px, `muted` track, `primary` fill (on mobile route progress the fill is `success-fg`). Stepper for multi-step wizards: numbered 28px dots, done = primary-muted with ✓, current = primary, next = muted; each step has a 10px uppercase "Step N" and a 13px name.

### SaveBar

Where Save lives on every web page that edits something: the page header, top-right, sticky while scrolling (`inspections-v2/SaveBar.tsx` `SaveControls`, `settings/SettingsSaveBar.tsx`).

Order, left to right: status text ("All changes saved" / "3 unsaved changes" / "Draft") → **Discard changes** (outline, only when there are edits) → **Save** (primary, disabled when nothing changed). For records: **Save draft** (outline) → **Submit** (primary).

- One per page. Never a second Save at the bottom or a second bar that appears on scroll.
- Labels never change per screen: "Save", not "Save hierarchy (3)" — the count goes in the status text.
- Leaving with unsaved changes asks "Discard 3 unsaved changes?".
- Page actions that are not saving (Export, Duplicate, Delete) go in a ⋯ menu to the left of the status.
See the "Where actions go" section for drawers, dialogs, wizards and mobile.

### Select

Pick ONE value from a list: `<CositoSelect>` from `@/components/ui/select`. **The only dropdown for values.** Never a native `<select>`, never a hand-made popover.

Sizes match the control beside it: `md` 44px (forms, default), `sm` 36px (filter bars), `xs` 32px (inside table rows). `row` (40px) is only for the Goods Movement template editor.

Tones: use `default`. `paper`, `violet` and `blue` exist only for legacy editors and must not be used in new screens (they hard-code #e3ddd1, #e0d4fb, #cfe8f7).

- Placeholder "Select…" when empty.
- More than ~8 options → `searchable` (see Combobox).
- ≤5 options people toggle often → Pills or Tabs instead.
- On mobile → Bottom sheet (MobileSheet), not a popover.

### Sidebar

Web navigation (`components/layout/Sidebar.tsx`): 240px white column, Cosito symbol (`cosito-symbol.png`, 32px) + workspace and plant, nav items 40px with lucide icon, active item = `primary-muted` fill + `primary-deep` text. Groups ("SETUP") as 10px uppercase labels. Collapses to an icon rail; on phones it is a drawer over the `overlay` scrim. Every web app (Plant Inspections, Production Formats, Goods Movement) uses this same sidebar.

### Switch

**Switch** = a setting that takes effect immediately (Photo required, Notify supervisor). **Checkbox** = choices inside a form that is saved with a button, or multi-select in a list. Label to the right, 14px. Never use a Switch for "I agree".

### Table

Lists of records on web: white card (`rounded-xl`, `shadow-card`), header row on `inset` with 11px uppercase labels, rows 13px with 12×16 padding and a `border` hairline. Row hover = `inset`. Numbers right-aligned, tabular. Status column = Badge. Row actions = a ghost ⋯ icon button → DropdownMenu at the far right. Name column carries a 12px muted sub-line. No zebra stripes, no vertical lines.

### Tabs

Switch between views of the SAME object (Overview / History / Work orders): segmented control on a `muted` track, 36px. Max 5 tabs. Not for navigation between pages (that is the Sidebar) and not for filtering a list (that is Pills).

### Tooltip

Ink background, white 12px text, `radius-md`. Only to name an icon-only button or explain a truncated value. Never holds information you can't get otherwise (touch devices don't hover).

## Tokens

### color

| token | value | use |
|---|---|---|
| `background` | `hsl(36 33% 97%)` | Page background (#FAF7F2, warm cream) on web and mobile. Never pure white behind a page. |
| `foreground` | `hsl(222 28% 13%)` | Ink. All body text and headings, on background, card and inset. |
| `card` | `#ffffff` | Cards, tables, popovers, dialogs, mobile top bar and dock. Sits on background. |
| `inset` | `hsl(220 14% 98%)` | Resting fill of inputs and selects; hover fill of ghost buttons; quoted/secondary blocks inside a card. |
| `muted` | `hsl(220 14% 96%)` | Neutral badge fill, tab list track, secondary button fill. |
| `muted-foreground` | `hsl(220 9% 46%)` | Secondary text: hints, meta lines, table headers, outline-button label. 4.5:1 on background and card. |
| `border` | `hsl(220 13% 93%)` | Every hairline: card edges, table rows, input borders, dividers. The ONLY border color (no #e3ddd1, #ECE7DD, #EAE6F2). |
| `brand` | `{primary}` | The logo purple. Same value as primary (decided 17 Dec 2026): logo grounds, splash, marketing. |
| `primary` | `#8647e8` | Cosito purple #8647E8, the logo's purple, on web and mobile. Primary button, active nav item, selected state, links, focus ring. White text on it (5.1:1). |
| `primary-deep` | `#6b2fc9` | Hover/pressed of primary; text on primary-muted (badges, selected chips). 6.4:1 on primary-muted. |
| `primary-soft` | `#d6c4f9` | Hover/focus border of inputs and outline buttons; selected-row outline. |
| `primary-muted` | `#f3ebfe` | Tint behind icons (IconSquare), selected rows, primary badges, the current step. |
| `ring` | `{primary}` | Focus ring, always 4px at 10–15% opacity (ring-4 ring-primary/15). |
| `success-bg` | `hsl(152 76% 90%)` | Status: OK / Accepted / Done. Badge and alert fill only. |
| `success-fg` | `hsl(158 81% 20%)` | Text and icon on success-bg; the OK color in progress bars. |
| `warning-bg` | `hsl(48 96% 89%)` | Status: Review / Partial / Pending approval. Badge and alert fill only. |
| `warning-fg` | `hsl(28 80% 28%)` | Text and icon on warning-bg. |
| `danger-bg` | `hsl(0 93% 94%)` | Status: Attention / Rejected / Out of range; destructive button fill; recording pill. |
| `danger-fg` | `hsl(0 70% 36%)` | Text and icon on danger-bg; error messages under fields. |
| `danger-bg-hover` | `#fecaca` | Hover of the destructive button only. |
| `info-bg` | `#e7f0fe` | NEW (from mobile): Status: Note / Info / Measured. Badge and alert fill only. |
| `info-fg` | `#1d4ed8` | NEW (from mobile): text and icon on info-bg. Darker than mobile's #2563EB to keep 4.5:1 on the tint. |
| `overlay` | `rgba(0, 0, 0, 0.4)` | Scrim behind dialogs, sheets and the mobile sidebar drawer. |

### spacing

| token | value | use |
|---|---|---|
| `space-1` | `4px` | Icon-to-label gap inside badges. |
| `space-2` | `8px` | Gap between buttons; between chips; inside list rows. |
| `space-3` | `12px` | Mobile card padding; gap between form fields in a row. |
| `space-4` | `16px` | Mobile screen side padding; web card padding (dense). |
| `space-5` | `20px` | Gap between stacked form fields. |
| `space-6` | `24px` | Web card padding (default); gap between cards. |
| `space-8` | `32px` | Web page side padding; gap between page sections. |
| `space-12` | `48px` | Empty-state vertical padding. |

### radius

| token | value | use |
|---|---|---|
| `radius-sm` | `8px` | Dropdown items, thumbnails, small tags. |
| `radius-md` | `10px` | Small buttons (sm), xs selects, IconSquare, menus. |
| `radius-lg` | `14px` | Buttons, inputs, selects, mobile cards and mobile buttons. The default. |
| `radius-xl` | `18px` | Web cards and tables. |
| `radius-2xl` | `20px` | Dialogs, mobile hero card, bottom sheets (top corners). |
| `radius-full` | `9999px` | Pills, badges, chips, avatars, switch. |

### size

| token | value | use |
|---|---|---|
| `control-xs` | `32px` | Dense in-row controls (Pill default 32, select xs). |
| `control-sm` | `36px` | Filter bars and toolbars: Button sm, Select sm. |
| `control-md` | `40px` | Button default, icon button. |
| `control-lg` | `44px` | Input and Select md in forms. Also the minimum touch target on any device. |
| `control-xl` | `48px` | Button lg: auth pages and single-action screens. |
| `mobile-cta` | `52px` | Full-width mobile buttons (primary and secondary). |
| `mobile-shutter` | `68px` | The round capture/record button in the mobile dock. |
| `mobile-max-width` | `480px` | Mobile layout column width; centred on larger screens. |

### shadow

| token | value | use |
|---|---|---|
| `shadow-card` | `0 1px 3px rgba(0,0,0,0.04)` | Every card and table at rest. Cards have no border: this shadow is their edge. |
| `shadow-card-hover` | `0 1px 3px rgba(0,0,0,0.04), 0 8px 24px rgba(134,71,232,0.06)` | Clickable card on hover. |
| `shadow-popover` | `0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -4px rgba(0,0,0,0.1)` | Dropdown menus, select lists, tooltips. |
| `shadow-dialog` | `0 1px 3px rgba(0,0,0,0.04), 0 24px 60px rgba(134,71,232,0.10)` | Dialogs and the auth card. |
| `shadow-dock` | `0 -6px 18px rgba(31,26,46,0.06)` | Mobile bottom dock and bottom bars. |

### type

Family: Poppins, system-ui, -apple-system, sans-serif

| style | size/line | weight | use |
|---|---|---|---|
| `display` (Web) | 28px/34px | 700 | Page title (h1), one per page. 24px below md breakpoint. |
| `title` (Web) | 18px/26px | 600 | Section and card titles, dialog titles. |
| `subtitle` (Web) | 15px/22px | 600 | Row titles, sidebar workspace name, list item names. |
| `body` (Web) | 14px/20px | 400 | Default text, inputs, buttons, table cells. |
| `body-sm` (Web) | 13px/18px | 400 | Dense tables, helper text, dropdown items. Replaces 12.5px and 13.5px. |
| `caption` (Web) | 12px/16px | 500 | Meta lines, breadcrumbs, timestamps, small buttons. Replaces 11.5px. |
| `overline` (Web) | 11px/16px | 600 | UPPERCASE section labels (sidebar groups, table headers, form groups). |
| `badge` (Web) | 10px/14px | 600 | UPPERCASE text inside Badge only. Nothing else goes below 11px. |
| `m-title` (Mobile) | 24px/29px | 700 | Screen title on start/summary screens. |
| `m-hero` (Mobile) | 26px/30px | 700 | The one inspection point on screen (one-at-a-time mode). |
| `m-value` (Mobile) | 44px/44px | 700 | A measured number being captured. Tabular numerals. |
| `m-header` (Mobile) | 16px/22px | 700 | Equipment name in the top bar. |
| `m-body` (Mobile) | 15px/22px | 500 | Inspection point names, list rows, button labels. Mobile minimum for anything tappable. |
| `m-meta` (Mobile) | 13px/18px | 400 | Hints and sub-lines. Replaces 12.5px. |
| `m-chip` (Mobile) | 12px/16px | 500 | Chips and status pills. Replaces 11.5px. |
