### About

<p>Ductwork is a simple mod for Minecraft Forge, which adds several tools for moving items around in Minecraft. The goal is this mod is to promote better options for automation without betraying the original design of Minecraft.</p>

***
### Grated Hopper

![](https://dl.dropboxusercontent.com/s/5hqyipdx77uiubm/grated_hopper_world.png)

<p>The Grated Hopper behaves identically to the Vanilla Hopper with one added piece of functionality. It allows the player to specify which items (up to 5) will be permitted or blocked from passing through it.</p>

<img src="https://dl.dropboxusercontent.com/s/3a0a2fxfsgnnkl7/grated_hopper_gui.png" width="256" align="left">

<p>The top inventory row is the hopper inventory. This row behaves as the traditional hopper inventory behaves, however you cannot place items into it if they aren't allowed by the filter.</p>

<p>The second inventory row is the filter inventory. There are two modes to the filter: whitelist and blacklist. Whitelist, the default setting, only allows items currently in the filter into the hopper inventory. Blacklist does the opposite, allowing any item into the hopper inventory if it is not in the filter.</p>

<img src="https://dl.dropboxusercontent.com/s/tnf53n82gtdcmci/grated_hopper_crafting_1.png" width="192" align="right">

<p>The remaining inventory space is, of course, the player's inventory.</p>

<p>There is also a button on the UI (which can be seen with a green check in the image) that will toggle between whitelist and blacklist mode.</p>

<img src="https://dl.dropboxusercontent.com/s/an8yujzpojlyd61/grated_hopper_crafting_2.png" width="192" align="right">

<p>When this button shows a green check, the hopper is in whitelist mode, while the red 'x' implies blacklist mode.</p>

<p>Just like the vanilla hopper, this hopper can be disabled by applying a redstone current.</p>
 
***
### Item Duct

![](https://dl.dropboxusercontent.com/s/sovay9j9m1zh216/item_duct_world.png)

<p>Item Ducts are similar to hoppers in that the move items from place to place. However, they cannot pull items from other inventories in the way hoppers do. Instead, they will push one item at a time into one of the (up to 5) connected inventories.</p>

<img src="https://dl.dropboxusercontent.com/s/03m57yn200punbp/item_duct_gui.png" width="256" align="left">

<p>The duct transfers items to the next container from the single inventory slot. Items can be manually passed in or pushed into the duct from another item-moving block.</p>
 
<p>If connected to multiple containers, the duct will pass one item to each in a cycle, allowing items to be distributed evenly.</p>
 
<p>The remaining inventory space is the player's inventory.</p>
 
<img src="https://dl.dropboxusercontent.com/s/wgl0ponsh9je7ju/item_duct_crafting.png" width="192" align="right">
 
<p>Due to the nature of the connections item ducts make, you cannot rejoin split ducts. As such, you will have to use a storage block (i.e. a chest) and another hopper to rejoin the ducts.</p>
 
<p>Redstone has no effect on item ducts.</p>