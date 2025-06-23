## Folder Structure
The mod will read files from the `assets/<namespace>/eg_text_customiser/color_overrides/` directory of a resourcepack. There is no specific folder structure that has to be followed, meaning you can organise and name files however you like within this directory. Files of course still need to follow Minecraft's restrictions of `a-z 0-9 - _` characters only

## Color Override Files
Color Overrides are the main way you will use this mod. Here's an example of one that changes all white text to be red with a black shadow:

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

All fields in the `when` block are optional, any omitted fields will always match regardless of what properties the text has. For example, having an empty `when` block will match _any_ piece of text. And, as seen in the example above, specifying only the `color` property will match text with that specific colour and any other property