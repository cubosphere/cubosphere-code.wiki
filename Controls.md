# Camera Movement

Pressing **↑** or **↓** will move the camera forward and backward. Move it to the side by pressing **←** or **→** arrow. Use your mouse to look around.

# Cursor Movement

All editing processes are be done by the cursor. It is a box frame you can move through the level. Use the following keys to move it:  
**w**, **s**, **d**, **a**, **e**, **q**.

Remember that the direction of these movements are static and will not rotate with the camera. So the cursor movement may be inverted or flipped if you look from another direction. Once you have blocks inside the level you
can set the cursor on a block by targeting it with the cross-hair in the middle of the screen using your mouse and clicking the left mouse button.

# Creating Blocks

If your cursor is at a free position a new block can be spawned by pressing **SPAAAAACE**.
<!---
Geetings to Spaaaace Core
-->

# Deleting Blocks

If your cursor is on a block you can press **BACKSPACE** to remove this block.

# Moving Blocks

If a block is at the cursor position, you can press **SPACE** to select and deselect the block. When your whole cursor appears red the block inside will move with your cursor using its controls.

# Selecting Sides

To select a single side of a block simply point at it with the cross-hair and click with the left mouse button. The cursor will highlight the selected side red. If you want to select the parent block of the side you can press **SPACE**.

# Selecting Block Types

Press **b** and a menu for block type selection will appear. Once you select a block type it will be shown in the lower left of your screen. Every new block you create will be of the current selected block type. Another way to change the current block type is done by pointing with the cross-hair on a existing block side and pressing **TAB**. The type of the side will be selected as current block type.

# Setting the Player's Starting Position

Each level needs a player start position. Without this, you are not allowed to even save it. To set a player start position point at a side and press **p**. An arrow will indicate the direction the player will be looking in when you start the level. By pressing **p** again the arrow is rotated.

# Spawning and Removing Items

To spawn an item first select a side (by left clicking on it). Then press **i** to call the item selection menu. To remove the item simply choose `<none>` in this menu. A few items have properties, which can be changed by pressing **i** again on the them.

# Setting Side Properties

Depending on the side type you can change its various properties. To change them, point at a side and press **v** to pop up this menu. A detailed explanation of the variables you can change is given on [[Block and Side Variables]] page.

# Inserting and Modifying Enemies

Select a side and press the **o** key to open the enemy menu. When you first call it, you'll first have to select an enemy to create. After selection your new enemy is spawned. However, you will often have to adjust the properties of the enemy. Therefore, simply press **o** on the side again. This time, another menu will pop up. You can change the variables of the enemy (which is explained on [[Enemy Variables]] page), rotate the enemy by 90° and change or delete it (by changing the enemy to `<none>`).