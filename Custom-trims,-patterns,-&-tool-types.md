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