# Cosito UX Guidelines — full text for people and AI assistants

> Source of truth for how every Cosito app looks and behaves (web console and mobile app).
> Human version: https://cosito-ai.github.io/ux-guidelines/ · This file: https://cosito-ai.github.io/ux-guidelines/guidelines.md · Tokens: https://cosito-ai.github.io/ux-guidelines/tokens.json, https://cosito-ai.github.io/ux-guidelines/tokens.css, components CSS: https://cosito-ai.github.io/ux-guidelines/components.css

**For Claude Code / AI assistants:** follow these rules when building or changing any Cosito screen. Use the tokens (never hardcode colors), the components listed below, and the "Where actions go" placement rules. If a request conflicts with these guidelines, say so before building.

**How to read the code blocks:** in the web apps (React + Tailwind + shadcn/ui), always use the **React** component shown for each piece — it already carries the right look. The **HTML reference** only shows the intended result (class names from components.css); never paste it into a React app, or you create one more visual system. Exception: the mobile capture app is plain HTML/JS, so there the HTML reference is the pattern to follow.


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
7. **One status vocabulary** (Badge on web, StatusChip on mobile): OK = success, Review/Partial = warning, Attention = danger, Note = info, Pending = neutral, In progress = primary. State colors appear only in badges, chips, alerts and the answers of a phone form (a number with a range, Yes / No). A record that is filled and sent has its own words: see **Phone forms and records**.
8. **Plain cream background** (`background`, no grid) in every app.
9. **One place for Save.** Anything that edits saves top-right (page SaveBar, drawer header, mobile sheet header); a dialog answers bottom-right; a phone form submits top-right, always visible; only the review screen of a voice capture sends with a full-width button at the bottom. Labels: Save, Discard changes, Save and finish later, Submit, Finish. Details and the list of screens to fix: **Where actions go**.

## Content and voice

