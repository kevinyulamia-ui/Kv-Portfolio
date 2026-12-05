# Design Notes

My reference for colors, fonts and assets. This file doesn't affect the website.

## Palette

**Final mood:** dark, elegant, slightly witchy. Black and wine-black backgrounds, blood-red buttons, dusty-rose neutrals, and soft rose-pink text accents. Built from all the reference palettes (oxblood/mauve, rose-brown ramp, blood reds, DSGN.HOUSE crimson/rose, "witchy" reds).

| Role                       | Light mode | Dark mode |
|----------------------------|------------|-----------|
| Background                 | `#E8DEDD` (dusty rose-white) | `#0C0809` (near-black) |
| Cards / surfaces           | `#D6CBCA`  | `#1F0510` (wine-black) |
| Main text                  | `#20060A`  | `#EDE0E0` |
| Secondary text             | `#5D292C`  | `#998281` |
| Borders                    | `#B89896`  | `#3B0016` (Garnet Wine) |
| Accent text (links, tags)  | `#550204`  | `#E8A3AD` (rose pink) |
| Button background          | `#550204` (Dragon's Resin) | `#550204` |
| Button hover               | `#720000`  | `#720000` |
| Name highlight (hero)      | `#720000`  | `#D14B57` (brighter red) |
| Word highlight (professions, links) | `#550204` | `#E8A3AD` (rose pink) |

(Buttons get slightly brighter on hover. That feels more refined than darkening.)
(`#D14B57` is only for big text like your name. Too low-contrast for small text.)

### Readability rules
- `#550204` (Dragon's Resin) as **text** only in light mode. In dark mode, accent text is the rose pink `#E8A3AD`.
- `#1F0510`, `#3B0016`, `#2E000F` are backgrounds/surfaces/borders only, never text.
- Buttons: `#550204` background with light text works in both modes.
- Spare dark tones if needed (hover on cards, footer): `#2E000F` Black Cherry, `#240A0A` Cinder.

### Elegant details
- Headings in a lighter weight (Space Grotesk 400) with slight negative letter-spacing (`-1px`)
- Small uppercase labels with wide letter-spacing (`letter-spacing: 3px`)
- Thin 1px borders, small border-radius (2–4px), an outlined secondary button
- Body text Inter 300, generous line-height (1.8)

## CSS variables

```css
:root {
  --bg: #E8DEDD;
  --surface: #D6CBCA;
  --text: #20060A;
  --text-muted: #5D292C;
  --border: #B89896;
  --accent: #550204;
  --button: #550204;
  --button-hover: #720000;
  --highlight-name: #720000;
  --highlight: #550204;
}

.dark-theme {
  --bg: #0C0809;
  --surface: #1F0510;
  --text: #EDE0E0;
  --text-muted: #998281;
  --border: #3B0016;
  --accent: #E8A3AD;
  --highlight-name: #D14B57;
  --highlight: #E8A3AD;
}

/* Hero highlights */
.highlight-name {
  color: var(--highlight-name);
}

.highlight {
  color: var(--highlight);
  font-weight: 500;
}
```

Usage in HTML:

```html
<h1>Hi,<br><span class="highlight-name">I'm Kevin.</span></h1>
<p>I'm a <span class="highlight">UX/UI Designer</span> and <span class="highlight">QA Tester</span> who ...</p>

body {
  background-color: var(--bg);
  color: var(--text);
}
```

Dark mode = JavaScript adds/removes `dark-theme` on `<body>` (match the class name the course uses).

## Fonts (Google Fonts)

- **Space Grotesk**: headings and nav (weights 400, 500)
- **Inter**: body text (weights 300, 400)

```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500&family=Inter:wght@300;400&display=swap" rel="stylesheet">
```

## Logo

Hand-drawn K/Y, traced to SVG in `Assets/`:
- `logo-ink.svg` (in use) · `logo-ink-bold.svg`
- `logo-stripes.svg` · `logo-stripes-bold.svg`

Logo color: set inside the SVG file. Change `fill="currentColor"` to a palette color, e.g. `fill="#20060A"` or `fill="#720000"`.

Dark mode TODO: once the logo is colored, don't use `invert(1)` (dark red would turn cyan). Use this, only in dark mode:

```css
.dark-theme #OwnLogo {
  filter: brightness(0) invert(0.92);
}
```

## Icons

Font Awesome (free): moon `fa-solid fa-moon` / sun `fa-solid fa-sun` for the theme toggle; `fa-brands` for GitHub, LinkedIn, etc.

## Hero text

> **Hi, I'm Kevin.**
> **UX/UI Designer & QA Tester**
> I design and build visually appealing, user-friendly web applications.
