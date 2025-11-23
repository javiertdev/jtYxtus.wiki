# Icon

Insert icons from Google Material Icons or custom icon sets.

## Syntax

```
;g-iconName; for Google Material Icons
;iconName; for custom icons
```

## Icon Types

### Google Material Icons
- Prefix with `g-`
- Uses Google's Material Symbols Outlined font
- Requires loading the Google Fonts CSS: `<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined" rel="stylesheet">`
- Example: `favorite`, `home`, `search`, `settings`

### Custom Icons
- No prefix needed
- Uses custom CSS classes like `ico-iconName`
- You need to define the CSS for `.ico-heart { /* icon styles */ }`
- Useful for custom icon fonts or SVG sprites

## Examples

**Input:**

```
;g-favorite;
;heart;
;g-home;
```

**Output:**

```html
<i class="jt-yxtus material-symbols-outlined">favorite</i>
<i class="jt-yxtus ico-heart"></i>
<i class="jt-yxtus material-symbols-outlined">home</i>
```