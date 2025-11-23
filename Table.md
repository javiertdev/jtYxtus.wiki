# Table

Create tables with optional column alignment.

## Syntax

```
| Header 1 | Header 2 | Header 3 |
| :-- | --: | -:- |
| Cell 1 | Cell 2 | Cell 3 |
```

For alignment, use `:` in the separator row. The alignments work the same as in [Text Alignment](Alignment.md):

- `:--` for left alignment
- `--:` for right alignment
- `:-:` for center alignment
- No `:` for default (left) alignment (`---`)

## Examples

**Input:**

```
| Name | Age | City |
| :-- | --: | -:- |
| John | 25 | New York |
| Jane | 30 | London |
```

**Output:**

```html
<table class="jt-yxtus">
<thead><tr><th style="text-align: left;">Name</th><th style="text-align: right;">Age</th><th style="text-align: center;">City</th></tr></thead>
<tbody><tr><td style="text-align: left;">John</td><td style="text-align: right;">25</td><td style="text-align: center;">New York</td></tr><tr><td style="text-align: left;">Jane</td><td style="text-align: right;">30</td><td style="text-align: center;">London</td></tr></tbody>
</table>
```