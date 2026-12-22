# 2027 Vision Board

A single-file, interactive vision board designed as a warm, sunlit Polaroid scrapbook. Everything lives inside [`index.html`](index.html) using plain HTML, CSS, and JavaScript—no build step, server, or external libraries required. Works on both laptops and phones.

---

## Features

- **Warm sunlit scrapbook design:** Polaroid frames with translucent washi tape, slight resting tilts, soft sunlight gradients, subtle SVG paper grain, and handwritten captions (`Caveat` from Google Fonts with local cursive fallbacks when offline).
- **6 starter themes & captions:**
  1. **Career:** *"My first day at a job I'm proud of"*
  2. **Learning:** *"I finished a project I built myself"*
  3. **Health:** *"A morning run that feels easy"*
  4. **Travel:** *"My first trip to the mountains with friends"*
  5. **Money:** *"My first real savings goal, reached"*
  6. **Family:** *"A happy dinner where I pay the bill"*
- **Drag & drop + automatic card swapping:** Move cards freely with a mouse or finger. Drop one card onto another (25%+ overlap) to highlight it and automatically swap their places with smooth animation.
- **Tap to flip:** Tap or click a card without dragging (or press `Enter` / `Space` when focused) to flip it 3D to a lined note card showing the chosen month and first step.
- **Selectable month on every card:** Cards do **not** default to January. Pick any month (`January`–`December`) directly from the dropdown on the flipped back side of a card, or inside the Add / Edit modal.
- **Add new cards:** Click **`+ Add card`** in the top bar to add more cards beyond the starter 6. The board grows vertically as new rows are added, and the top progress bar updates automatically.
- **Edit or delete any card:** Use the circular **pencil (edit)** button at the bottom-left of a card's photo area (or the **Edit** button on the flipped back side) to update its theme, caption, month, first step, or color palette—or remove it using the two-step **Delete card** → **Confirm delete** button.
- **Upload, replace, or delete photos:** Use the circular **`+`** button at the bottom-right of each card's photo frame to open the photo menu:
  - **Upload photo** / **Change photo** — picks an image from your device, resizes it cleanly (max `800px`), and compresses it to JPEG (`0.82` quality) so it persists smoothly in browser storage.
  - **Delete photo** — removes the uploaded photo and restores the colored Polaroid card.
- **Done ticks & progress bar:** Each card has an upright circular tick button at the top-right (visible on both front and back) that updates the progress bar and counter (`0 / 6 done`, updating dynamically when cards are added or removed).
- **Full reset with Undo:** Click **Reset all** to restore the original 6 cards, clear custom edits/months/photos/ticks, flip cards face-up, and reset positions. A **5-second Undo** link appears in the notification bar so you can recover immediately if clicked by mistake.
- **Responsive layout:**
  - **Laptop (`> 900px`):** Spacious 3-column scattered scrapbook layout.
  - **Compact laptop / tablet (`721px–900px`):** Scaled 3-column layout to prevent overlap.
  - **Phone (`≤ 720px`):** Readable 2-column grid with compact controls and touch-friendly dragging.
  - Separate saved positions are kept for desktop and mobile widths.

---

## How to Open

### On a laptop
1. Open the `Vision Board Challenge` folder.
2. Double-click **`index.html`** (or drag it into Chrome, Safari, Edge, or Firefox).

### On a phone
- AirDrop, email, or upload **`index.html`** to iCloud Drive / Google Drive, then open it in Safari or Chrome.
- Because all styles, scripts, and artwork are embedded in the single file, it works completely offline (only Google Fonts require internet; local fallback fonts are built in).

---

## Quick Controls Reference

| Action | How to do it |
| --- | --- |
| Move a card | Drag with mouse or finger into open space |
| Swap two cards | Drag one card onto another until the amber glow appears, then release |
| Flip a card | Tap/click without dragging (or focus card and press `Enter` / `Space`) |
| Mark done | Click the circular checkmark at the top-right of the card |
| Add / change / delete photo | Click the circular **`+`** button at the bottom-right of the photo frame |
| Edit text, month, or color | Click the circular **pencil** button (bottom-left of photo) or **Edit** on the back |
| Change month quickly | Flip the card and use the month dropdown (`Select month` → `January`–`December`) |
| Add a new card | Click **`+ Add card`** in the top bar |
| Delete a card | Open **Edit**, click **Delete card**, then click **Confirm delete** |
| Reset everything | Click **Reset all** in the top bar (click **Undo** within 5 seconds to restore) |

---

## Color Palettes

Each card can use any of six warm sunlit Polaroid palettes:

- **Terracotta** (default for Career)
- **Sage** (default for Learning)
- **Apricot** (default for Health)
- **Alpine blue** (default for Travel)
- **Honey gold** (default for Money)
- **Blush rose** (default for Family)

---

## How Data Is Saved

All changes are stored locally in your browser using **`localStorage`** under the key `visionBoard2027_v1`:

- `done` — checked/unchecked state for each card
- `photos` — compressed JPEG data URLs for uploaded photos
- `edits` — custom theme, caption, month, first step, and color for starter cards
- `customCards` — user-added cards beyond the starter 6
- `deletedIds` — starter cards removed by the user
- `positions` — saved positions separately for `desktop` and `mobile` layouts
- `zOrder` — card stacking order

> **Note:** Data stays in the browser/device where you made your edits. Clearing browser site data or clicking **Reset all** (and letting the 5-second Undo expire) removes saved changes.

---

## Project Structure

```text
Vision Board Challenge/
├── index.html   # Complete standalone app (HTML, CSS, inline SVG art, and JavaScript)
└── README.md    # Documentation and usage guide
```

### Technical Notes
- **Accessibility:** Supports keyboard focus, `Enter`/`Space` card flipping, `Escape` to close menus/modals, `aria-pressed` / `aria-expanded` / `progressbar` semantics, and `prefers-reduced-motion`.
- **Safety:** All user-entered text (theme, caption, first step) is HTML-escaped before rendering.
- **Storage resilience:** Uploaded images are automatically resized (`max 800px`) and compressed (`JPEG 0.82`) before saving. If browser storage fills up, the app shows a warning toast and keeps the previous state intact.
