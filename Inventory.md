| ![slimefall version 1 of the inventory](https://i.imgur.com/3RHyxXK.png) |
|:--:| 
| *What we've got* |


| ![](https://i.imgur.com/YeHufJl.png) ![](https://i.imgur.com/JTWBDN0.png) |
|:--:| 
| *What we want* |

The inventory is made up of two components on each Unit component.  One is the Inventory itself.  It's a simple component with a reference to a list of items currently in the inventory, an int that represents the number of open slots in the inventory (max 5), and a reference to the second component, the Weapon component.  The weapon component is where we store the data for the currently equipped weapon, and we reference it during skirmishes, movement, and target selection.  

Some notes:
- Inventory function relies on including a spreadsheet in the Resources/Data/ folder called inventories.csv
- In that csv, InventoryItems are represented in as a three part string separated by pipes: {item_name}|{type}|{durability}
- one three-part InventoryItem goes in each column or Slot, and there are a max of 5 slots in an inventory.
- {item name} needs to matchup with one of the items in the Resources folder, otherwise when using it, the item will do nothing.  Might even throw an error if it can't find a matching item.

**Future changes**
---
**WRITE DATA**
- right now, we're just reading data, but as with every feature we add that interacts with our Data/ folder, we want to write to those files too, eventually.  This means persistent inventories across levels and play sessions.

**CONNECT INVENTORYITEMS TO ITEM SCRIPTABLEOBJECTS**
- For one, durability is not fully implemented.  But getting the full stats before a skirmish is important.  We need to think about how we're going to access the actual Items in corresponding InventoryItems.  Separating them works now, but eventually we want to connect them to the actual Item SOs that have the item stats so we can preview their stats in menus, & get item durability for unused weapons.

**TRADING**
- Once factions are implemented, units on the player faction should be able to trade with each other.  This means pulling up two inventories side by side and moving items from one inventory to another, including items that are equipped.