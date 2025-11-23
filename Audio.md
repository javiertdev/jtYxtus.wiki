# Audio

Embed audio files in your content.

## Syntax

```
![audio{autoplay|mute|controls}](url)
```

Parameters:

- autoplay: 1 to enable autoplay, 0 to disable

- mute: 1 to mute the audio, 0 to not

- controls: 1 to show controls, 0 to hide

## Examples

**Input:**

```
![audio{0|0|1}](https://example.com/audio.mp3)
```

**Output:**

```html
<audio src="https://example.com/audio.mp3" controls class="jt-yxtus"></audio>
```