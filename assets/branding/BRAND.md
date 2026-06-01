# Pickle OS Brand Guidelines

This document defines the visual identity of Pickle OS: the logo, the complete
color palette, the system typography, and the rules for using the personal
"Brickle Pickle" mark. It is the single source of truth for any visual work on
the project. The machine-readable version of the palette lives in `tokens.css`.

---

## 1. Brand Anchors

The whole identity is built on three colors taken directly from the logo.

| Role | Hex | Description |
|---|---|---|
| Brand indigo | `#404382` | Deep indigo. The signature brand color. Used for splash, login, and shutdown backgrounds. |
| Brand green | `#C1DB94` | Light pickle green. The mascot color and the secondary accent. |
| Brand gold | `#D1C380` | Warm gold. Used for the "Ultimate" badge and small accents. |

The interactive blue used across the interface (buttons, links, focus) is
derived from the brand indigo, keeping the system coherent with the logo.

---

## 2. Logo

- The logo is a pickle shaped as a stylized "P" with a leaf, paired with the
  "PICKLE OS" wordmark.
- Master files live in `assets/branding/` (`logo.svg`, `logo.png` and the
  variants with text and background).
- Always preserve clear space around the logo equal to the height of the leaf.
- Never stretch, recolor, or rotate the logo. Use the provided files.
- On dark surfaces use the green mark directly. On light surfaces the green mark
  still works; if contrast is too low, place it over a brand indigo panel.

---

## 3. Typography

- System typeface: **Concert One** (`assets/fonts/concert-one/`).
- License: SIL Open Font License (OFL). The full license text ships with the
  font in `OFL.txt` and must travel with the font wherever it is redistributed,
  including inside the system image.
- Concert One is a rounded display typeface. Use it for the wordmark, headings,
  splash text, and large UI titles. For long body text and terminal output a
  legible fallback is used at system build time.

---

## 4. Color Palette

The palette is semantic: colors are named by their role, not by their hue. This
keeps light and dark modes consistent and makes the GTK theme straightforward to
build later. Every role exists in both light and dark mode.

### 4.1 Light Mode

#### Surfaces

| Token | Hex | Use |
|---|---|---|
| Background | `#F4F5FB` | App and desktop background. |
| Surface | `#FFFFFF` | Cards, panels, list rows. |
| Surface variant | `#EAEDF7` | Alternate or elevated surfaces, sidebars. |
| Dialog | `#FFFFFF` | Modal dialogs and popovers. |
| Brand surface | `#404382` | Deep brand panels: splash, login, lock, shutdown. |

#### Text

| Token | Hex | Use |
|---|---|---|
| Text primary | `#1C1E33` | Default text. Soft near-black with indigo tint. |
| Text secondary | `#5A5D7A` | Captions, hints, metadata. |
| Text disabled | `#A2A4BC` | Disabled labels and placeholders. |
| Text on brand | `#F4F5FB` | Text placed over brand indigo surfaces. |

#### Interactive

| Token | Hex | Use |
|---|---|---|
| Primary | `#4A52B5` | Buttons, active controls, selected state. |
| Primary hover | `#3A4090` | Hover over primary controls. |
| Primary active | `#2F3578` | Pressed primary controls. |
| On primary | `#FFFFFF` | Text and icons on primary fills. |
| Link | `#4A52B5` | Hyperlinks. |
| Link hover | `#3A4090` | Hovered hyperlinks. |
| Focus ring | `#6B73D6` | Keyboard focus outline. |
| Secondary | `#6E9F3E` | Secondary actions and green accents (accessible green). |
| Secondary hover | `#5A8530` | Hover over secondary controls. |

#### State

| Token | Hex | Soft background | Use |
|---|---|---|---|
| Success | `#3E8E41` | `#E4F1E4` | Confirmations, healthy status. |
| Warning | `#C8932F` | `#F7EFD9` | Warnings, low space alerts. |
| Error | `#C8463C` | `#F7E1DF` | Errors, destructive actions. |
| Info | `#3E78C8` | `#DEEAF7` | Neutral information. |

#### Borders

| Token | Hex | Use |
|---|---|---|
| Border | `#D8DAEA` | Default control and card borders. |
| Border strong | `#C2C5DD` | Emphasized borders, input outlines. |
| Divider | `#E7E9F4` | Thin separators between rows and sections. |

### 4.2 Dark Mode

#### Surfaces

| Token | Hex | Use |
|---|---|---|
| Background | `#16172A` | App and desktop background. |
| Surface | `#1E2038` | Cards, panels, list rows. |
| Surface variant | `#282B47` | Alternate or elevated surfaces, sidebars. |
| Dialog | `#222542` | Modal dialogs and popovers. |
| Brand surface | `#404382` | Deep brand panels: splash, login, lock, shutdown. |

#### Text

| Token | Hex | Use |
|---|---|---|
| Text primary | `#ECEDF7` | Default text. |
| Text secondary | `#A9ACC9` | Captions, hints, metadata. |
| Text disabled | `#686B86` | Disabled labels and placeholders. |
| Text on brand | `#ECEDF7` | Text placed over brand indigo surfaces. |

#### Interactive

| Token | Hex | Use |
|---|---|---|
| Primary | `#7C84E0` | Buttons, active controls, selected state. |
| Primary hover | `#9098E8` | Hover over primary controls. |
| Primary active | `#6A72CE` | Pressed primary controls. |
| On primary | `#16172A` | Text and icons on primary fills. |
| Link | `#9098E8` | Hyperlinks. |
| Link hover | `#AEB4EF` | Hovered hyperlinks. |
| Focus ring | `#9098E8` | Keyboard focus outline. |
| Secondary | `#9CC96A` | Secondary actions and green accents. |
| Secondary hover | `#B0D785` | Hover over secondary controls. |

#### State

| Token | Hex | Soft background | Use |
|---|---|---|---|
| Success | `#6BBF6A` | `#1F3320` | Confirmations, healthy status. |
| Warning | `#E0B45C` | `#3A2F18` | Warnings, low space alerts. |
| Error | `#E0685E` | `#3A1F1D` | Errors, destructive actions. |
| Info | `#6B9FE0` | `#1B2A3D` | Neutral information. |

#### Borders

| Token | Hex | Use |
|---|---|---|
| Border | `#32355A` | Default control and card borders. |
| Border strong | `#424675` | Emphasized borders, input outlines. |
| Divider | `#2A2D4D` | Thin separators between rows and sections. |

---

## 5. The "Brickle Pickle" Mark

"Brickle Pickle" is the personal maker mark behind Pickle OS. It is shown small
and discreet, never competing with the Pickle OS logo.

- Placement: bottom corner of the boot (splash) and shutdown screens.
- Size: small. It should read as a signature, not as a primary element.
- Color: brand green `#C1DB94` over the brand indigo background, or text
  secondary if placed on a light surface.
- Wording: "Brickle Pickle".
- Do not place it on application windows, dialogs, or the desktop. It belongs
  only to the start and shutdown experience and to brand or README materials.

---

## 6. Usage Notes

- Light and dark modes are switchable from system settings. Both must look
  intentional and complete. Never ship one as an afterthought of the other.
- Backgrounds are flat: a solid color or a flat image. No dynamic or animated
  wallpapers, in line with the 1 GB RAM target.
- Keep contrast accessible: body text against its surface should stay readable.
  When in doubt, prefer the higher contrast pairing.
- This palette will be iterated during the buffer weeks after testing it on real desktop mockups. 
  Treat it as a strong first version, not as frozen.
