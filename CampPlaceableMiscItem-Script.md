_Extends **ObjectReference**_
## Overview
Attach this script to a Misc Item that represents the inventory item of a Placeable Object.

#### Properties
* [Required_this_item](#CampPlacementIndicator_Required_this_item)
* [Required_placement_indicator](#CampPlaceableMiscItem_Required_placement_indicator)
* [z_angle_offset](#CampPlaceableMiscItem_z_angle_offset)
* [consumable_ingredient](#CampPlaceableMiscItem_consumable_ingredient)
* [consumable_misc_item](#CampPlaceableMiscItem_consumable_misc_item)
* [consumable_cost](#CampPlaceableMiscItem_consumable_cost)
* [necessary_perk](#CampPlaceableMiscItem_necessary_perk)
* [consumable_ingredient_name](#CampPlaceableMiscItem_consumable_ingredient_name)
* [consumable_ingredient_name](#CampPlaceableMiscItem_consumable_ingredient_name)
* [consumable_ingredient_name](#CampPlaceableMiscItem_consumable_ingredient_name)

### Properties
##### <a name="CampPlacementIndicator_Required_this_item"></a>`MiscObject` Required_this_item

Required: This inventory item, the object this script is attached to. 



***
##### <a name="CampPlaceableMiscItem_Required_placement_indicator"></a>`Activator` Required_placement_indicator

Required: The object that will indicate to the player where to place this item. 



***
##### <a name="CampPlaceableMiscItem_z_angle_offset"></a>`float` z_angle_offset

Adjust Z angle (compass rotation) of placed item. Use if placed item is at a different angle than the placement indicator. 



***
##### <a name="CampPlaceableMiscItem_consumable_ingredient"></a>`Ingredient` consumable_ingredient

Optional: An ingredient that is needed and consumed when using / placing this item. Fill only the ingredient or the misc item property. 



***
##### <a name="CampPlaceableMiscItem_consumable_misc_item"></a>`MiscObject` consumable_misc_item

Optional: A misc item that is needed and consumed when using / placing this item. Fill only the ingredient or the misc item property. 



***
##### <a name="CampPlaceableMiscItem_consumable_cost"></a>`int` consumable_cost

Optional: How many of the ingredients or misc items that will be consumed when this item is used / placed. 



***
##### <a name="CampPlaceableMiscItem_necessary_perk"></a>`Perk` necessary_perk

Optional: A perk required to use / place this item. 



***
##### <a name="CampPlaceableMiscItem_consumable_ingredient_name"></a>`string` consumable_ingredient_name

Optional: The name of any required ingredient. Used if user does not have SKSE installed. 



***
##### <a name="CampPlaceableMiscItem_consumable_ingredient_name"></a>`string` consumable_ingredient_name

Optional: The name of any required misc item. Used if user does not have SKSE installed. 



***
##### <a name="CampPlaceableMiscItem_consumable_ingredient_name"></a>`string` consumable_ingredient_name

Optional: The name of any required perk. Used if user does not have SKSE installed. 



