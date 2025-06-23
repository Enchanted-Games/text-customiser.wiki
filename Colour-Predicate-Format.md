Colour Predicates are used in some tests in the `when` part of a [[Colour Override Definition|Colour-Override-Definition-Format]]. They can be used for more powerful colour checks such as; matching against a range of colours, matching against sign text colours, etc.

Below is an example of the sign_dye colour predicate specified as the `color` test in the `when` part:

```json
"color": {
    "type": "eg_text_customiser:sign_dye",
    "dye": "orange"
}
```

Colour Predicates are defined with a `type` field, alongside additional properties specified by the predicate type

# JSON Format
The following tests can be specified in the `when` part
|  Field  |  Format  |  Examples  |
|---|---|---|
| `type` | The resource location of a [[colour predicate type\|Colour-Predicate-Format#colour-predicate-types]] | `"eg_text_customiser:sign_dye"` `"eg_text_customiser:simple"` |
| `<type specific fields>` | Additional fields specified by the [[colour predicate type\|Colour-Predicate-Format#colour-predicate-types]] |  |

# Colour Predicate Types
Below are all the currently supported colour predicate types

## `eg_text_customiser:simple`
Performs a simple equality check on a colour

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `value` | A hexadecimal colour string, RGB integer list in 0-255 range, or [Named colour](https://minecraft.wiki/w/Formatting_codes#Color_codes) | `"#ff00ff"` `[255,128,0]` `"red"` |  |
| `strict_match_named` | Boolean value (defaults to `false`) | `false` | If false, named colours are converted to hex before comparison, effectively this means `"#ffffff"` and `"white"` for example will match the same pieces of text. If true, named colours are not converted before comparison, meaning `"#ffffff"` and `"white"` will _not_ match the same pieces of text |

## `eg_text_customiser:sign_dye`
Matches specifically against text on a sign. All fields are optional, any omitted fields will always match.

This predicate type will never match if used in `shadow_color`. It is technically possible to specify it in `shadow_color`, however this is not recommended and is a bit pointless

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `dye` | A [dye colour name](https://minecraft.wiki/w/Dye#Color_values) | `"brown"` `"red"` |  |
| `glowing` | Boolean value | `true` | If true, matches if the sign is glowing with a glow ink sac applied. If false, matches if the sign is not glowing |
| `is_glowing_outline` | Boolean value | `true` | If true, matches only the text outline if the sign is glowing. If false, matches the inner non-outline part of text |

## `eg_text_customiser:range`
Matches against a range of colours.

This predicate works per colour channel, for example `"min": [0, 0, 20]`, and `"max": [255, 0, 40]` will match any colour whose red channel is between 0 and 255, green channel is 0, and blue channel is between 20 and 40. This works the same for hexadecimal strings, however it is recommended to use RGB integer lists as they are slightly easier to understand in this context


### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `min` | A hexadecimal colour string or RGB integer list in 0-255 range | `"#ff00ff"` `[255,128,0]` |  |
| `max` | A hexadecimal colour string or RGB integer list in 0-255 range | `"#ff00ff"` `[255,128,0]` |  |
| `match_named_colors` | Boolean value (defaults to `true`) | `true` | If true, named colours are converted to hex and included in the comparison. If false, named colours are not converted or included in the comparison |