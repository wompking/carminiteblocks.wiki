## Installing

Download the resource pack and datapack from the [releases](https://github.com/wompking/carminiteblocks/releases).

First, unzip the resource pack and put it in your `minecraft/resourcepacks` folder. Activate it by going to the "Resource Packs" menu and moving the newly installed file to the right side.

Second, unzip the datapack and put it in your `minecraft/saves/<save name>/datapacks` folder. Load up your world and type `/reload` in the console. A load message should appear; if not, make sure that the datapack is in the right folder and is enabled using the `/datapack enable` command. If you see a nonsensical message, the resourcepack hasn't loaded correctly. Make sure it's in the right folder and is activated in the resourcepacks menu.

## Uninstalling

First, run the command `/function carminite:uninstall`. This will remove all related scoreboards, and cause all custom blocks to break and drop their items. A removal message should appear. Remove the datapack from your datapacks folder, or alternatively just deactivate it with `/datapack disable`. Optionally, you can then now remove/deactivate the resourcepack.

Note that disabling the datapack will *not* disable the fact that the custom blocks can be placed, but it will disable the fact that the custom blocks turn into actual custom blocks when placed. Instead, they will turn into droppers with barriers in them. Go figure.

In addition to this, when the datapack is disabled, Ghast Meat, Carminite Apples, and Carminite Tools will lose their special properties. Along with all of the machines also not working. And breaking/pushing the custom blocks won't work, and just leave a weird shell of a block behind. You should probably just run `/function carminite:uninstall` before disabling.

## Images

<img src="https://media.discordapp.net/attachments/761101923088334861/762144172307120138/Screenshot_2020-10-04_at_11.43.47.png" width="300" title="The reload message produced by the Carminite Blocks datapack"> 

*The reload message produced by the Carminite Blocks datapack*

<img src="https://media.discordapp.net/attachments/761101923088334861/762146532631248936/Screenshot_2020-10-04_at_11.52.58.png" width="300" title="The reload message produced by the Carminite Blocks datapack when the resourcepack is not installed"> 

*The reload message produced by the Carminite Blocks datapack when the resourcepack is not installed*

<img src="https://media.discordapp.net/attachments/761101923088334861/762146913755070494/Screenshot_2020-10-04_at_11.54.41.png" width="300" title="The uninstall message produced by the Carminite Blocks datapack"> 

*The uninstall message produced by the Carminite Blocks datapack*