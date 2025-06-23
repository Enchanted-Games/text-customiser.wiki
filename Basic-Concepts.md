## Folder Structure
The mod will read files from the `assets/<namespace>/eg_text_customiser/color_overrides/` directory of a resourcepack. There is no specific folder structure that has to be followed, meaning you can organise and name files however you like within this directory. Files of course still need to follow Minecraft's restrictions of `a-z 0-9 - _` characters only

## Colour Override Files
Colour Overrides are the main way you will use this mod. Here's an example of one that changes all white text to be red with a black shadow:

```json
{
  "when": {
    "color": ["#ffffff", "white"]
  },
  "replace_with": {
    "color": "#ff0000",
    "shadow_color": "#000000"
  }
}
```

Continue reading on the main [[colour overrides page|Colour-Override-Definition-Format]]