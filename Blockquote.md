# Blockquote

Create blockquotes for quoting text.

## Syntax

```
> text
```

For special blockquotes:

```
> [!TYPE@Title]
> text
```

## Examples

**Input:**

```
> This is a blockquote
```

**Output:**

```html
<blockquote class="jt-yxtus">This is a blockquote</blockquote>
```

For special:

**Input:**

```
> [!NOTE@My Note]
> This is a special blockquote
```

**Output:**

```html
<blockquote class="jt-yxtus note"><div class="jt-yxtus blockquote-title">My Note</div><br/><p class="jt-yxtus">This is a special blockquote</p></blockquote>
```