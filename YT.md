# YT

Embed YouTube videos in your content.

## Syntax

```
![yt{autoplay|mute|size}](URL or ID)
```

Parameters:

- autoplay: 1 to enable autoplay, 0 to disable

- mute: 1 to mute, 0 to not

- size: width x height, e.g., 640x480

## Examples

**Input:**

```
![yt{0|0|640x480}](https://www.youtube.com/watch?v=dQw4w9WgXcQ)
```

**Output:**

```html
<iframe width="640" height="480" src="https://www.youtube.com/embed/dQw4w9WgXcQ" title="YouTube Embed from jtYxtus" frameborder="0" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen class="jt-yxtus jt-yxtus-yt"></iframe>
```