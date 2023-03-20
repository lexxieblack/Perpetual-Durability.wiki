## Client Configs
Client configs can be edited by anyone at any time, even while playing.\
They will only affect the current player and will not be applied to everyone on a server.\
There are several options you can modify, depending on your preferences:
* `enableTagTooltip`
  * Default: `true`
  * This setting will add a line of text on the tooltip of any item that will Perpetuate an item.
  * You can change the tooltip message by changing this lang key: `tooltip.perpetual_durability.perpetual.desc`.
* `enableColorfulTooltip`
  * Default: `true`
  * This setting will enable a fancy representation of the Perpetual effect on items.
  * The effect will be animated if enabled and will have rainbow colors in the month of June.
  * You can change the default `Perpetual` name by changing this lang key: `tooltip.perpetual_durability.perpetual.name`.
* `enableDebugTags`
  * Default: `true`
  * This setting will show item and block tags on the tooltip, if advanced tooltips are turned on.
* `enableDebugNBT`
  * Default: `true`
  * This setting will show item NBT on the tooltip, if advanced tooltips are turned on.

***

## Common Configs
Common configs affect how the mod interacts with the game.\
These changes will only affect single-player games, or servers when the changes have been made by the owners or admins.\
There are three options you can modify:
* `mods`
  * Default: `[]`
  * This is a list of mod names/namespaces that will be blacklisted from being perpetuated.
  * Example: `["minecraft", "mekanism"]`
* `items`
  * Default: `[]`
  * This is a list of item IDs that will be blacklisted from being perpetuated.
  * Example: `["minecraft:golden_axe"]`
* `tags`
  * Default: `[]`
  * This is a list of item tags that will be blacklisted from being perpetuated.
  * Example: `["forge:tools/swords"]`