- English UI (this is the product's language), sentence case everywhere: "New route", "Inspection points".
- Buttons are verbs ("Delete route", "Start inspection"), never "OK" or "Yes". **Submit** is only for sending a record. Yes / No as the answer to a question is not a button label: it is the answer.
- Name the plant's own things: equipment, component, inspection point, route, work order. Don't invent synonyms per app ("asset", "item", "check").
- Errors say what to do: "Enter a number." not "Invalid input".
- Say "Out of range", never "Out of spec" or "Not as expected". Limits read "Acceptable 32–38 °F", "41 °F or less", "16 or more".
- Numbers carry their unit ("92.4 °C"); empty values show "—".

## Visual foundations

**Color.** Cream `background` (#FAF7F2) behind every page; white `card` for anything that holds content; `inset` for input fills; `border` for every hairline. Purple `primary` (#8647E8) marks the one primary action, the active nav item, selection and focus. `primary-muted` tints icon tiles and selected rows. One exception: the header of a repeated block on a phone (SKU 1, SKU 2) is solid `primary`, so people know which one they are in. Never use raw Tailwind palette colors (`amber-50`, `emerald-700`, `violet-100`) or hex in a component.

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
| Submit a form (Goods Movement record, production format) | SaveBar: Save and finish later · Submit | **Submit**, top-right of the top bar, always visible (**MobileRecordForm**) |
| Send a voice capture (Plant Inspections) | — | MobileButton primary, bottom of the review screen |
| Start a new record from a list | Button `default` in the page header | Floating button bottom-right: "New inspection" |
| Trigger the page's main action | Button `default` (one per view) | MobileButton primary, bottom of screen |
| Trigger a secondary action | Button `outline` | MobileButton secondary |
| Pick one value from a list | **Select** (`CositoSelect`) | **MobileOptionCard** list, or **MobileSheet** |
| Answer a question with two options (Yes / No, Pass / Fail) | Two buttons side by side | Two large buttons side by side, green for the good answer (**MobileRecordForm**) |
| Answer a question with three or more options | Select or Pills | Rounded options in a row |
| Repeat a group of questions (each SKU, each product) | — | **MobileRepeatBlock** |
| …from a long list (> 8) | Combobox (searchable Select) | MobileSheet with search |
| Run an action on a row | ⋯ ghost icon Button → **DropdownMenu** | Swipe or ⋯ → MobileSheet |
| Filter a list by status | **Pill** row (≤ 5 options) or Select `sm` | Chips row |
| Switch views of one object | Tabs | Segmented tabs (44px) |
| Turn a setting on/off now | Switch | Switch |
| Confirm a destructive action | ConfirmDialog | MobileSheet with danger MobileButton |
| Show a status | Badge | MobileStatusChip |
| Show a list of records | Table | **MobileRecordCard** (inspection points: InspectionPointCard) |
| Show "nothing here yet" | EmptyState | EmptyState (same parts, 16px padding) |

## Iconography

lucide-react only (already the only library on web). Goods Movement is a box and Production Formats a clipboard, on web and phone: Templates `package-plus`, Inspection Records `package-check`, Production Formats `clipboard-pen`, Filled Formats `clipboard-check`. Never the same icon in two modules. Size 16px in buttons, menus and tables; 20px in dialog headers; 22–24px in mobile bars and the dock. Icon-only buttons always have an `aria-label`. Inspection point types use letter tags (M measurement, C condition, O observation), not icons.

## Logo and mascot

The brand purple of the logo is **#8647E8**, and it is also the UI `primary`. See the Logos and Mascot asset groups for files and rules.

- **Symbol** (`cosito-symbol.png`, flat purple C): app icon, favicon, sidebar, mobile splash.
- **Wordmark** (`cosito-wordmark-purple.webp` on light grounds, `cosito-wordmark-white.webp` on purple or dark): login, PDFs, documents, website.
- **Castor Cosito** (the beaver mascot): onboarding, first-run empty states, "route finished" success, the AI voice assistant's avatar, login and videos. Never in tables, forms, menus or errors; one per screen; on `background` or `card`, not on purple.
- **Retired:** the old gradient C and the "Cosito · AI-Powered Sensors" lockup. "AI-Powered Sensors" is no longer used anywhere; the console's `public/logo.svg` and `public/icon.svg` must be replaced with the files above.


## Where actions go

The same action is always in the same place, in every app. This page decides where. It formalises the rule Andrea set on 1 Nov 2026 in inspections-v2 ("one title per page, never a second Save bar") and extends it to Production Formats, Goods Movement and the mobile app.

### The rule in one line

**Anything that edits saves top-right, and a form submits top-right, on web and on a phone. A dialog that asks a question answers bottom-right. Only the review screen of a voice capture sends at the bottom.**

### Web

| You are in… | Where the commit action goes | What it looks like |
|---|---|---|
| **A page that edits something** (editor, settings, template, hierarchy, attributes, layout, master list, record) | **SaveBar** in the page header, **top-right**, sticky while you scroll | `[Unsaved changes]  [Discard changes]  [Save]` — status text, outline Discard (only when there are edits), primary Save last |
| **A record that is filled and then sent** (GM record, production format, inspection sheet) | The same SaveBar slot, top-right | `[Save and finish later]  [Submit]` — the first is outline, Submit is primary |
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
| **Filling a form** (Goods Movement record, production format) | Top bar, **top-right**, always visible while you scroll. Grey until the required answers are in; tapping it then lists what is missing | `Submit`, then ⋮ with `Save and finish later`. A lot with several readings asks first: "Finish this lot?" |
| **Reading a completed record** | Pencil **top-right**, then ⋮ (History, Export). The status pill opens the review or the disposition | The pencil opens the form. A production format that was reviewed has no pencil |
| **Capturing an inspection by voice** (Plant Inspections) | Top bar: ← leaves (asks to confirm); **Finish** text button top-right, next to the recording pill. The bottom dock is only for capture (photo · record · note) | Finish takes you to the review screen; it never sends anything by itself |
| **The review screen of a voice capture** | **Bottom**, full-width primary MobileButton, pinned above the safe area | `Send inspection` (one primary). Secondary above it as outline: `Keep recording` |
| **A confirmation** | Bottom sheet, buttons stacked at the bottom | primary on top, Cancel below |

Why a form submits top-right on a phone (decided 27 Dec 2026): forms are long, people scroll up and down and come back to them several times. The button stays in sight, in the same corner as on web, and the bottom is free for the camera and the microphone. The review screen of a voice capture is different: you read down the list once and end at the button.

### One word per action

| Use | Not |
|---|---|
| **Save** | Save changes, Save hierarchy (3), Save route, Save list, Save layout, Save columns, Confirm route, Add and update |
| **Discard changes** (pages) / **Cancel** (dialogs, sheets) | Reset, Back, Close when it throws work away |
| **Save and finish later** + **Submit** (records) | Save draft, Save as draft, Finish and submit, Submit inspection |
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
- Record fill: Save draft + Submit inspection already top-right ✓ → rename to Save and finish later + Submit.
- Print layout, Master list, Report header: OK in the header; make it sticky and add Discard.

**Production Formats**
- Template editor (edit mode): Save at top **and** bottom → keep top only.
- New template wizard: OK (Back / Next / last step "Save production format" → "Create format").
- Filling a format on the web: Save as draft + Finish and submit at the bottom of a long form → SaveBar top-right: Save and finish later + Submit.
- Phone: Save as draft + Finish and submit at the bottom → Submit top-right, Save and finish later in ⋮.

**Mobile app**
- Default layout (D) has no visible Finish, only a back arrow labelled "Finish" → add Finish top-right; ← only leaves.
- Layouts A–C put Finish in the dock → move to top-right; dock is capture only.
- Unclear-value and Photo sheets put Save at the bottom → top-right, like the row-card sheet.

## Phone forms and records

Goods Movement and Production Formats are the same kind of work: pick a blank form, fill it, submit it, review it. They look and behave the same on a phone. Decided 27 Dec 2026.

### Status: one set of words, on phone and web

| Step | Goods Movement | Production Formats | Tone |
|---|---|---|---|
| 1. Status | **In progress** or **Completed** | **In progress** or **Completed** | primary, accept |
| 2. Only when Completed | The **dispositions** each company creates (Pending QA, Approved…) | **Waiting for review** or **Reviewed** | neutral while it waits, accept when it is approved or reviewed, reject when it is rejected |
| Result | **OK** or **Out of range** | **OK** or **Out of range** | accept, reject |

- A record is In progress until someone taps Submit. Then it is Completed. There is no "Draft" and no "Submitted".
- In progress never goes together with a disposition, Waiting for review or Reviewed.
- Correcting an answer of a Completed record puts it back In progress until it is submitted again.

### Menu

Two rows per module, blank forms and filled records, with the same names as on web: Templates and Inspection Records; Production Formats and Filled Formats. What the whole app shares (Pending uploads) goes below a thin line.

### Lists

- **Filled records:** search, status pills with their count ("In progress 3"), grouped by day. Each record is a **MobileRecordCard**. "New inspection" floats at the bottom right.
- **Blank forms:** one list with the name of the template or format, never a product. The title says what to do ("Select the template", "Select the format you want to fill") with no text below it. Turned off by an admin: grey, at the end, with the reason.

### Filling a form

- One long scroll with every section open. Tapping a section name closes it.
- The section name stays pinned on top with its count ("4/7") until the next section begins. Whatever people need all the time, such as the next reading, stays pinned the same way: a white card like the sections.
- Progress under the top bar: "9 of 24 answered", a bar, and in red how many answers are out of range.
- **Number with a range:** the range goes above the box, once. In range: the whole box green. Out of range: the whole box red, and the line above turns red: "Acceptable 32–38 °F · Out of range". No range: white box.
- **Yes / No, Pass / Fail:** two large buttons side by side. Green is the good answer and red the bad one, also when the good answer is No ("Any leaks?"). Whoever sets up the question on web chooses which one is green.
- **Three or more options:** rounded options, purple when picked.
- Required questions have an asterisk. Camera and microphone float at the bottom right.
- A repeated group of questions is a **MobileRepeatBlock**.

### Reading a completed record

A page to read, not a locked form. Section names stay pinned. An answer out of range is a red row that also says the acceptable range.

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
| `accept` | OK, Done, Completed, Reviewed, Accepted, Active |
| `review` | Review, Partial, Pending approval |
| `reject` | Attention, Rejected, Out of range, Overdue |
| `info` (new) | Note, Measured |
| `neutral` | Pending, Not started, Waiting for review, Draft (a blank form or route not yet in use, never a filled record) |
| `primary` | In progress, New, Beta (no dot) |

Dispositions of a Goods Movement record are named by each company; pick the tone by meaning: approved = `accept`, on hold = `review`, rejected = `reject`, still waiting = `neutral`.

State colors live ONLY in badges, status chips, alerts and the answers of a phone form: never as a button color, a heading color or a card background. The same status uses the same tone in every app, web and mobile.

**Code (React, use this in the web apps):**

```tsx
import { Badge } from "@/components/ui/badge";

<Badge tone="accept">OK</Badge>      {/* tone: accept | review | reject | primary | neutral */}
<Badge tone="review">Review</Badge>
<Badge tone="reject">Attention</Badge>
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage">
<div class="ck-cap">Status · always the same word ↔ tone</div>
<span class="ck-badge ck-tone-accept">OK</span>
<span class="ck-badge ck-tone-review">Review</span>
<span class="ck-badge ck-tone-reject">Attention</span>
<span class="ck-badge ck-tone-info">Note</span>
<span class="ck-badge">Pending</span>
<span class="ck-badge ck-tone-primary">In progress</span>
<span class="ck-badge ck-tone-primary nodot">Beta</span>
</div>
```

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

**Code (React, use this in the web apps):**

```tsx
import { Button } from "@/components/ui/button";

<Button>New route</Button>                       {/* primary: one per view */}
<Button variant="outline">Export</Button>
<Button variant="ghost">Cancel</Button>
<Button variant="destructive">Delete</Button>
<Button variant="link">View history</Button>
<Button size="sm">Save</Button>   {/* sizes: sm 36 · default 40 · lg 48 · icon 40 */}
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage">
<div class="ck-cap">Variants · default size 40px</div>
<button class="ck-btn ck-btn-primary"><svg class="ck-ic"><!-- lucide icon --></svg>New route</button>
<button class="ck-btn ck-btn-outline"><svg class="ck-ic"><!-- lucide icon --></svg>Export</button>
<button class="ck-btn ck-btn-secondary">Duplicate</button>
<button class="ck-btn ck-btn-ghost">Cancel</button>
<button class="ck-btn ck-btn-destructive"><svg class="ck-ic"><!-- lucide icon --></svg>Delete</button>
<button class="ck-btn ck-btn-link">View history</button>
<div class="ck-cap">Sizes · sm 36 · default 40 · lg 48 · icon 40 · disabled</div>
<button class="ck-btn ck-btn-primary ck-btn-sm">Save</button>
<button class="ck-btn ck-btn-primary">Save</button>
<button class="ck-btn ck-btn-primary ck-btn-lg">Save</button>
<button class="ck-btn ck-btn-outline ck-btn-icon" aria-label="More"><svg class="ck-ic"><!-- lucide icon --></svg></button>
<button class="ck-btn ck-btn-primary" disabled>Save</button>
</div>
```

### Card

White surface on the cream background: `rounded-xl` (18px), `shadow-card`, **no border**, padding 24px (16px when dense). Clickable cards lift to `shadow-card-hover`. Title 18px/600; description 13px muted. An `IconSquare` (28px, primary-muted) may lead the title. Never: colored left stripes, gradients, nested cards (only a MobileRepeatBlock holds section cards inside its frame).

**Code (React, use this in the web apps):**

```tsx
import { Card } from "@/pages/inspections-v2/ui";   // or "@/components/ui/card"

<Card>…</Card>   {/* white, radius-2xl, shadow-card, no border */}
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage" style="align-items:stretch">
<div class="ck-card" style="width:300px"><div style="display:flex;gap:12px;align-items:center"><span class="ck-iconsq"><svg class="ck-ic"><!-- lucide icon --></svg></span><h3 class="ck-card-title">Weekly compressor round</h3></div><p class="ck-card-desc">21 inspection points · 3 equipment</p><div style="margin-top:16px;display:flex;gap:6px"><span class="ck-badge ck-tone-accept">Active</span></div></div>
<div class="ck-card ck-card-hover" style="width:300px;box-shadow:var(--shadow-card-hover)"><h3 class="ck-card-title">Hover state</h3><p class="ck-card-desc">A clickable card lifts with a faint purple shadow. No border, no left stripe.</p></div>
</div>
```

### Combobox

A searchable Select for long lists (equipment, users, timezones, master data). It is `CositoSelect` with `searchable`; use `<Combobox>` when values are not strings (ids). Group options with a section label (area, plant) when the list has a natural grouping.

**Code (React, use this in the web apps):**

```tsx
import { Combobox } from "@/components/ui/combobox";

<Combobox items={equipmentItems} value={equipmentId} onChange={setEquipmentId} placeholder="Search equipment…" />
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage" style="align-items:flex-start">
<div class="ck-field"><span class="ck-label">Equipment</span>
<button class="ck-input ck-select is-open"><span>Compressor C-12</span><span class="ck-chev"><svg class="ck-ic"><!-- lucide icon --></svg></span></button>
<div class="ck-menu" style="margin-top:4px">
<div class="ck-menu-search"><svg class="ck-ic"><!-- lucide icon --></svg><span>Search equipment…</span></div>
<div class="ck-menu-label">Compressor room</div>
<div class="ck-item is-sel">Compressor C-12<span class="ck-tick"><svg class="ck-ic"><!-- lucide icon --></svg></span></div>
<div class="ck-item">Compressor C-14</div>
<div class="ck-menu-label">Boiler house</div>
<div class="ck-item is-hl">Boiler B-2</div>
</div></div>
</div>
```

### Dialog

Modal for a decision or a short form (`@/components/ui/dialog`, `confirm-dialog`). Max 420px (`max-w-md`) for confirms, 560px for forms; `rounded-2xl`, scrim `overlay`.

- Confirm: tone icon in a 40px tinted square, title as a question ("Delete this route?"), one sentence of consequence, optional `inset` note naming the object.
- Footer right-aligned: Cancel (`outline`) then the action, labelled with the verb ("Delete route", never "OK"/"Yes").
- Long forms are pages, not dialogs. On mobile use a bottom sheet.

**Code (React, use this in the web apps):**

```tsx
import { ConfirmDialog } from "@/components/ui/confirm-dialog";

{/* A question: Cancel left, the verb right, bottom-right. */}
<ConfirmDialog
  open={open} onOpenChange={setOpen}
  title="Delete this route?"
  description="Technicians will stop seeing it on mobile. Past inspections are kept."
  confirmLabel="Delete route" tone="destructive"
  onConfirm={deleteRoute}
/>
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-scrim">
<div class="ck-dialog">
<span class="ck-dialog-x"><svg class="ck-ic"><!-- lucide icon --></svg></span>
<div class="ck-dialog-head"><span class="ck-dialog-ic" style="background:var(--danger-bg);color:var(--danger-fg)"><svg class="ck-ic"><!-- lucide icon --></svg></span>
<div><h3>Delete this route?</h3><p>Technicians will stop seeing it on mobile. Past inspections are kept.</p></div></div>
<div class="ck-dialog-note">Weekly compressor round · 21 points</div>
<div class="ck-dialog-foot"><button class="ck-btn ck-btn-outline">Cancel</button><button class="ck-btn ck-btn-destructive">Delete route</button></div>
</div></div>
```

### DropdownMenu

A list of ACTIONS behind a button, never a list of values (`@/components/ui/dropdown-menu`).

- Trigger: an `outline` or `ghost` icon button with ⋯ (`MoreHorizontal`/`MoreVertical`), `aria-label` "Actions".
- Items: lucide icon 16px + verb ("Edit route"). Destructive items go last, after a separator, in `danger-fg`, and open a ConfirmDialog.
- Max ~7 items. If you need a value picker, that is a Select.

**Code (React, use this in the web apps):**

```tsx
import { DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem, DropdownMenuSeparator } from "@/components/ui/dropdown-menu";

{/* Menus of ACTIONS. To pick a value use CositoSelect. */}
<DropdownMenu>
  <DropdownMenuTrigger asChild><Button variant="outline" size="icon" aria-label="More"><MoreVertical /></Button></DropdownMenuTrigger>
  <DropdownMenuContent align="end">
    <DropdownMenuItem>Edit route</DropdownMenuItem>
    <DropdownMenuItem>Duplicate</DropdownMenuItem>
    <DropdownMenuSeparator />
    <DropdownMenuItem className="text-danger-fg">Delete</DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage" style="align-items:flex-start">
<button class="ck-btn ck-btn-outline ck-btn-icon" aria-label="Row actions"><svg class="ck-ic"><!-- lucide icon --></svg></button>
<div class="ck-menu">
<div class="ck-item"><svg class="ck-ic"><!-- lucide icon --></svg>Edit route</div>
<div class="ck-item is-hl"><svg class="ck-ic"><!-- lucide icon --></svg>Duplicate</div>
<div class="ck-item"><svg class="ck-ic"><!-- lucide icon --></svg>Export PDF</div>
<div class="ck-sep"></div>
<div class="ck-item is-danger"><svg class="ck-ic"><!-- lucide icon --></svg>Delete</div>
</div>
</div>
```

### EmptyState

When a list has nothing yet: centred inside a card, 48px IconSquare, 15px/600 title saying what is missing ("No work orders yet"), one 13px sentence saying when it will appear, and at most one primary Button.

**First-run variant:** when the user has never done this (no routes, no inspections yet), replace the IconSquare with Castor Cosito (`castor-cosito-compact.webp`, 120–160px tall) and make the title an invitation ("Start your first inspection"). Use it once per product area, not for filtered lists that happen to be empty.

**Code (React, use this in the web apps):**

```tsx
import { EmptyState } from "@/pages/inspections-v2/ui";

<EmptyState>No work orders yet.</EmptyState>
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage" style="flex-direction:column"><div class="ck-cap">Everyday empty list</div><div class="ck-empty">
<span class="ck-iconsq"><svg class="ck-ic"><!-- lucide icon --></svg></span><h4>No work orders yet</h4>
<p>Work orders appear here when an inspection finds something out of range.</p>
<button class="ck-btn ck-btn-primary"><svg class="ck-ic"><!-- lucide icon --></svg>Create work order</button>
</div>
<div class="ck-cap">First run · with Castor Cosito</div><div class="ck-empty"><img src="assets/castor-cosito-compact.webp" alt="" style="height:150px;width:auto"><h4>Start your first inspection</h4>
<p>Pick a route on your phone and talk while you walk. Cosito fills in every point for you.</p>
<button class="ck-btn ck-btn-primary">Choose a route</button></div>
</div>
```

### Input

Text and number entry, 44px, `inset` fill that turns white on focus with a 4px soft purple ring (`@/components/ui/input`).

- Label always above (13px, 500), never placeholder-as-label.
- Helper text below in `muted-foreground`; error text below in `danger-fg`, and the field gets `aria-invalid`.
- Numbers a person measured use `type="number"` + `.no-spinner` (no arrows a thumb can nudge).
- Textarea uses the same class, min 88px tall.
- Same height as the Select next to it (both 44px, `md`).

**Code (React, use this in the web apps):**

```tsx
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";

<Label htmlFor="route-name">Route name</Label>
<Input id="route-name" placeholder="e.g. Weekly compressor round" />
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage" style="align-items:flex-start">
<label class="ck-field"><span class="ck-label">Route name</span><input class="ck-input" placeholder="e.g. Weekly compressor round"><span class="ck-help">Shown to technicians on mobile.</span></label>
<label class="ck-field"><span class="ck-label">Equipment tag</span><input class="ck-input is-focus" value="C-12"><span class="ck-help">Focused</span></label>
<label class="ck-field"><span class="ck-label">Max temperature (°C)</span><input class="ck-input is-invalid" value="abc"><span class="ck-err">Enter a number.</span></label>
<label class="ck-field" style="width:580px"><span class="ck-label">Instructions</span><textarea class="ck-input" placeholder="What should the technician check?"></textarea></label>
</div>
```

### InspectionPointCard

One inspection point in the mobile checklist: white card, `radius-lg`, 12px padding. Header: type tag (M measurement / C condition / O observation) + component tag + status chip at the right. Name 15px/500, hint 13px muted, captured value 16px/700 tabular. The point being captured now gets a primary outline. Condition options are 36px segmented buttons; the chosen one turns ink (or danger for a bad condition).

**Code (React, use this in the web apps):**

```tsx
// Mobile capture app: vanilla HTML/JS in mobile/index.html + src/mobile/capture.js.
// Use the HTML below with the kit's CSS variables (tokens.css); class names in the app are
// being aligned to these. Font Poppins, icons lucide (not Material Icons), purple var(--primary).
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><div class="m-phone"><div class="m-main m-pad">
<div class="m-pc now"><div class="m-pc-h"><span class="m-tag m-tag-m">M</span><span class="m-tag m-tag-c">Motor</span><span class="m-st m-st-pend">Pending</span></div>
<div class="m-pc-n">Bearing temperature</div><div class="m-pc-hint">Normal 40–85 °C</div><div class="m-pc-v">— °C</div></div>
<div class="m-pc"><div class="m-pc-h"><span class="m-tag m-tag-c">Gearbox</span><span class="m-st m-st-ok">OK</span></div>
<div class="m-pc-n">Oil level</div><div class="m-seg"><button class="sel">Normal</button><button>Low</button><button>Empty</button></div></div>
</div></div></div>
```

### Logo

The three logo files and the ground each one goes on. The white wordmark is invisible on white: it only goes on `primary` (#8647E8), `primary-deep` or a dark photo. Symbol for icons and the sidebar; wordmark for login, PDFs and documents. Never recolor, stretch or add a tagline (the old "AI-Powered Sensors" line is retired).

### MobileButton

Full-width, 52px tall, `radius-lg`, 15px/500. `primary` for the main action of a screen (Start inspection, Send inspection): one per screen, at the bottom, in reach of the thumb. A form does not use it to submit: **Submit** goes top-right (MobileRecordForm). Saving an edit is not a MobileButton: it is the top-right Save of the sheet, `secondary` (white + border) for the alternative, soft `danger` for discard. Same purple as web: `primary`, #8647E8.

**Code (React, use this in the web apps):**

```tsx
// Mobile capture app: vanilla HTML/JS in mobile/index.html + src/mobile/capture.js.
// Use the HTML below with the kit's CSS variables (tokens.css); class names in the app are
// being aligned to these. Font Poppins, icons lucide (not Material Icons), purple var(--primary).
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><div class="m-phone"><div class="m-main m-pad">
<button class="m-btn m-btn-pri"><svg class="ck-ic"><!-- lucide icon --></svg>Start inspection</button>
<button class="m-btn m-btn-sec">Choose another route</button>
<button class="m-btn m-btn-danger">Discard recording</button>
<button class="m-btn m-btn-pri" disabled>Finish</button>
</div></div></div>
```

### MobileDock

Bottom capture bar during a voice inspection (a form uses two floating buttons instead, see MobileRecordForm): white, top hairline, `shadow-dock`, respects the safe area. Center: 68px round primary shutter (record/capture) with a 5px primary-muted halo. Sides: icon + 12px label (Photo, Note). Nothing else lives here.

**Code (React, use this in the web apps):**

```tsx
// Mobile capture app: vanilla HTML/JS in mobile/index.html + src/mobile/capture.js.
// Use the HTML below with the kit's CSS variables (tokens.css); class names in the app are
// being aligned to these. Font Poppins, icons lucide (not Material Icons), purple var(--primary).
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><div class="m-phone"><div class="m-dock m-pad">
<div class="m-ctrl"><span class="m-side"><svg class="ck-ic"><!-- lucide icon --></svg>Photo</span><button class="m-shutter" aria-label="Record"><svg class="ck-ic"><!-- lucide icon --></svg></button><span class="m-side"><svg class="ck-ic"><!-- lucide icon --></svg>Note</span></div>
</div></div></div>
```

### MobileOptionCard

Choosing one item from a short list on mobile (route, equipment, layout): a white card per option, 40px icon tile, 15px title, 13px sub-line, radio at the right. Selected = primary outline + soft tint. Languages and other tiny choices use chips (32px). This replaces dropdowns on phones.

**Code (React, use this in the web apps):**

```tsx
// Mobile capture app: vanilla HTML/JS in mobile/index.html + src/mobile/capture.js.
// Use the HTML below with the kit's CSS variables (tokens.css); class names in the app are
// being aligned to these. Font Poppins, icons lucide (not Material Icons), purple var(--primary).
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><div class="m-phone"><div class="m-main m-pad">
<button class="m-opt on"><span class="m-oi"><svg class="ck-ic"><!-- lucide icon --></svg></span><span><div class="m-ot">Weekly compressor round</div><div class="m-os">21 points · ~25 min</div></span><span class="m-radio"></span></button>
<button class="m-opt"><span class="m-oi"><svg class="ck-ic"><!-- lucide icon --></svg></span><span><div class="m-ot">Boiler daily check</div><div class="m-os">9 points · ~10 min</div></span><span class="m-radio"></span></button>
<div style="display:flex;gap:6px;margin-top:4px"><span class="m-chip on">Español</span><span class="m-chip">English</span><span class="m-chip">Português</span></div>
</div></div></div>
```

### MobileRecordCard

One filled record in a list, the same in Goods Movement and Production Formats: white card, `radius-lg`, 12px 14px padding.

- Name on the left, 15px/600; person and time on the right, 12px muted.
- Below, one line about the record. In Goods Movement the title is chosen in the template and the line says the template. In Production Formats the title is always the format, and each format chooses its line ("Green beans · Flume 2").
- A red line only when something is out of range: "2 answers out of range".
- Last row: status chips on the left (In progress or Completed, then the disposition or the review), record number on the right. An open lot adds a grey chip with its next reading.

**Code (phone app):**

```tsx
// Android app (Goods Movement and Production Formats): build it with the app's own UI toolkit.
// Use the HTML below as the reference for look and order, with the kit's colors (tokens.json),
// Poppins and lucide icons.
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><div class="m-phone"><div class="m-main m-pad">
<div class="m-rc"><div class="m-rc-h"><b>Wash System</b><span>maria · 9:12 a.m.</span></div><div class="m-rc-l">Green beans · Flume 2 · 2 readings</div>
<div class="m-rc-f"><span class="m-st m-st-prog">In progress</span><span class="m-st m-st-pend">Next reading 10:12 a.m.</span><span class="m-rc-no">PF-10912</span></div></div>
<div class="m-rc"><div class="m-rc-h"><b>Pre-Operational Inspection</b><span>maria · 7:47 a.m.</span></div><div class="m-rc-bad">2 answers out of range</div>
<div class="m-rc-f"><span class="m-st m-st-ok">Completed</span><span class="m-st m-st-pend">Waiting for review</span><span class="m-rc-no">PF-10911</span></div></div>
</div></div></div>
```

### MobileRecordForm

Filling a record on a phone, the same in Goods Movement and Production Formats.

- **Top bar:** ← · name, with the record number and "In progress" below · **Submit** (44px tall, `radius-full`, grey until the required answers are in) · ⋮ (Save and finish later).
- **Progress:** "8 of 9 answered", in red how many are out of range, and a 4px `primary` bar.
- **Sections:** white cards, all open. The name stays pinned with its number (✓ when done, red when something is out of range) and its count. Tapping it closes the section.
- **Pinned card:** what people need all the time looks like a section name, same width, height and type, with its action at the right: "Next reading at 10:42 a.m." · Stop. Stopped: "Stopped at 10:20 a.m." · Resume.
- **Number:** the range above the box, once. Green box in range, red box and red line out of range, white box with no range. The unit goes after the box.
- **Yes / No:** two large buttons, 46px. The good answer is green when picked and the bad one red.
- **Camera and microphone:** two round floating buttons, bottom right.

**Code (phone app):**

```tsx
// Android app (Goods Movement and Production Formats): build it with the app's own UI toolkit.
// Use the HTML below as the reference for look and order, with the kit's colors (tokens.json),
// Poppins and lucide icons.
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><div class="m-phone" style="position:relative">
<div class="m-top m-pad"><button class="m-ib" aria-label="Back"><svg class="ck-ic"><!-- lucide icon --></svg></button><div class="m-tt"><b>Wash System</b><span>PF-10912 · In progress</span></div><button class="m-submit">Submit</button><button class="m-ib" aria-label="More"><svg class="ck-ic"><!-- lucide icon --></svg></button></div>
<div class="m-prog m-pad"><div><span>8 of 9 answered</span><b>1 out of range</b></div><span class="m-bar m-bar-pri"><i style="width:88%"></i></span></div>
<div class="m-main m-pad" style="padding-bottom:88px">
<div class="m-sec m-sec-h"><span class="m-no"><svg class="ck-ic"><!-- lucide icon --></svg></span><b>Next reading at 10:42 a.m.</b><button class="m-act">Stop</button></div>
<div class="m-sec"><div class="m-sec-h"><span class="m-no is-bad">3</span><b>Reading 3 · 10:12 a.m.</b><span class="m-cnt">2/3</span><svg class="ck-ic"><!-- lucide icon --></svg></div>
<div class="m-q"><b>Water temperature *</b><span>Acceptable 41 °F or less</span><div class="m-num is-ok"><i>40</i>°F</div></div>
<div class="m-q bad"><b>PAA level *</b><span>Acceptable 30–80 ppm · Out of range</span><div class="m-num is-bad"><i>28</i>ppm</div></div>
<div class="m-q"><b>Any leaks? *</b><div class="m-yn"><button class="bad">YES</button><button class="good on">NO</button></div></div></div>
</div>
<div class="m-float"><button aria-label="Photo"><svg class="ck-ic"><!-- lucide icon --></svg></button><button class="mic" aria-label="Voice"><svg class="ck-ic"><!-- lucide icon --></svg></button></div>
</div></div>
```

### MobileRepeatBlock

A group of sections that repeats inside one record (each SKU, each product, each pallet). The name comes from the template.

- Its own `primary` frame, with space before the next one, and a solid `primary` header with the name and "1 of 2 sections done". The header stays pinned until the next block begins.
- The arrow (or a tap on the header) closes and opens the whole block. The three dots always sit in the right corner, after the arrow, and hold **Remove**, which asks first. The first block cannot be removed, so it has no dots.
- Sections are numbered straight through the record: two blocks never both have a section 2.
- "Add new SKU" is a dashed button below the last block.

**Code (phone app):**

```tsx
// Android app (Goods Movement and Production Formats): build it with the app's own UI toolkit.
// Use the HTML below as the reference for look and order, with the kit's colors (tokens.json),
// Poppins and lucide icons.
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><div class="m-phone"><div class="m-main m-pad">
<div class="m-rep"><div class="m-rep-h"><div><b>SKU 1</b><span>2 of 2 sections done</span></div><button aria-label="Expand SKU 1"><svg class="ck-ic"><!-- lucide icon --></svg></button><i></i></div></div>
<div class="m-rep"><div class="m-rep-h"><div><b>SKU 2</b><span>1 of 2 sections done</span></div><button aria-label="Collapse SKU 2"><svg class="ck-ic"><!-- lucide icon --></svg></button><button aria-label="More options for SKU 2"><svg class="ck-ic"><!-- lucide icon --></svg></button></div>
<div class="m-rep-b"><div class="m-sec m-sec-h"><span class="m-no is-ok"><svg class="ck-ic"><!-- lucide icon --></svg></span><b>Quality</b><span class="m-cnt">7/7</span><svg class="ck-ic"><!-- lucide icon --></svg></div>
<div class="m-sec m-sec-h"><span class="m-no">5</span><b>Weights</b><span class="m-cnt">2/6</span><svg class="ck-ic"><!-- lucide icon --></svg></div></div></div>
<button class="m-add"><svg class="ck-ic"><!-- lucide icon --></svg>Add new SKU</button>
</div></div></div>
```

### MobileSheet

Bottom sheet = the mobile dropdown and the mobile dialog. White, top corners `radius-2xl`, grab handle, 16px/700 title, rows at least 48px with the selected one marked by a primary ✓. Opens over the `overlay` scrim; closes on swipe down or scrim tap.

**Code (React, use this in the web apps):**

```tsx
// Mobile capture app: vanilla HTML/JS in mobile/index.html + src/mobile/capture.js.
// Use the HTML below with the kit's CSS variables (tokens.css); class names in the app are
// being aligned to these. Font Poppins, icons lucide (not Material Icons), purple var(--primary).
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><div class="m-phone" style="background:var(--overlay);padding-top:40px">
<div class="m-sheet"><div class="m-grab"></div><h4>Unit</h4>
<div class="m-row">°C<span class="ck-tick"><svg class="ck-ic"><!-- lucide icon --></svg></span></div>
<div class="m-row">°F</div>
<div class="m-row">K</div>
</div></div></div>
```

### MobileStatusChip

The mobile form of Badge: 24px pill, 12px/500, sentence case (no uppercase on small screens). Same tones and words as the web Badge table: OK, Completed and Reviewed = success, In progress = primary, Waiting for review = muted, Attention = danger, Partial = warning, Note = info, Pending = muted.

**Code (React, use this in the web apps):**

```tsx
// Mobile capture app: vanilla HTML/JS in mobile/index.html + src/mobile/capture.js.
// Use the HTML below with the kit's CSS variables (tokens.css); class names in the app are
// being aligned to these. Font Poppins, icons lucide (not Material Icons), purple var(--primary).
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage">
<span class="m-st m-st-ok">OK</span><span class="m-st m-st-att">Attention</span><span class="m-st m-st-part">Partial</span><span class="m-st m-st-note">Note</span><span class="m-st m-st-pend">Pending</span>
</div>
```

### MobileTopBar

Fixed white bar: 44px back/close icon button, equipment name 16px/700 with route name 12px muted below, and on the right the recording pill (`danger-bg`/`danger-fg`, tabular timer) and the **Finish** text button (primary color, 44px tap area). On edit screens the right slot is **Save**; on a form it is **Submit** followed by ⋮ (MobileRecordForm). The back arrow only leaves (with a confirm); it never finishes. Under it an optional sub-bar with "8 of 21" and a 6px progress bar.

**Code (React, use this in the web apps):**

```tsx
// Mobile capture app: vanilla HTML/JS in mobile/index.html + src/mobile/capture.js.
// Use the HTML below with the kit's CSS variables (tokens.css); class names in the app are
// being aligned to these. Font Poppins, icons lucide (not Material Icons), purple var(--primary).
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><div class="m-phone">
<div class="m-top m-pad"><button class="m-ib" aria-label="Back"><svg class="ck-ic"><!-- lucide icon --></svg></button><div class="m-tt"><b>Compressor C-12</b><span>Weekly compressor round</span></div><span class="m-rec">04:12</span><button class="ck-btn ck-btn-link" style="font-size:15px;height:44px;padding:0 4px 0 10px">Finish</button></div>
<div class="m-sub m-pad"><span><b>8</b> of 21</span><span class="m-bar"><i style="width:38%"></i></span></div>
</div></div>
```

### PageHeader

Every web page starts the same: breadcrumb (12px muted, `Org › Plant`), H1 28px/700 (24px on small screens), one muted lead line, and actions on the right (outline first, primary last). Page padding 24px top, 32px sides. One H1 per page.

**Code (React, use this in the web apps):**

```tsx
import { PageHeader } from "@/pages/inspections-v2/ui";

<PageHeader icon={Route} title="Inspection routes" subtitle="Weekly rounds for the compressor room" actions={<Button>New route</Button>} />
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-page">
<div class="ck-crumb">ACME Corp <span>›</span> Ciudad Juárez Plant</div>
<div class="ck-ph"><div><h1 class="ck-h1">Inspection routes</h1><p class="ck-lead">Routes your technicians walk, in order.</p></div>
<div class="ck-actions"><button class="ck-btn ck-btn-outline"><svg class="ck-ic"><!-- lucide icon --></svg>Export</button><button class="ck-btn ck-btn-primary"><svg class="ck-ic"><!-- lucide icon --></svg>New route</button></div></div>
</div>
```

### Pill

Rounded 32px chips for filters and quick toggles above a list (`@/components/ui/pill`). Selected = `primary` variant; others `outline`. Show the count inside. A row of Pills replaces a dropdown when there are ≤5 options that people switch between often. Not for actions that change data: use Button.

**Code (React, use this in the web apps):**

```tsx
import { Pill } from "@/components/ui/pill";

<Pill>All</Pill>                      {/* variant: outline (default) | primary | success | danger | ghost */}
<Pill variant="primary">This week</Pill>
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage">
<div class="ck-cap">Filter pills · one row above a list</div>
<button class="ck-pill ck-pill-on">All <span class="ck-n">21</span></button>
<button class="ck-pill">Attention <span class="ck-n">3</span></button>
<button class="ck-pill">Pending <span class="ck-n">12</span></button>
<button class="ck-pill">Done <span class="ck-n">6</span></button>
<button class="ck-pill"><svg class="ck-ic"><!-- lucide icon --></svg>More filters</button>
</div>
```

### PlacementMap

Where the commit action goes on each kind of screen. Anything that edits saves **top-right** (page SaveBar, drawer header, mobile sheet header, mobile Finish, mobile Submit). A dialog that asks a question answers **bottom-right**. A phone form **submits** top-right too; only the review screen of a voice capture sends with a full-width button at the bottom. Full rules, labels and the list of screens to fix: the "Where actions go" section.

**Reference markup (HTML + components.css):**

```html
<div class="ck-cap" style="padding:16px 16px 0">Web</div>
<div class="pm">
  <div class="pm-f"><div class="pm-web"><div class="pm-side"></div>
    <div class="pm-line" style="left:44px;top:14px;width:70px;height:9px;background:var(--foreground)"></div>
    <div class="pm-out" style="left:140px;top:12px;width:34px"></div><div class="pm-btn pm-ring" style="left:180px;top:12px;width:30px"></div>
    <div class="pm-line" style="left:44px;top:44px;width:160px"></div><div class="pm-line" style="left:44px;top:58px;width:140px"></div><div class="pm-line" style="left:44px;top:72px;width:150px"></div><div class="pm-line" style="left:44px;top:86px;width:120px"></div>
  </div><div class="pm-t">Page that edits</div><div class="pm-s">SaveBar top-right, sticky: Discard · Save. Records: Save and finish later · Submit.</div></div>

  <div class="pm-f"><div class="pm-web"><div class="pm-side"></div>
    <div class="pm-line" style="left:44px;top:14px;width:60px;height:9px;background:var(--foreground)"></div>
    <div class="pm-line" style="left:44px;top:44px;width:70px"></div><div class="pm-line" style="left:44px;top:58px;width:60px"></div>
    <div class="pm-drawer"><div class="pm-out" style="left:22px;top:10px;width:30px"></div><div class="pm-btn pm-ring" style="left:58px;top:10px;width:30px"></div>
    <div class="pm-line" style="left:10px;top:40px;width:76px"></div><div class="pm-line" style="left:10px;top:54px;width:60px"></div></div>
  </div><div class="pm-t">Side drawer that edits</div><div class="pm-s">Same corner as the page: drawer header, top-right.</div></div>

  <div class="pm-f"><div class="pm-web"><div class="pm-side"></div><div class="pm-scrim"></div>
    <div class="pm-dlg" style="left:60px;top:30px;width:120px;height:86px">
      <div class="pm-line" style="left:12px;top:12px;width:70px;height:8px;background:var(--foreground)"></div><div class="pm-line" style="left:12px;top:28px;width:96px"></div>
      <div class="pm-out" style="left:44px;top:62px;width:30px"></div><div class="pm-btn pm-ring" style="left:80px;top:62px;width:30px"></div></div>
  </div><div class="pm-t">Dialog (a question)</div><div class="pm-s">Footer bottom-right: Cancel · the verb ("Delete route").</div></div>

  <div class="pm-f"><div class="pm-web"><div class="pm-side"></div>
    <div class="pm-line" style="left:44px;top:14px;width:60px;height:9px;background:var(--foreground)"></div>
    <div class="pm-line" style="left:160px;top:16px;width:50px;height:6px;background:var(--success-bg)"></div>
    <div class="pm-line" style="left:44px;top:44px;width:160px"></div><div class="pm-line" style="left:44px;top:58px;width:120px"></div>
    <div class="pm-out" style="left:44px;top:126px;width:30px"></div><div class="pm-btn pm-ring" style="left:180px;top:126px;width:30px"></div>
  </div><div class="pm-t">Wizard</div><div class="pm-s">Back left · Next right at the end of the step. Auto-saved badge top-right, no Save button.</div></div>
</div>
<div class="ck-cap" style="padding:0 16px">Mobile</div>
<div class="pm">
  <div class="pm-f"><div class="pm-ph" style="background:var(--overlay)"><div style="position:absolute;left:0;right:0;bottom:0;top:46px;background:var(--card);border-radius:12px 12px 0 0">
    <div class="pm-line" style="left:8px;top:10px;width:20px"></div><div class="pm-btn pm-ring" style="left:58px;top:7px;width:26px"></div>
    <div class="pm-line" style="left:8px;top:34px;width:74px"></div><div class="pm-line" style="left:8px;top:48px;width:60px"></div></div>
  </div><div class="pm-t">Edit sheet</div><div class="pm-s">Cancel left · Save top-right, like web.</div></div>

  <div class="pm-f"><div class="pm-ph"><div class="pm-bar"></div>
    <div class="pm-line" style="left:8px;top:10px;width:10px"></div><div class="pm-line" style="left:24px;top:10px;width:22px;background:var(--danger-bg)"></div><div class="pm-btn pm-ring" style="left:56px;top:7px;width:28px"></div>
    <div class="pm-line" style="left:8px;top:40px;width:76px;height:18px;background:var(--inset)"></div><div class="pm-line" style="left:8px;top:64px;width:76px;height:18px;background:var(--inset)"></div>
    <div style="position:absolute;left:0;right:0;bottom:0;height:40px;border-top:1px solid var(--border)"><div class="pm-dot" style="left:37px;top:10px"></div></div>
  </div><div class="pm-t">Capturing</div><div class="pm-s">Finish top-right. Dock = capture only.</div></div>

  <div class="pm-f"><div class="pm-ph"><div class="pm-bar"></div>
    <div class="pm-line" style="left:8px;top:10px;width:10px"></div><div class="pm-line" style="left:22px;top:10px;width:24px"></div><div class="pm-btn pm-ring" style="left:52px;top:7px;width:28px"></div>
    <div class="pm-line" style="left:8px;top:40px;width:76px;height:18px;background:var(--success-bg)"></div><div class="pm-line" style="left:8px;top:64px;width:76px;height:18px;background:var(--danger-bg)"></div><div class="pm-line" style="left:8px;top:88px;width:76px;height:18px;background:var(--inset)"></div>
    <div class="pm-dot" style="left:64px;top:142px"></div>
  </div><div class="pm-t">Filling a form</div><div class="pm-s">Submit top-right, always visible. Save and finish later in ⋮.</div></div>

  <div class="pm-f"><div class="pm-ph"><div class="pm-bar"></div>
    <div class="pm-line" style="left:8px;top:38px;width:76px"></div><div class="pm-line" style="left:8px;top:52px;width:60px"></div><div class="pm-line" style="left:8px;top:66px;width:70px"></div>
    <div class="pm-out" style="left:8px;top:122px;width:76px;height:14px"></div><div class="pm-btn pm-ring" style="left:8px;top:142px;width:76px;height:16px"></div>
  </div><div class="pm-t">Review · send</div><div class="pm-s">Voice capture only: one full-width primary at the bottom, Send inspection.</div></div>
</div>
```

### Progress

Progress bar: 8px, `muted` track, `primary` fill (on mobile route progress the fill is `success-fg`). Stepper for multi-step wizards: numbered 28px dots, done = primary-muted with ✓, current = primary, next = muted; each step has a 10px uppercase "Step N" and a 13px name.

**Code (React, use this in the web apps):**

```tsx
import { Progress } from "@/components/ui/progress";
import { Stepper } from "@/components/ui/stepper";

<Progress value={60} />
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage" style="flex-direction:column;align-items:flex-start">
<div class="ck-progress"><i style="width:62%"></i></div>
<div class="ck-steps" style="max-width:640px">
<div class="ck-step done"><span class="ck-step-dot">✓</span><div><div class="ck-step-k">Step 1</div><div class="ck-step-t">Equipment</div></div></div><span class="ck-step-line"></span>
<div class="ck-step now"><span class="ck-step-dot">2</span><div><div class="ck-step-k">Step 2</div><div class="ck-step-t">Inspection points</div></div></div><span class="ck-step-line"></span>
<div class="ck-step"><span class="ck-step-dot">3</span><div><div class="ck-step-k">Step 3</div><div class="ck-step-t">Schedule</div></div></div>
</div></div>
```

### SaveBar

Where Save lives on every web page that edits something: the page header, top-right, sticky while scrolling (`inspections-v2/SaveBar.tsx` `SaveControls`, `settings/SettingsSaveBar.tsx`).

Order, left to right: status text ("All changes saved" / "3 unsaved changes" / "In progress") → **Discard changes** (outline, only when there are edits) → **Save** (primary, disabled when nothing changed). For records: **Save and finish later** (outline) → **Submit** (primary).

- One per page. Never a second Save at the bottom or a second bar that appears on scroll.
- Labels never change per screen: "Save", not "Save hierarchy (3)" — the count goes in the status text.
- Leaving with unsaved changes asks "Discard 3 unsaved changes?".
- Page actions that are not saving (Export, Duplicate, Delete) go in a ⋯ menu to the left of the status.
See the "Where actions go" section for drawers, dialogs, wizards and mobile.

**Code (React, use this in the web apps):**

```tsx
import { PageHeader } from "@/pages/inspections-v2/ui";
import { SaveControls, WithSaveBar } from "@/pages/inspections-v2/SaveBar";

{/* Every page that edits: Save lives in the sticky header, top-right. Never a second Save. */}
<WithSaveBar>
  <PageHeader
    icon={UserCheck}
    title="Route access"
    sticky
    actions={<>
      <Button asChild variant="outline"><Link to={back.to}><ArrowLeft /> {back.label}</Link></Button>
      <SaveControls />   {/* status · Discard changes · Save */}
    </>}
  />
  …
</WithSaveBar>
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage" style="flex-direction:column;align-items:stretch;gap:20px">
<div class="ck-cap">Nothing changed · Save disabled, no Discard</div>
<div class="ck-savebar"><span class="ck-sticky-note">Sticky</span>
  <div style="flex:1"><div class="ck-crumb">Routes</div><h2>Compressor round</h2></div>
  <div class="ck-savebar-actions">
  <span class="ck-status">All changes saved</span>
  <button class="ck-btn ck-btn-primary" disabled>Save</button></div>
</div>
<div class="ck-cap">With edits</div>
<div class="ck-savebar">
  <div style="flex:1"><div class="ck-crumb">Routes</div><h2>Compressor round</h2></div>
  <div class="ck-savebar-actions">
  <span class="ck-status dirty">3 unsaved</span>
  <button class="ck-btn ck-btn-outline">Discard changes</button>
  <button class="ck-btn ck-btn-primary">Save</button></div>
</div>
<div class="ck-cap">A record that is filled and sent</div>
<div class="ck-savebar">
  <div style="flex:1"><div class="ck-crumb">PO 4512</div><h2>Receiving</h2></div>
  <div class="ck-savebar-actions">
  <span class="ck-status dirty">In progress</span>
  <button class="ck-btn ck-btn-outline">Save and finish later</button>
  <button class="ck-btn ck-btn-primary">Submit</button></div>
</div>
</div>
```

### Select

Pick ONE value from a list: `<CositoSelect>` from `@/components/ui/select`. **The only dropdown for values.** Never a native `<select>`, never a hand-made popover.

Sizes match the control beside it: `md` 44px (forms, default), `sm` 36px (filter bars), `xs` 32px (inside table rows). `row` (40px) is only for the Goods Movement template editor.

Tones: use `default`. `paper`, `violet` and `blue` exist only for legacy editors and must not be used in new screens (they hard-code #e3ddd1, #e0d4fb, #cfe8f7).

- Placeholder "Select…" when empty.
- More than ~8 options → `searchable` (see Combobox).
- ≤5 options people toggle often → Pills or Tabs instead.
- On mobile → Bottom sheet (MobileSheet), not a popover.

**Code (React, use this in the web apps):**

```tsx
import { CositoSelect } from "@/components/ui/select";

{/* The ONLY value dropdown. Never a native <select> or a Radix Select. */}
<CositoSelect
  value={unit}
  onValueChange={setUnit}
  options={[{ value: "C", label: "°C" }, { value: "F", label: "°F" }]}
  size="md"          // md 44 (forms) · row 40 · sm 36 (filters) · xs 32 (in-row)
  searchable={false} // true for long lists (equipment, timezones)
/>
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage" style="align-items:flex-start">
<div class="ck-field"><span class="ck-label">Area</span><button class="ck-input ck-select"><span>Compressor room</span><span class="ck-chev"><svg class="ck-ic"><!-- lucide icon --></svg></span></button></div>
<div class="ck-field"><span class="ck-label">Frequency</span><button class="ck-input ck-select"><span class="ck-placeholder">Select…</span><span class="ck-chev"><svg class="ck-ic"><!-- lucide icon --></svg></span></button></div>
<div class="ck-field"><span class="ck-label">Unit</span>
<button class="ck-input ck-select is-open"><span>°C</span><span class="ck-chev"><svg class="ck-ic"><!-- lucide icon --></svg></span></button>
<div class="ck-menu" style="margin-top:4px">
<div class="ck-item is-sel">°C<span class="ck-tick"><svg class="ck-ic"><!-- lucide icon --></svg></span></div>
<div class="ck-item is-hl">°F</div>
<div class="ck-item">K</div>
</div></div>
<div class="ck-col"><span class="ck-label">Filter sizes</span>
<button class="ck-input ck-select ck-select-sm" style="width:180px"><span>Last 30 days</span><span class="ck-chev"><svg class="ck-ic"><!-- lucide icon --></svg></span></button>
<button class="ck-input ck-select ck-select-xs" style="width:140px"><span>Any status</span><span class="ck-chev"><svg class="ck-ic"><!-- lucide icon --></svg></span></button></div>
</div>
```

### Sidebar

Web navigation (`components/layout/Sidebar.tsx`): 240px white column, Cosito symbol (`cosito-symbol.png`, 32px) + workspace and plant, nav items 40px with lucide icon, active item = `primary-muted` fill + `primary-deep` text. Groups ("SETUP") as 10px uppercase labels. Collapses to an icon rail; on phones it is a drawer over the `overlay` scrim. Every web app (Plant Inspections, Production Formats, Goods Movement) uses this same sidebar.

**Code (React, use this in the web apps):**

```tsx
// The app shell already renders it: src/components/layout/Sidebar.tsx (inside AppShell). Do not build another.
```

**Reference markup (HTML + components.css):**

```html
<div style="display:flex">
<nav class="ck-side">
<div class="ck-brand"><img src="assets/cosito-symbol.png" alt=""><div><b>ACME Corp</b><span>Ciudad Juárez Plant</span></div></div>
<a class="ck-nav on"><svg class="ck-ic"><!-- lucide icon --></svg>Home</a>
<a class="ck-nav"><svg class="ck-ic"><!-- lucide icon --></svg>Inspection routes</a>
<a class="ck-nav"><svg class="ck-ic"><!-- lucide icon --></svg>Reports</a>
<a class="ck-nav"><svg class="ck-ic"><!-- lucide icon --></svg>Work orders</a>
<div class="ck-navgroup">Setup</div>
<a class="ck-nav"><svg class="ck-ic"><!-- lucide icon --></svg>Equipment hierarchy</a>
</nav></div>
```

### Switch

**Switch** = a setting that takes effect immediately (Photo required, Notify supervisor). **Checkbox** = choices inside a form that is saved with a button, or multi-select in a list. Label to the right, 14px. Never use a Switch for "I agree".

**Code (React, use this in the web apps):**

```tsx
import { Switch } from "@/components/ui/switch";

<Switch checked={enabled} onCheckedChange={setEnabled} />  {/* saves itself; confirm with a "Saved" toast */}
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage">
<div class="ck-cap">Switch · applies immediately</div>
<span class="ck-checkrow"><button class="ck-switch on" role="switch" aria-checked="true"><i></i></button>Photo required</span>
<span class="ck-checkrow"><button class="ck-switch" role="switch" aria-checked="false"><i></i></button>Notify supervisor</span>
<div class="ck-cap">Checkbox · part of a form that is saved</div>
<span class="ck-checkrow"><span class="ck-check on"><svg class="ck-ic"><!-- lucide icon --></svg></span>Motor</span>
<span class="ck-checkrow"><span class="ck-check"></span>Gearbox</span>
</div>
```

### Table

Lists of records on web: white card (`rounded-xl`, `shadow-card`), header row on `inset` with 11px uppercase labels, rows 13px with 12×16 padding and a `border` hairline. Row hover = `inset`. Numbers right-aligned, tabular. Status column = Badge. Row actions = a ghost ⋯ icon button → DropdownMenu at the far right. Name column carries a 12px muted sub-line. No zebra stripes, no vertical lines.

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage">
<table class="ck-table">
<thead><tr><th>Inspection point</th><th>Component</th><th>Status</th><th class="ck-num">Value</th><th></th></tr></thead>
<tbody>
<tr><td><div class="ck-strong">Bearing temperature</div><div class="ck-sub">Measurement · °C</div></td><td>Motor</td><td><span class="ck-badge ck-tone-reject">Attention</span></td><td class="ck-num">92.4</td><td style="width:48px"><button class="ck-btn ck-btn-ghost ck-btn-icon" aria-label="Actions"><svg class="ck-ic"><!-- lucide icon --></svg></button></td></tr>
<tr><td><div class="ck-strong">Oil level</div><div class="ck-sub">Condition</div></td><td>Gearbox</td><td><span class="ck-badge ck-tone-accept">OK</span></td><td class="ck-num">—</td><td><button class="ck-btn ck-btn-ghost ck-btn-icon" aria-label="Actions"><svg class="ck-ic"><!-- lucide icon --></svg></button></td></tr>
<tr><td><div class="ck-strong">Belt tension</div><div class="ck-sub">Observation</div></td><td>Drive</td><td><span class="ck-badge">Pending</span></td><td class="ck-num">—</td><td><button class="ck-btn ck-btn-ghost ck-btn-icon" aria-label="Actions"><svg class="ck-ic"><!-- lucide icon --></svg></button></td></tr>
</tbody></table>
</div>
```

### Tabs

Switch between views of the SAME object (Overview / History / Work orders): segmented control on a `muted` track, 36px. Max 5 tabs. Not for navigation between pages (that is the Sidebar) and not for filtering a list (that is Pills).

**Code (React, use this in the web apps):**

```tsx
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs";

<Tabs defaultValue="routes">
  <TabsList><TabsTrigger value="routes">Routes</TabsTrigger><TabsTrigger value="history">History</TabsTrigger></TabsList>
  <TabsContent value="routes">…</TabsContent>
</Tabs>
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage">
<div class="ck-tabs"><button class="ck-tab on">Overview</button><button class="ck-tab">History</button><button class="ck-tab">Work orders</button></div>
</div>
```

### Tooltip

Ink background, white 12px text, `radius-md`. Only to name an icon-only button or explain a truncated value. Never holds information you can't get otherwise (touch devices don't hover).

**Code (React, use this in the web apps):**

```tsx
import { Tooltip, TooltipTrigger, TooltipContent } from "@/components/ui/tooltip";

<Tooltip><TooltipTrigger asChild><Button variant="ghost" size="icon" aria-label="Export"><Download /></Button></TooltipTrigger><TooltipContent>Export</TooltipContent></Tooltip>
```

**Reference markup (HTML + components.css):**

```html
<div class="ck-stage"><button class="ck-btn ck-btn-outline ck-btn-icon" aria-label="Settings"><svg class="ck-ic"><!-- lucide icon --></svg></button><span class="ck-tip">Route settings</span></div>
```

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
