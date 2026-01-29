Starting in v2.1.0, adding modded support for Trimmable Tools is entirely resource pack-defined. You'd need a `trimmable_tools.json` file in the `assets/<namespace>` directory, similar in format to `sounds.json`.

The file may look something like this:
```json
{
  "tool_types": {
    "trimmable_tools:axe": [
      "my_mod:op_axe"
    ],
    "trimmable_tools:pickaxe": [
      "my_mod:op_pickaxe"
    ]
  },
  "patterns": [
    "my_mod:doomsayer"
  ],
  "materials": [
    {
      "id": "my_mod:ruby",
      "overrides": {
        "my_mod:ruby_darker": [
          "my_mod:op_pickaxe",
          "my_mod:op_axe"
        ]
      },
      "required_mod": "my_mod_ruby_compat"
    }
  ]
}
```

- `tool_types`: An optional map of tool type ids to the item models it applies to.
- `patterns`: A list of patterns. Patterns can either be a string for the pattern id or an object with the following fields:
  - `id`: The pattern id.
  - `required_mod`: The optional required mod needed for this entry to be loaded.
- `materials`: A list of materials. Materials can either be a string for the material id or an object with the following fields:
  - `id`: The material id.
  - `overrides`: An optional map of override ids to the item models it applies to.
  - `required_mod`: The optional required mod needed for this entry to be loaded.

I would **highly** recommend going to the [Misode generator](https://lithostitched.vercel.app/trimmable_tools/trimmable-tools/) for this. It has multiple presets of how to add custom material, pattern, tool type, and tool tier support.