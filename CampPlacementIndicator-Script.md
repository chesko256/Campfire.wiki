## Overview

#### Properties
* [Required_furniture_to_place](#CampPlacementIndicator_Required_furniture_to_place)
* [Required_activator_to_place](#CampPlacementIndicator_Required_activator_to_place)
* [Required_inventory_item](#CampPlacementIndicator_Required_inventory_item)
* [height_adjustment](#CampPlacementIndicator_height_adjustment)
* [z_angle_adjustment](#CampPlacementIndicator_z_angle_adjustment)
* [snap_to_terrain](#CampPlacementIndicator_snap_to_terrain)
* [indicator_distance](#CampPlacementIndicator_indicator_distance)

### Properties
##### <a name="CampPlacementIndicator_Required_furniture_to_place"></a>`Furniture` Required_furniture_to_place

Required: The Furniture object to place with this indicator. Fill only the furniture or the activator, not both. 



***
##### <a name="CampPlacementIndicator_Required_activator_to_place"></a>`Activator` Required_activator_to_place

Required: The Activator object to place with this indicator. Fill only the furniture or the activator, not both. 



***
##### <a name="CampPlacementIndicator_Required_inventory_item"></a>`MiscObject` Required_inventory_item

Required: The Misc Item that starts this placement indicator. 



***
##### <a name="CampPlacementIndicator_height_adjustment"></a>`float` height_adjustment

(Default: 1.0) How much to adjust the placement indicator up or down. Useful if indicator is always above or below the ground. 



***
##### <a name="CampPlacementIndicator_z_angle_adjustment"></a>`float` z_angle_adjustment

(Default: 0.0) How much to adjust the placement indicator's z angle (compass rotation). Useful if indicator is always facing the wrong way. 



***
##### <a name="CampPlacementIndicator_snap_to_terrain"></a>`Bool` snap_to_terrain

(Default: True) Whether this object should rotate according to the slope of the terrain. Results in a more natural position. 



***
##### <a name="CampPlacementIndicator_indicator_distance"></a>`Float` indicator_distance

(Default: 300.0) The distance from the player to render the indicator. 



