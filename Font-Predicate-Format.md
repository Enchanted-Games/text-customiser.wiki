Font Predicates are used in the `font` test in the `when` part of a [[Colour Override Definition|Colour-Override-Definition-Format]]. These can be used to do more advanced checks against font resource locations rather than a simple equality check

Below is an example of the `eg_text_customiser:regex` font predicate specified as the `font` test in the `when` part. This example would match against any font in the `minecraft` namespace which has `alt` anywhere in the path

```json
"font": {
    "type": "eg_text_customiser:regex",
    "regex": {
        "namespace": "^minecraft$",
        "path": "alt"
    }
}
```

# JSON Format
Font Predicates are defined with a `type` field, alongside additional fields specified by the predicate type

|  Field  |  Format  |  Examples  |
|---|---|---|
| `type` | The resource location of a [[font predicate type\|Font-Predicate-Format#font-predicate-types]] | `"eg_text_customiser:regex"` `"eg_text_customiser:simple"` |
| `<type specific fields>` | Additional fields specified by the [[font predicate type\|Font-Predicate-Format#font-predicate-types]] |  |

---

# Font Predicate Types
Below are all the currently supported font predicate types

## `eg_text_customiser:simple`
Performs a simple equality check on a font resource location

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `value` | A resource location string | `default` `minecraft:illageralt` | Just like in other places of the game, omitting the namespace will default to `minecraft` |

---

## `eg_text_customiser:regex`
Performs a regex test on both the namespace and path of a resource location. Additional fields provided by this font predicate type go inside a sub `regex` object (see example below).
```json
"type": "eg_text_customiser:regex",
"regex": {
    "namespace": "^minecraft$",
    "path": "alt"
}
```

If a field is omitted it will always match. For example, omitting the `path` field will match any path

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `regex.namespace` | A regular expression pattern | `.*` `^minecraft$` |  |
| `regex.path` | A regular expression pattern | `alt` `^default$` |  |

---

## `eg_text_customiser:atlas_sprite`
⚠️ **Only in Text Customiser v1.1.0 or later!**

Performs an exact check against atlas sprite glyphs such as `{atlas:gui, sprite:"minecraft:hud/heart/full"}`. Example:
```json
"type": "eg_text_customiser:atlas_sprite",
"atlas": "minecraft:gui",
"sprite": "minecraft:hud/heart/full"
```

Both fields are optional. If a field is omitted it will always match, for example, omitting the `sprite` field will match any sprite location

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `atlas` | A resource location string | `blocks` `minecraft:banner_patterns` | Just like in other places of the game, omitting the namespace will default to `minecraft` |
| `sprite` | A resource location string | `block/stone` `minecraft:hud/heart/full` | Just like in other places of the game, omitting the namespace will default to `minecraft` |

---

## `eg_text_customiser:atlas_sprite_regex`
⚠️ **Only Text Customiser v1.1.0 or later!**

Performs a regex check against atlas sprite glyph sprite and atlas locations. Example:
```json
"type": "eg_text_customiser:atlas_sprite_regex",
"atlas": {
  "namespace": "^minecraft$",
  "path": "blocks"
},
"sprite": {
  "namespace": ".*",
  "path": ".*diamond.*"
}
```

Both fields are required

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `atlas.namespace` | A regular expression pattern | `.*` `^minecraft$` |  |
| `atlas.path` | A regular expression pattern | `^blocks$` |  |
| `sprite.namespace` | A regular expression pattern | `.*` `^minecraft$` |  |
| `sprite.path` | A regular expression pattern | `.*diamond.*` |  |

---

## `eg_text_customiser:profile`
⚠️ **Only in Text Customiser v1.1.0 or later!**

Performs a check against profile glyphs such as `{player:"enchanted_games"}`. Example:
```json
"type": "eg_text_customiser:profile",
"name": "^enchanted_games$",
"hat": true
```

Both fields are optional. If a field is omitted it will always match, for example, omitting the `hat` field will match regardless of if `hat` is enabled or not.

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `name` | A regular expression pattern | `.*` `^enchanted_games$` |  |
| `hat` | Boolean value | `true` |  |
