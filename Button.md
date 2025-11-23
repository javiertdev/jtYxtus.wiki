# Button

Create clickable buttons.

## Syntax

```
[button{action|options}text](url)
```

Actions:

- download: download the file at url, options is filename
- copy: copy the url content to clipboard

## Examples

### Download Button

**Input:**

```
[button{download,myfile.pdf}Download PDF](https://example.com/file.pdf)
```

**Output:**

```html
<a href="https://example.com/file.pdf" download="myfile.pdf" class="jt-yxtus jt-yxtus-button">Download PDF</a>
```

### Copy Button

**Input:**

```
[button{copy}Copy text](Hello world)
```

**Output:**

```html
<button onclick="navigator.clipboard.writeText('Hello world')" class="jt-yxtus jt-yxtus-button">Copy text</button>
```