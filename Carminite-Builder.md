The **Carminite Builder** is a functional block that builds phantom blocks in the direction the nearest player is looking in.
When activated with redstone, it will "lock on" to the nearest player. Every half a second, while active, it will build a block in the direction the player is looking in. It will stop when it hits a solid block, becomes unpowered, or builds 18 blocks, whichever comes first. 

<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/builder_building.png?raw=true" width="300" title="An active Builder, building some blocks; 7 are visible."> 

*A Builder, doing what it does best.*

After doing so, it will enter its "disabled" state. During the disabled state, the blocks will disappear in the order and timing they appeared in. When all blocks have disappeared, the Builder emit a ping noise, will become reenabled and be able to build more blocks. If the Builder is broken while it is building, the blocks it built will remain for a further 100 seconds. 

<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/builder_states.png?raw=true" width="300" title="Three Builders next to each other; from left to right, they are in their normal, active, and disabled states."> 

*There are three Builders inside you: normal, active, and eepy.*

The Builder can also break certain blocks; this is defined by the `#carminite:buildover` tag, and by default contains crops, flowers, saplings, mushrooms, vines, bamboo, cactuses, and other plants. This makes it possible to harvest a farm using the Builder. Farmland that the Builder builds over will be re-tilled when the built block disappears.

<img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/builder_farming.png?raw=true" width="300" title="A Builder being used to break crops on a farm."> 

*This is the worst farming device ever invented.*

### Recipe

| Recipe | Input | Output |
|--------|-------|--------|
| <img src="https://github.com/wompking/carminiteblocks/blob/master/wiki_images/carminite_builder_recipe.png?raw=true" width="300" title="Carminite Builder's crafting recipe">  | <ul><li>x4 [[Encased Towerwood\|Encased Towerwood]]</li><li>x1 Dispenser</li><li>x4 [[Carminite\|Carminite]]</li></ul> | <ul><li>x1 Carminite Builder</li></ul> |

### Stats for nerds

|Property name|Property|
|-|-|
| Actual item | minecraft:dropper |
| Actual block | minecraft:redstone_lamp |
| Built block | minecraft:barrier |
| CustomModelData | 550800-550811 |
| CustomItemId | carminite:carminite_builder |