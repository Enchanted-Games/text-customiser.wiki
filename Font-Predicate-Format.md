Font Predicates are used in the `font` test in the `when` part of a [[Colour Override Definition|Colour-Override-Definition-Format]]. These can be used to do more advanced checks against font resource locations rather than a simple equality check

Below is an example of the `eg_text_customiser:regex` colour predicate specified as the `font` test in the `when` part. This example would match against any font in the `minecraft` namespace which has `alt` anywhere in the path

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

# Font Predicate Types
Below are all the currently supported font predicate types

## `eg_text_customiser:simple`
Performs a simple equality check on a font resource location

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `value` | A resource location string | `default` `minecraft:illageralt` | Just like in other places of the game, omitting the namespace will default to `minecraft` |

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
