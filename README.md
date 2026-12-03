# Swiss Grid — Obsidian Theme

**Swiss Grid** is a minimal, high-contrast Obsidian theme built around **Swiss Grid (International Typographic Style)** principles — `1px` hairline borders, sharp `2px–4px` corners, `tabular-nums` alignment, monospace metadata kickers, and zero drop-shadows.

---

## Preview

### Light Mode (Day)
![Swiss Grid Light Preview](./assets/screenshot/screenshot.png)

### Dark Mode (Night)
![Swiss Grid Dark Preview](./assets/screenshot/screenshot-dark.png)

---

## Features

- **Day & Night Modes**:
  - **Light (Architectural Paper)**: `#ffffff` primary, `#f3f4f6` secondary, `#111317` ink, `#e1e3e8` hairlines.
  - **Dark (Deep Slate Stage)**: `#0c0e12` primary, `#101318` secondary, `#edf0f5` ink, `#232833` hairlines.
- **Dynamic OKLCH Accent Engine**:
  - Uses `--base-accent: oklch(from var(--interactive-accent) l c h)` so changing **Settings → Appearance → Accent color** natively re-tints active tabs, links, sidebar selections, blockquotes, and CTA buttons.
- **Specimen-Bar Workspace Tabs**:
  - Flat monospace tabs with `1px` dividers and a `2px` `--interactive-accent` top indicator bar on the active tab.
- **3-Tier Architectural Folder Hierarchy** (File Explorer):
  - **Level 1**: `2px` solid box container (`margin: 6px 0`) with an expanded header hairline.
  - **Level 2**: `1px` (half-thickness) solid box container on `--background-secondary`.
  - **Level 3+**: Clean `1px` top separator line only (no nested box clutter).
- **Lab-Notebook Markdown & Bases**:
  - Uppercase tracked monospace `H5`/`H6` kickers, `1px` hairline Properties grid, boxed callouts, `tabular-nums` Markdown & Obsidian Bases tables, and flat `1px` buttons/inputs.

---

## Installation (Local / Manual)

1. Copy this folder into your vault's themes directory and name it `Swiss Grid`:
   ```
   <your-vault>/.obsidian/themes/Swiss Grid/
   ├── manifest.json
   └── theme.css
   ```
2. In Obsidian, run **Reload app without saving** (`Ctrl+P`) or restart Obsidian.
3. Open **Settings → Appearance → Themes** and select **Swiss Grid**.

---

## Files

- `manifest.json` — Obsidian theme metadata (`name: "Swiss Grid"`, `minAppVersion: "1.5.0"`).
- `theme.css` — Complete Light/Dark theme tokens, tab bar, 3-tier folder hierarchy, editor/callout/table styles, and OKLCH accent rules.

---

## 📄 Attribution & Acknowledgments

**Swiss Grid** is maintained by [pakcli](https://github.com/pakcli), with layout & typographic inspiration from [andrewvoirol.com](https://andrewvoirol.com/) and [getartcraft.com](https://getartcraft.com/).

## 📜 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).

