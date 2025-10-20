# Intro
Colour Override Definition files are in JSON format and read from the `assets/<namespace>/eg_text_customiser/color_overrides/` directory in a resourcepack. The [namespace](https://minecraft.wiki/w/Resource_location#Namespaces) does not matter, but ideally should be something unique like the name of your resourcepack to avoid conflicts.

There is no specific folder structure that has to be followed, meaning you can organise and name files however you like within this directory. Files of course still need to follow Minecraft's restrictions of `a-z 0-9 - _` characters only. Vanilla Minecraft will simply ignore these files so you can safely include them in the main version of your pack if you wish.

**Note:** Colour Overrides _do not_ stack, this means once a piece of text has been matched against an override, it will not be matched against any more. To avoid conflicts it is recommended to be as specific as possible and not create an override that matches against all text unconditionally.

Below is a basic example of a colour override that changes all white text to red with a black shadow:
```json
{
  "when": {
    "color": "white"
  },
  "replace_with": {
    "color": "#ff0000",
    "shadow_color": "#000000"
  },
  "properties": {}
}
```

These files are split into 3 'parts'; `when`, `replace_with`, and `properties`.

# `when` part
The `when` part contains 'tests' which will be used to match against pieces of text as they appear in-game. Most tests are simple true or false checks, however some such as `color` or `font` can be more complex

All tests in the `when` part are optional, any omitted tests will always match regardless of what properties the text has. For example, having an empty `when` part will match against _any_ piece of text (not recommended). And, as seen in the example above, specifying only the `color` property will match text with that specific colour regardless of any other properties it may have

## JSON Format
The following tests can be specified in the `when` part
|  Test  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `color` | A hexadecimal colour string, RGB integer list in 0-255 range, [Named colour](https://minecraft.wiki/w/Formatting_codes#Color_codes), or [[Colour predicate\|Colour-Predicate-Format]] | `"#ff00ff"` `[255,128,0]` `"red"` `{"type": "eg_text_customiser:sign_dye", "dye": "orange"}` | Any named colours are converted to hex before comparing, this means `"#ffffff"` and `"white"` will match the same pieces of text. Can optionally be a list containing multiple definitions of the format |
| `shadow_color` | A hexadecimal colour string, RGB integer list in 0-255 range, [Named colour](https://minecraft.wiki/w/Formatting_codes#Color_codes), or [[Colour predicate\|Colour-Predicate-Format]] | `"#ff00ff"` `[255,128,0]` `"red"` | **Only available in Minecraft 1.21.5 and up**, will be ignored in older versions! Some colour predicates may never match, more info on the [[colour predicates\|Colour-Predicate-Format]] page. Any named colours are converted to hex before comparing, this means `"#ffffff"` and `"white"` will match the same pieces of text. Can optionally be a list containing multiple definitions of the format |
| `bold` | Boolean value | `true` | Matches only bold text if true or only non-bold text if false |
| `italic` | Boolean value | `true` | Matches only italic text if true or only non-italic text if false |
| `underlined` | Boolean value | `true` | Matches only underlined text if true or only non-underlined text if false |
| `strikethrough` | Boolean value | `true` | Matches only strikethrough text if true or only non-strikethrough text if false |
| `obfuscated` | Boolean value | `true` | Matches only obfuscated text if true or only non-obfuscated text if false |
| `font` | Resource location of a font, or [[Font predicate\|Font-Predicate-Format]] | `"default"` `"minecraft:illageralt"` | Just like in other places of the game, omitting the namespace will default to `minecraft`. Can optionally be a list containing multiple definitions of the format |
| `decoration_type` | A decoration type, any of `none`, `underline`, `strikethrough` | `"underline"` | Matches against specific text decorations. For example, `"none"` matches against regular text, or `"underline"` matches against the line below underlined text. Can optionally be a list containing multiple definitions of the format |
| `charatcer` | A [[Character predicate\|Character-Predicate-Format]] | `abcd` `{"type": "eg_text_customiser:simple", "chars": "1234"}` | ⚠️ **Only available in Text Customiser 1.1.0 or higher!**. Can optionally be a list containing multiple definitions of the format |

# `replace_with` part
As you may have guessed already, the `replace_with` part contains the replacement text colours. All replacements are optional, not specifying at least one would be a bit pointless but technically is allowed

## JSON Format
The following replacements can be specified in the `replace_with` part
|  Replacement  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `color` | A hexadecimal colour string or RGB integer list in 0-255 range | `"#ff00ff"` `[255,128,0]` | |
| `shadow_color` | A hexadecimal colour string or RGB integer list in 0-255 range | `"#ff00ff"` `[255,128,0]` | If the original text had no shadow colour, this is ignored unless `force_enable_shadow` is set in the `properties` part |


# `properties` part (optional)
The `properties` part contains extra properties about a colour override

## JSON Format
The following properties can be specified in the `properties` part
|  Replacement  |  Format  |  Default  |  Notes  |
|---|---|---|---|
| `auto_generate_shadow` | Boolean value | `false` | If set to true, the shadow colour will be automatically generated based on the replacement colour. If `shadow_color` is set in the `replace_with` part, this is ignored |
| `auto_shadow_multiplier` | Float value in a 0-1 range | `0.25` | How much to darken the replacement colour by when generating the new shadow colour if `auto_generate_shadow` is enabled. Lower numbers result in darker colours |
| `force_disable_shadow` | Boolean value | `false` | **Only available in Minecraft 1.21.5 and Text Customiser 1.1.0 or higher**, will be ignored in older versions! Forces text to not have any shadow. This takes priority over `force_enable_shadow` |
| `force_enable_shadow` | Boolean value | `false` | **Only available in Minecraft 1.21.5 and up**, will be ignored in older versions! Forces text to have a shadow, regardless of if it had one originally or not. May cause weird results, use with care! |