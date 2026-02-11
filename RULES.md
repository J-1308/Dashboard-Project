# Rules (Follow these to keep output clean + consistent)

## 1) Layout + structure

- Use the Odin container structure:
  - `.sidebar`, `.header`, `.main`
  - Inside `.main`: `.projects`, `.announcements`, `.trending`
- Use CSS Grid for the main layout and for nesting sub-sections.
- Prioritize readability: spacing and alignment > pixel perfection.

## 2) Typography

- Use Inter everywhere.
- Keep a simple hierarchy:
  - Page title / section headers: 600 weight
  - Labels / nav items: 500
  - Body: 400

## 3) Spacing + sizing (keep it consistent)

- Use a small spacing scale: 8px, 12px, 16px, 24px, 32px.
- Cards/panels should have consistent padding (e.g., 16px).
- Consistent rounded corners across UI (e.g., 10–12px radius).

## 4) Colors (vibe consistency)

- Sidebar: deep blue with white text/icons
- Main canvas: soft gray background
- Cards/panels: white
- Borders: subtle light gray
- Avoid random colors beyond the palette.

## 5) Icons (no local icon downloads)

- Use Material Design Icons webfont via CDN.
- Use this pattern only:
  - `<span class="mdi mdi-ICON-NAME"></span>`
- Keep icon size consistent (e.g., 20px).

## 6) Assets

- Keep all images inside `assets/`:
  - `assets/brand/` for logo
  - `assets/avatars/` for profile/trending
- Do not reference external images for avatars or logos.
- If an image is missing, use a temporary placeholder block and add a TODO comment.

## 7) Scope control

- No responsiveness required (Odin spec), but layout should not break at normal desktop widths.
- Finish layout + styling first, then content polish.
