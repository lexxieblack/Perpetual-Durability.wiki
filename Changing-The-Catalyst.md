## **What is a catalyst?**
The Catalyst is the item you use to apply Perpetual on your items.\
By default this is set to be `minecraft:nether_star`.\
Any item with the `perpetual_durability:perpetual` tag will be a valid catalyst.

There are a couple ways of changing adding/removing the `perpetual` tag:
* [Data Packs](https://github.com/ladylexxie/Perpetual-Durability/wiki/Changing-The-Catalyst#data-packs)
* [KubeJS](https://github.com/ladylexxie/Perpetual-Durability/wiki/Changing-The-Catalyst#kubejs)

***

## **Data Packs**
You can learn more about **Data Packs** on the [Minecraft Wiki](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack#Tags).

To modify tags for this mod, create a `perpetual.json` file in this path:\
`.../perpetual_durability/tags/perpetual.json`

To add the tag to more items, add this to the `perpetual.json` file:
```json
{
  "values": [
    "minecraft:iron_ingot",
    "thermal:lead_ore"
  ]
}
```
This will add the tag to the Iron Ingot and Lead Ore. That means both those items *and* the Nether Star can be used as catalysts.

If you want to replace the Nether Star, you have to use the `replace` key:
```json
{
  "replace": true,
  "values": [
    "minecraft:iron_ingot",
    "thermal:lead_ore"
  ]
}
```
This will remove the tag from the Nether Star and only keep the items you give it.

***

## **KubeJS**
You can learn more about **KubeJS** here:
* **Wiki:** [1.16-1.18](https://mods.latvian.dev/books/kubejs-legacy)
* **Wiki:** [1.19](https://mods.latvian.dev/books/kubejs)
* **Source Code**: [1.16](https://github1s.com/KubeJS-Mods/KubeJS/tree/eol/1.16), [1.18](https://github1s.com/KubeJS-Mods/KubeJS/tree/1.18/main), [1.19](https://github1s.com/KubeJS-Mods/KubeJS/tree/1.19/main)
* **Discord:** [link](https://discord.gg/latviandev)

To modify tags for this mod, create (or use an existing) JavaScript file in `/kubejs/server_scripts/tags.js`\
Note that you can name the file anything you want, as long as it's a `.js` file.

Inside the script, you need to listen to the `tag` event. This is different based on what Minecraft version you're on:

* ### **For 1.19**
  ```js
  ServerEvents.tags('item', e => {
    // <<INSERT CODE HERE>>
  })
  ```
* ### **For 1.16-1.18**
  ```js
  onEvent('item.tags', e => {
    // <<INSERT CODE HERE>>
  })
  ```
The following code snippets are the same on all versions. They will need to be placed inside one of the events defined above.
```js
// adding the tag to a single item
e.add('perpetual_durability:perpetual', 'minecraft:iron_ingot')

// adding the tag to multiple items
e.add('perpetual_durability:perpetual', ['minecraft:iron_ingot', 'thermal:lead_ore'])

// removing the tag from the nether star
e.remove('perpetual_durability:perpetual', 'minecraft:nether_star')

// removing the tag from any item
e.removeAll('perpetual_durability:perpetual')
```
If you want to see what a complete script looks like, check these:
<details>
  <summary><strong>1.19</strong></summary>

  This will replace the Nether Star with Iron Ingot and Lead Ore.
  ```js
  ServerEvents.tags('item', e => {
    e.remove('perpetual_durability:perpetual', 'minecraft:nether_star')
    e.add('perpetual_durability:perpetual', ['minecraft:iron_ingot', 'thermal:lead_ore'])
  })
  ```
</details>
<br>
<details>
  <summary><strong>1.16-1.18</strong></summary>

  This will replace the Nether Star with Iron Ingot and Lead Ore.
  ```js
  onEvent('item.tags', e => {
    e.remove('perpetual_durability:perpetual', 'minecraft:nether_star')
    e.add('perpetual_durability:perpetual', ['minecraft:iron_ingot', 'thermal:lead_ore'])
  })
  ```
</details>
<br>

### If you have any more questions, don't hesitate to ask, or suggest a change/addition to the wiki!