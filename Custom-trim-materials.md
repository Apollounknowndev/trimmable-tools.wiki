As of v2.0.5, **modded trim materials are now natively supported**! No config changes or resource pack edits needed.

If you have a trim material added through a datapack, however, it won't show up. You'll need to add the trim material id to the config file's `extra_materials` section. For example, if you have a datapack that adds a trim material with the id `example_id:echo_shard`, the config should look like this:

```json
{
  ...
  "extra_materials": [
    "example_id:echo_shard"
  ]
}