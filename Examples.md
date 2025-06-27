This page contains some examples that can be used as a base for your own packs

## Colour Override Definition Examples

### White to red text
Replaces all white text using the `minecraft:default` font with a red colour. Does not replace the white underline and strikethrough decorations
```json
{
  "when": {
    "color": "white",
    "decoration_type": "none",
    "font": "minecraft:default"
  },
  "replace_with": {
    "color": "#fa7373",
    "shadow_color": "#b00000"
  }
}
```
![White to red text override](https://github.com/user-attachments/assets/e217c292-f2a7-48d8-90b2-fe26e82c1103)

### Custom splash text
Replaces the yellow splash text with a pink colour. Also changes the command selection as they are both the same colour
```json
{
  "when": {
    "color": "#ffff00",
    "font": "minecraft:default"
  },
  "replace_with": {
    "color": "#ff81cb",
    "shadow_color": "#7d3861"
  }
}
```
![splash to pink](https://github.com/user-attachments/assets/79b37687-0716-40f2-bc22-88c5edb88b43)
![splash to pink command suggestion](https://github.com/user-attachments/assets/fcb65e78-6433-4f71-826d-e5a2ed6d772b)

### Pink alt font
Makes all pieces of text using the `minecraft:alt` font pink
```json
{
  "when": {
    "font": "alt"
  },
  "replace_with": {
    "color": "#fb00db"
  }
}
```
![Pink alt font](https://github.com/user-attachments/assets/c0edeee3-60ae-4788-ac34-af4efe4ace43)

### Glowing sign text outline
Makes the white outline of glowing sign text aqua instead of white
```json
{
  "when": {
    "color": {
      "type": "eg_text_customiser:sign_dye",
      "dye": "black",
      "glowing": true,
      "is_glowing_outline": true
    }
  },
  "replace_with": {
    "color": "#00ffff"
  }
}
```
![glowing sign text outline override](https://github.com/user-attachments/assets/9866eba4-ad4d-4635-b102-146b3087986d)

### Blue bold strikethrough
Makes strikethrough decorations for any bold, `minecraft` namespaced font blue with an auto generated shadow colour
```json
{
  "when": {
    "bold": true,
    "decoration_type": "strikethrough",
    "font": {
      "type": "eg_text_customiser:regex",
      "regex": {
        "namespace": "^minecraft$"
      }
    }
  },
  "replace_with": {
    "color": "#0033ff"
  },
  "properties": {
    "auto_generate_shadow": true,
    "auto_shadow_multiplier": 0.1
  }
}
```

![image](https://github.com/user-attachments/assets/00e75fa2-142e-4ea6-a23a-b15707dd0279)