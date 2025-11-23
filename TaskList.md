# TaskList

Create checklists with checkboxes.

## Syntax

```
- [ ] Unchecked item
- [x] Checked item
```

## Examples

**Input:**

```
- [ ] Task 1
- [x] Task 2
```

**Output:**

```html
<ul class="jt-yxtus">
<li><input type="checkbox" disabled> Task 1</li>
<li><input type="checkbox" checked disabled> Task 2</li>
</ul>
```