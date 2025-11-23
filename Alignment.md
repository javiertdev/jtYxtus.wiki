# Alignment

Align text in paragraphs or headings.

## Syntax

```
-:- Center
:-- Left
--: Right
::: Justified
```

## Examples

### Center Alignment

**Input:**

```
-:- This is centered text
```

**Output:**

```html
<p class="jt-yxtus" style="text-align: center;">This is centered text</p>
```

### Left Alignment

**Input:**

```
:-- This is left-aligned text
```

**Output:**

```html
<p class="jt-yxtus" style="text-align: left;">This is left-aligned text</p>
```

### Right Alignment

**Input:**

```
--: This is right-aligned text
```

**Output:**

```html
<p class="jt-yxtus" style="text-align: right;">This is right-aligned text</p>
```

### Justified Alignment

**Input:**

```
::: This is justified text
```

**Output:**

```html
<p class="jt-yxtus" style="text-align: justify;text-justify: inter-word;">This is justified text</p>
```

For headings, alignment is applied to the heading element itself.