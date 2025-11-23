# Color

Apply custom colors to text using any valid CSS color value.

## Syntax

```
!{color}(text)
```

Where `color` can be:
- Named colors (red, blue, green, etc.)
- Hex codes (#FF0000, #3366CC, etc.)
- RGB values (rgb(255,0,0), rgb(255,255,255))

## Examples

### Named Color

**Input:**

```
!{red}(This is red text)
```

**Output:**

```html
<span class="jt-yxtus" style="color:red!important">This is red text</span>
```

### Hex Color

**Input:**

```
!{#3366CC}(This is blue text)
```

**Output:**

```html
<span class="jt-yxtus" style="color:#3366CC!important">This is blue text</span>
```

### RGB Color

**Input:**

```
!{rgb(255,165,0)}(This is orange text)
```

**Output:**

```html
<span class="jt-yxtus" style="color:rgb(255,165,0)!important">This is orange text</span>
```