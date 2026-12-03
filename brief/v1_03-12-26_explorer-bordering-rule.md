# Brief v1 — Explorer Bordering Rule (`03-12-26`)

> **Target Theme:** `Swiss Grid` ([theme.css](../theme.css))  
> **Scope:** Obsidian File Explorer (`.nav-files-container`) 3-tier folder hierarchy

---

## 1. Visual Hierarchy Rules

| Folder Depth | Selector Target | Border Style | Surface / Spacing |
| :--- | :--- | :--- | :--- |
| **Level 1 (Root Folders)** | `.nav-files-container > div > .nav-folder` | `2px solid var(--background-modifier-border-hover)` | `--background-primary`, `margin: 6px 0`, `padding: 3px 4px`, `1px` bottom divider when expanded |
| **Level 2 (Subfolders)** | `> .nav-folder-children > .nav-folder` | `1px solid var(--background-modifier-border)` *(1/2 thickness)* | `--background-secondary`, `margin: 4px 0`, `padding: 2px 3px`, no extra title bottom border |
| **Level 3+ (Deep Nested)** | `> .nav-folder-children .nav-folder` | **No box border** — `border-top: 1px solid var(--background-modifier-border)` only | Transparent background, `border-radius: 0`, `:first-of-type` omits `border-top` |

---

## 2. Anti-Clutter & Guardrails

1. **Zero Double Lines**: Expanded Level 2 `.nav-folder-title` elements do not draw a `border-bottom`, and the first Level 3+ `.nav-folder:first-of-type` suppresses `border-top` so adjacent lines never stack.
2. **Interactive Accent Hover**: Hovering Level 1 or Level 2 boxes shifts their border to `var(--interactive-accent)`.
3. **Compact Indentation**: Inside Level 1 and Level 2 boxes, `.nav-folder-children` uses `padding-inline-start: 6px`, `margin-inline-start: 0`, and `border-inline-start: none` to eliminate redundant vertical guide lines and keep deep note titles readable in narrow sidebars.

---

## 3. CSS Reference (`theme.css`)

```css
/* Level 1: 2px Thick Box */
.nav-files-container > div > .nav-folder {
  border: 2px solid var(--background-modifier-border-hover);
  border-radius: var(--radius-s);
  background-color: var(--background-primary);
  margin: 6px 0;
  padding: 3px 4px;
}

/* Level 2: 1px (1/2) Box */
.nav-files-container > div > .nav-folder > .nav-folder-children > .nav-folder {
  border: 1px solid var(--background-modifier-border);
  border-radius: var(--radius-s);
  background-color: var(--background-secondary);
  margin: 4px 0;
  padding: 2px 3px;
}

/* Level 3+: 1-Line Separator Only */
.nav-files-container > div > .nav-folder > .nav-folder-children > .nav-folder > .nav-folder-children .nav-folder {
  border: none;
  border-top: 1px solid var(--background-modifier-border);
  border-radius: 0;
  background-color: transparent;
  margin: 2px 0 0 0;
  padding: 2px 0 0 0;
}

.nav-files-container > div > .nav-folder > .nav-folder-children > .nav-folder > .nav-folder-children .nav-folder:first-of-type {
  border-top: none;
  margin-top: 0;
  padding-top: 0;
}
```
