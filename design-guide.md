# TechTreasure Blog — Design Brief

## 1. Visual Theme
**Cyberpunk Neon** — A high-contrast dark interface inspired by terminal displays and futuristic digital grids, built for readability and visual focus.

## 2. Color Palette
| Role | Color Name | Hex Code | Usage |
| :--- | :--- | :--- | :--- |
| **Background** | Deep Void Black | `#090a0f` | Main page background |
| **Surface** | Dark Slate Navy | `#111625` | Navigation bar container background |
| **Primary Accent** | Electric Cyan | `#00f3ff` | Nav borders, links, primary headings (`blog.html`), subheadings (`home.html`) |
| **Secondary Accent** | Neon Magenta | `#ff007f` | Main container border (`blog.html`), hover states, primary headings (`home.html`) |
| **Body Text** | Ice Cyan White | `#e0f7fa` | Paragraphs and body copy |
| **Divider** | Muted Steel | `#334155` | Dashed article separators |

## 3. Typography
* **Font Family:** `'Courier New', Courier, monospace` — reinforces a terminal/hacker aesthetic across all headings, navigation links, and body copy.
* **Hierarchy:**
  * `h1`: Uppercase or bright neon accent (`#ff007f` on Home, `#00f3ff` on Blog) for clear page identity.
  * `h2`: Contrasting neon highlight to separate sections and article titles.
  * `nav a`: Bold weight (`font-weight: bold`) with `20px` right spacing for quick scanning.

## 4. Layout Strategy
* **Centered Single-Column Container:** Both `<nav>` and `.container` use `max-width: 800px` and `margin: auto` so content stays readable on wide screens without eye strain.
* **Consistent Navigation:** A top `<nav>` bar links `home.html` and `blog.html` across both pages with smooth hover color transitions (`#00f3ff` to `#ff007f`).
* **Glow & Separation:** Subtle `box-shadow` glows (`rgba(0, 243, 255, 0.3)` and `rgba(255, 0, 127, 0.3)`) frame the main containers, while `1px dashed` bottom borders cleanly divide individual blog articles.