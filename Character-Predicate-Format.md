Font Predicates are used in the `character` test in the `when` part of a [[Colour Override Definition|Colour-Override-Definition-Format]]. These can be used to check for specific characters

Below is an example of the `eg_text_customiser:simple` font predicate specified as the `character` test in the `when` part. This example would match against the `a`, `b`, or `c` characters

```json
"character": {
    "type": "eg_text_customiser:simple",
    "chars": "abc"
}
```
The `eg_text_customiser:simple` can also be inlined as a string, like so:
```json
"character": "abc"
```

# JSON Format
Character Predicates are defined with a `type` field, alongside additional fields specified by the predicate type

|  Field  |  Format  |  Examples  |
|---|---|---|
| `type` | The resource location of a [[character predicate type\|Character-Predicate-Format#character-predicate-types]] | `"eg_text_customiser:simple"` |
| `<type specific fields>` | Additional fields specified by the [[character predicate type\|Character-Predicate-Format#character-predicate-types]] |  |

---

# Character Predicate Types
Below are all the currently supported character predicate types

## `eg_text_customiser:simple`
Checks against a string of characters

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `chars` | String of characters to test for | `😃😄😁` `abcdefg` `\uD83D\uDE03` | This is parsed as a list of _seperate_ characters. Specifying a full word here will not check for that word specifically, rather the individual characters which make up that word |

## `eg_text_customiser:not`
Checks against a string of characters, only matches if the current character is _not_ in this list of characters

### JSON Format
|  Additional Fields  |  Format  |  Examples  |  Notes  |
|---|---|---|---|
| `chars` | String of characters to test for | `😃😄😁` `abcdefg` `\uD83D\uDE03` | This is parsed as a list of _seperate_ characters. Specifying a full word here will not check for that word specifically, rather the individual characters which make up that word |
