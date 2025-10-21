# Icon Badges

Icon badges extend **static badges** by allowing you to include an **SVG icon** on the left side.  
They are fully customizable with colors, styles, and text – just like static badges.

---

## URL Pattern
`icon/{icon}-{iconColor}/{message}-{msgBgColor}-{msgTextColor}/{style}/{label}-{labelBgColor}-{labelTextColor}`

- **`{icon}`** → Name of an SVG in `icons/` (without `.svg`).
- **`{iconColor}`** → Color of the icon (default: `#fff`).
- **`{message}`** → Text on the **right** side (message).
- **`{msgBgColor}`** → Background color for the **message**.
- **`{msgTextColor}`** → Text color for the **message**.
- **`{style}`** → Badge style (`flat`, `flat-square`, `plastic`, `round`, `for-the-badge`).
- **`{label}`** → Text on the **left** side (label, optional).
- **`{labelBgColor}`** → Background color for the **label**.
- **`{labelTextColor}`** → Text color for the **label**.

---

## Examples

### Basic Badge with Icon
`icon/github-gray/Repo-000000-fff/flat`

Result:  

![Basic Icon](https://mini-badges.rondevhub.de/icon/github-gray/Repo-000000-fff/flat)

---

### With Label + Icon
`icon/github-333/Source-0B7DBE-fff/flat/GitHub-555-fff`

Result:  

![With Label](https://mini-badges.rondevhub.de/icon/github-333/Source-0B7DBE-fff/flat/GitHub-555-fff)

---

### Emoji as Text
`icon/star-gold/👍-3a6e8f-*/round/Awesome-000-fff`

Result: 

![Emoji](https://mini-badges.rondevhub.de/icon/star-gold/👍-3a6e8f-*/round/Awesome-000-fff)

---

### Fun Example with Heart ❤️
`icon/heart-red/I❤️-000000-fff/for-the-badge/PHP-8892BF-fff`

Result:  

![Heart Example](https://mini-badges.rondevhub.de/icon/hearts-red/I❤️-000000-fff/for-the-badge/PHP-8892BF-fff)

---

## Styles

You can choose the same styles as for static badges:

| Style | Example |
| :---- | :------ |
| `flat` | ![flat](https://mini-badges.rondevhub.de/icon/github-gray/Github-000-fff/flat) |
| `flat-square` | ![flat-square](https://mini-badges.rondevhub.de/icon/github-gray/Github-000-fff/flat-square) |
| `plastic` | ![plastic](https://mini-badges.rondevhub.de/icon/github-gray/Github-000-fff/plastic) |
| `round` | ![round](https://mini-badges.rondevhub.de/icon/github-gray/Github-000-fff/round) |
| `for-the-badge` | ![for-the-badge](https://mini-badges.rondevhub.de/icon/github-gray/Github-000-fff/for-the-badge) |
| `classic`| ![flat-square](https://mini-badges.rondevhub.de/static/style/classic/classic) |
| `social`| ![flat-square](https://mini-badges.rondevhub.de/static/style/social/social) |
| `minimalist`| ![flat-square](https://mini-badges.rondevhub.de/static/style/minimalist/minimalist) |
| `pill`| ![flat-square](https://mini-badges.rondevhub.de/static/style/pill/pill) |

---

## URL Encoding and Special Characters

- `_` (underscore) → **space**  
  `icon/github/Hello_World-0B7DBE-fff/flat` → **Hello World**

- `__` (double underscore) → **underscore `_`**

- `--` (double dash) → **dash `-`**

- `*` (asterisk) → **placeholder** for default value

Example:  
`icon/github-*/My__Repo-*-fff/flat/Awesome--Project-0B7DBE-fff`

Becomes →  ![for-the-badge](https://mini-badges.rondevhub.de/icon/github-*/My__Repo-*-fff/flat/Awesome--Project-*-fff)

---

## Quick Summary

- **Extended Static Badges**: Same as static, but with icon support.  
- **Customizable**: Colors, styles, icons, emojis.  
- **Flexible**: Works with or without a label.  
- **Icon Coloring**: Icons are filled with `currentColor`, meaning the color is controlled by `{iconColor}`.  

---

## Showcase

Here are some ready-to-use icon badge examples:

- ![GitHub Repo](https://mini-badges.rondevhub.de/icon/github-333/Repo-0B7DBE-fff/flat)  
  `icon/github-333/Repo-0B7DBE-fff/flat`

- ![Stars](https://mini-badges.rondevhub.de/icon/star-gold/Stars-555-fff/round/Project-0B7DBE-fff)  
  `icon/star-gold/Stars-555-fff/round/Project-0B7DBE-fff`

- ![Love PHP](https://mini-badges.rondevhub.de/icon/heart-red/I❤️-000-fff/for-the-badge/PHP-8892BF-fff)  
  `icon/heart-red/I❤️-000-fff/for-the-badge/PHP-8892BF-fff`

---

## Cheat Sheet

| Parameter | Description | Example |
|-----------|-------------|---------|
| `{icon}` | Name of an SVG in `icons/` (no `.svg`) | `github` |
| `{iconColor}` | Icon color (hex or keyword) | `gray` |
| `{message}` | Message text (right side) | `Repo` |
| `{msgBgColor}` | Background color (message) | `0B7DBE` |
| `{msgTextColor}` | Text color (message) | `fff` |
| `{style}` | Badge style | `flat` |
| `{label}` | Label text (left side, optional) | `GitHub` |
| `{labelBgColor}` | Label background color | `555` |
| `{labelTextColor}` | Label text color | `fff` |

Example:  
`icon/github-gray/Repo-0B7DBE-fff/flat/GitHub-555-fff`

---

✨ That’s it! You now have full control over **icon badges** 🎉
