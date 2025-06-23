Colour Override Definition files are in JSON format and read from the `assets/<namespace>/eg_text_customiser/color_overrides/` directory in a resourcepack. The [namespace](https://minecraft.wiki/w/Resource_location#Namespaces) does not matter, but ideally should be something unique like the name of your resourcepack to avoid conflicts. There is no specific folder structure that has to be followed, meaning you can organise and name files however you like within this directory. Files of course still need to follow Minecraft's restrictions of `a-z 0-9 - _` characters only.

Below is a basic example of a colour override that changes all white text to red with a black shadow:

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

These files are split into 3 'parts'; `when`, `replace_with`, and `properties`.

## `when` part
The `when` part contains 'tests' which will be used to match against pieces of text as they appear in-game. Most tests are simple true or false checks, however some such as `color` or `font` can be more complex

All tests in the `when` part are optional, any omitted tests will always match regardless of what properties the text has. For example, having an empty `when` part will match against _any_ piece of text. And, as seen in the example above, specifying only the `color` property will match text with that specific colour regardless of any other properties it may have

### JSON Format
The following tests can be specified in the `when` part
|  Test  |  Notes  |  Format  |  Examples  |
|---|---|---|---|
| `color` | Can be a list containing multiple definitions of the following format|A hexadecimal colour string, RGB integer list in 0-255 range, [Named colour](https://minecraft.wiki/w/Formatting_codes#Color_codes), or Colour Predicate|`"#ff00ff"` `[255,128,0]` `"red"`|
| `shadow_color` | **Only available in Minecraft 1.21.5 and up**, will be ignored in older versions! Can be a list containing multiple definitions of the following format | A hexadecimal colour string or RGB integer list in 0-255 range | `"#ff00ff"` `[255,128,0]` |
