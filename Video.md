# Video

Embed videos in your content.

## Syntax

```
![video{autoplay|mute|controls}](url)
```

Parameters:

- autoplay: 1 to enable autoplay, 0 to disable

- mute: 1 to mute the video, 0 to not

- controls: 1 to show controls, 0 to hide

## Examples

**Input:**

```
![video{1|0|1}](https://example.com/video.mp4)
```

**Output:**

```
<video src="https://example.com/video.mp4" autoplay controls class="jt-yxtus"></video>
```