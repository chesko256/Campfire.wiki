_Extends **CampTent**_
## Overview
This script is an expanded version of [CampTent](#robo54), and includes a larger number of optional properties in order to create more elaborate tents. CampTentEx includes support for up to 3 follower bed rolls, 2 additional lanterns, new clutter options, and more. As with [CampTent](#robo54), only the PlayerBed, SitFurniture, and LieDownFurniture Position References are required for the tent to work.

#### Properties
* [TentAsset_ClutterActivator1](#CampTentEx_TentAsset_ClutterActivator1)
* [TentAsset_ClutterActivator2](#CampTentEx_TentAsset_ClutterActivator2)
* [TentAsset_ClutterActivator3](#CampTentEx_TentAsset_ClutterActivator3)
* [TentAsset_ClutterActivator4](#CampTentEx_TentAsset_ClutterActivator4)
* [TentAsset_ClutterActivator5](#CampTentEx_TentAsset_ClutterActivator5)
* [TentAsset_ClutterFurniture1](#CampTentEx_TentAsset_ClutterFurniture1)
* [TentAsset_ClutterFurniture2](#CampTentEx_TentAsset_ClutterFurniture2)
* [TentAsset_ClutterFurniture3](#CampTentEx_TentAsset_ClutterFurniture3)
* [TentAsset_ClutterFurniture4](#CampTentEx_TentAsset_ClutterFurniture4)
* [TentAsset_ClutterFurniture5](#CampTentEx_TentAsset_ClutterFurniture5)
* [PositionRef_Lantern2](#CampTentEx_PositionRef_Lantern2)
* [PositionRef_Lantern3](#CampTentEx_PositionRef_Lantern3)
* [PositionRef_ClutterActivator1](#CampTentEx_PositionRef_ClutterActivator1)
* [PositionRef_ClutterActivator2](#CampTentEx_PositionRef_ClutterActivator2)
* [PositionRef_ClutterActivator3](#CampTentEx_PositionRef_ClutterActivator3)
* [PositionRef_ClutterActivator4](#CampTentEx_PositionRef_ClutterActivator4)
* [PositionRef_ClutterActivator5](#CampTentEx_PositionRef_ClutterActivator5)
* [PositionRef_ClutterFurniture1](#CampTentEx_PositionRef_ClutterFurniture1)
* [PositionRef_ClutterFurniture2](#CampTentEx_PositionRef_ClutterFurniture2)
* [PositionRef_ClutterFurniture3](#CampTentEx_PositionRef_ClutterFurniture3)
* [PositionRef_ClutterFurniture4](#CampTentEx_PositionRef_ClutterFurniture4)
* [PositionRef_ClutterFurniture5](#CampTentEx_PositionRef_ClutterFurniture5)
* [PositionRef_Follower1_Bed](#CampTentEx_PositionRef_Follower1_Bed)
* [PositionRef_Follower1_Shield](#CampTentEx_PositionRef_Follower1_Shield)
* [PositionRef_Follower1_WeaponMainHand](#CampTentEx_PositionRef_Follower1_WeaponMainHand)
* [PositionRef_Follower1_WeaponOffHand](#CampTentEx_PositionRef_Follower1_WeaponOffHand)
* [PositionRef_Follower1_WeaponTwoHand](#CampTentEx_PositionRef_Follower1_WeaponTwoHand)
* [PositionRef_Follower1_WeaponBow](#CampTentEx_PositionRef_Follower1_WeaponBow)
* [PositionRef_Follower2_Bed](#CampTentEx_PositionRef_Follower2_Bed)
* [PositionRef_Follower2_Shield](#CampTentEx_PositionRef_Follower2_Shield)
* [PositionRef_Follower2_WeaponMainHand](#CampTentEx_PositionRef_Follower2_WeaponMainHand)
* [PositionRef_Follower2_WeaponOffHand](#CampTentEx_PositionRef_Follower2_WeaponOffHand)
* [PositionRef_Follower2_WeaponTwoHand](#CampTentEx_PositionRef_Follower2_WeaponTwoHand)
* [PositionRef_Follower2_WeaponBow](#CampTentEx_PositionRef_Follower2_WeaponBow)
* [PositionRef_Follower3_Bed](#CampTentEx_PositionRef_Follower3_Bed)
* [PositionRef_Follower3_Shield](#CampTentEx_PositionRef_Follower3_Shield)
* [PositionRef_Follower3_WeaponMainHand](#CampTentEx_PositionRef_Follower3_WeaponMainHand)
* [PositionRef_Follower3_WeaponOffHand](#CampTentEx_PositionRef_Follower3_WeaponOffHand)
* [PositionRef_Follower3_WeaponTwoHand](#CampTentEx_PositionRef_Follower3_WeaponTwoHand)
* [PositionRef_Follower3_WeaponBow](#CampTentEx_PositionRef_Follower3_WeaponBow)

#### Inherited Properties
* [Camp_PlaceableObjectBase_Required_InventoryItem](#_Camp_PlaceableObjectBase_Required_InventoryItem)
* [Camp_PlaceableObjectBase_Setting_StartUpRotation](#_Camp_PlaceableObjectBase_Setting_StartUpRotation)
* [Camp_PlaceableObjectBase_Setting_Flammable](#_Camp_PlaceableObjectBase_Setting_Flammable)
* [Setting_BedRollScale](#CampTent_Setting_BedRollScale)
* [Setting_BedRollScale](#CampTent_Setting_BedRollScale)
* [RequiredPositionRef_PlayerBed](#CampTent_RequiredPositionRef_PlayerBed)
* [RequiredPositionRef_SitFurniture](#CampTent_RequiredPositionRef_SitFurniture)
* [RequiredPositionRef_LieDownFurniture](#CampTent_RequiredPositionRef_LieDownFurniture)
* [PositionRef_SpouseLieDownFurniture](#CampTent_PositionRef_SpouseLieDownFurniture)
* [TentAsset_ShelterModel](#CampTent_TentAsset_ShelterModel)
* [TentAsset_ShelterModelExterior](#CampTent_TentAsset_ShelterModelExterior)
* [TentAsset_ShelterModelMaterialSnow](#CampTent_TentAsset_ShelterModelMaterialSnow)
* [TentAsset_ShelterModelMaterialAsh](#CampTent_TentAsset_ShelterModelMaterialAsh)
* [TentAsset_ClutterStatic1](#CampTent_TentAsset_ClutterStatic1)
* [TentAsset_ClutterStatic2](#CampTent_TentAsset_ClutterStatic2)
* [TentAsset_ClutterStatic3](#CampTent_TentAsset_ClutterStatic3)
* [TentAsset_ClutterStatic4](#CampTent_TentAsset_ClutterStatic4)
* [TentAsset_ClutterStatic5](#CampTent_TentAsset_ClutterStatic5)
* [TentAsset_ShelterDestructionCollider](#CampTent_TentAsset_ShelterDestructionCollider)
* [PositionRef_FrontExitMarker](#CampTent_PositionRef_FrontExitMarker)
* [PositionRef_Shelter](#CampTent_PositionRef_Shelter)
* [PositionRef_Ward](#CampTent_PositionRef_Ward)
* [PositionRef_Lantern1](#CampTent_PositionRef_Lantern1)
* [PositionRef_ClutterStatic1](#CampTent_PositionRef_ClutterStatic1)
* [PositionRef_ClutterStatic2](#CampTent_PositionRef_ClutterStatic2)
* [PositionRef_ClutterStatic3](#CampTent_PositionRef_ClutterStatic3)
* [PositionRef_ClutterStatic4](#CampTent_PositionRef_ClutterStatic4)
* [PositionRef_ClutterStatic5](#CampTent_PositionRef_ClutterStatic5)
* [PositionRef_Player_Backpack](#CampTent_PositionRef_Player_Backpack)
* [PositionRef_Player_Shield](#CampTent_PositionRef_Player_Shield)
* [PositionRef_Player_ShieldInterior](#CampTent_PositionRef_Player_ShieldInterior)
* [PositionRef_Player_WeaponMainHand](#CampTent_PositionRef_Player_WeaponMainHand)
* [PositionRef_Player_WeaponOffHand](#CampTent_PositionRef_Player_WeaponOffHand)
* [PositionRef_Player_WeaponTwoHand](#CampTent_PositionRef_Player_WeaponTwoHand)
* [PositionRef_Player_WeaponBow](#CampTent_PositionRef_Player_WeaponBow)
* [PositionRef_Player_ArmorHelm](#CampTent_PositionRef_Player_ArmorHelm)
* [PositionRef_Player_ArmorCuirass](#CampTent_PositionRef_Player_ArmorCuirass)
* [PositionRef_Player_ArmorGauntlets](#CampTent_PositionRef_Player_ArmorGauntlets)
* [PositionRef_Player_ArmorBoots](#CampTent_PositionRef_Player_ArmorBoots)
* [PositionRef_CenterObjectOverride](#CampTent_PositionRef_CenterObjectOverride)

***
### Properties
##### <a name="CampTentEx_TentAsset_ClutterActivator1"></a>`Activator` TentAsset_ClutterActivator1

Optional: An activator to place in or around the tent. 



***
##### <a name="CampTentEx_TentAsset_ClutterActivator2"></a>`Activator` TentAsset_ClutterActivator2

Optional: An activator to place in or around the tent. 



***
##### <a name="CampTentEx_TentAsset_ClutterActivator3"></a>`Activator` TentAsset_ClutterActivator3

Optional: An activator to place in or around the tent. 



***
##### <a name="CampTentEx_TentAsset_ClutterActivator4"></a>`Activator` TentAsset_ClutterActivator4

Optional: An activator to place in or around the tent. 



***
##### <a name="CampTentEx_TentAsset_ClutterActivator5"></a>`Activator` TentAsset_ClutterActivator5

Optional: An activator to place in or around the tent. 



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture1"></a>`Furniture` TentAsset_ClutterFurniture1

Optional: A furniture object to place in or around the tent. 



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture2"></a>`Furniture` TentAsset_ClutterFurniture2

Optional: A furniture object to place in or around the tent. 



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture3"></a>`Furniture` TentAsset_ClutterFurniture3

Optional: A furniture object to place in or around the tent. 



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture4"></a>`Furniture` TentAsset_ClutterFurniture4

Optional: A furniture object to place in or around the tent. 



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture5"></a>`Furniture` TentAsset_ClutterFurniture5

Optional: A furniture object to place in or around the tent. 



***
##### <a name="CampTentEx_PositionRef_Lantern2"></a>`ObjectReference` PositionRef_Lantern2

Optional: The second lantern's position reference. 



***
##### <a name="CampTentEx_PositionRef_Lantern3"></a>`ObjectReference` PositionRef_Lantern3

Optional: The third lantern's position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterActivator1"></a>`ObjectReference` PositionRef_ClutterActivator1

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterActivator2"></a>`ObjectReference` PositionRef_ClutterActivator2

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterActivator3"></a>`ObjectReference` PositionRef_ClutterActivator3

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterActivator4"></a>`ObjectReference` PositionRef_ClutterActivator4

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterActivator5"></a>`ObjectReference` PositionRef_ClutterActivator5

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture1"></a>`ObjectReference` PositionRef_ClutterFurniture1

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture2"></a>`ObjectReference` PositionRef_ClutterFurniture2

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture3"></a>`ObjectReference` PositionRef_ClutterFurniture3

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture4"></a>`ObjectReference` PositionRef_ClutterFurniture4

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture5"></a>`ObjectReference` PositionRef_ClutterFurniture5

Optional: Clutter position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower1_Bed"></a>`ObjectReference` PositionRef_Follower1_Bed

Optional: The first follower's bed furniture position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower1_Shield"></a>`ObjectReference` PositionRef_Follower1_Shield

Optional: The first follower's shield position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower1_WeaponMainHand"></a>`ObjectReference` PositionRef_Follower1_WeaponMainHand

Optional: The first follower's main hand weapon position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower1_WeaponOffHand"></a>`ObjectReference` PositionRef_Follower1_WeaponOffHand

Optional: The first follower's off hand weapon position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower1_WeaponTwoHand"></a>`ObjectReference` PositionRef_Follower1_WeaponTwoHand

Optional: The first follower's two-handed weapon position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower1_WeaponBow"></a>`ObjectReference` PositionRef_Follower1_WeaponBow

Optional: The first follower's bow position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower2_Bed"></a>`ObjectReference` PositionRef_Follower2_Bed

Optional: The second follower's bed furniture position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower2_Shield"></a>`ObjectReference` PositionRef_Follower2_Shield

Optional: The second follower's shield position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower2_WeaponMainHand"></a>`ObjectReference` PositionRef_Follower2_WeaponMainHand

Optional: The second follower's main hand weapon position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower2_WeaponOffHand"></a>`ObjectReference` PositionRef_Follower2_WeaponOffHand

Optional: The second follower's off hand weapon position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower2_WeaponTwoHand"></a>`ObjectReference` PositionRef_Follower2_WeaponTwoHand

Optional: The second follower's two-handed weapon position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower2_WeaponBow"></a>`ObjectReference` PositionRef_Follower2_WeaponBow

Optional: The second follower's bow position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower3_Bed"></a>`ObjectReference` PositionRef_Follower3_Bed

Optional: The third follower's bed furniture position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower3_Shield"></a>`ObjectReference` PositionRef_Follower3_Shield

Optional: The third follower's shield position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower3_WeaponMainHand"></a>`ObjectReference` PositionRef_Follower3_WeaponMainHand

Optional: The third follower's main hand weapon position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower3_WeaponOffHand"></a>`ObjectReference` PositionRef_Follower3_WeaponOffHand

Optional: The third follower's off hand weapon position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower3_WeaponTwoHand"></a>`ObjectReference` PositionRef_Follower3_WeaponTwoHand

Optional: The third follower's two-handed weapon position reference. 



***
##### <a name="CampTentEx_PositionRef_Follower3_WeaponBow"></a>`ObjectReference` PositionRef_Follower3_WeaponBow

Optional: The third follower's bow position reference. 



### Inherited Properties
##### <a name="_Camp_PlaceableObjectBase_Required_InventoryItem"></a>`MiscObject` Required_InventoryItem

Required: The item the player obtains when picking up this object. 



***
##### <a name="_Camp_PlaceableObjectBase_Setting_StartUpRotation"></a>`Float` Setting_StartUpRotation

Optional: The amount, in degrees, to rotate on the Z axis on start-up. 



***
##### <a name="_Camp_PlaceableObjectBase_Setting_Flammable"></a>`bool` Setting_Flammable

Optional: Whether or not this object can be destroyed by fire. 


***
##### <a name="CampTent_Setting_BedRollScale"></a>`Float` Setting_BedRollScale

Optional: The scale to render the player's and follower's bed rolls. 1.0 by default. 



***
##### <a name="CampTent_Setting_BedRollScale"></a>`Float` Setting_BedRollScale

Optional: The compass direction adjustment applied to the player's sitting position. 0.0 by default. 



***
##### <a name="CampTent_RequiredPositionRef_PlayerBed"></a>`ObjectReference` RequiredPositionRef_PlayerBed

Required: The player's bed roll (main interactible) position reference. 



***
##### <a name="CampTent_RequiredPositionRef_SitFurniture"></a>`ObjectReference` RequiredPositionRef_SitFurniture

Required: The player's sitting furniture position reference. 



***
##### <a name="CampTent_RequiredPositionRef_LieDownFurniture"></a>`ObjectReference` RequiredPositionRef_LieDownFurniture

Required: The player's lying down furniture position reference. 



***
##### <a name="CampTent_PositionRef_SpouseLieDownFurniture"></a>`ObjectReference` PositionRef_SpouseLieDownFurniture

Required: The spouse's lying down furniture position reference. 



***
##### <a name="CampTent_TentAsset_ShelterModel"></a>`Static` TentAsset_ShelterModel

Optional: The tent static object. 



***
##### <a name="CampTent_TentAsset_ShelterModelExterior"></a>`Static` TentAsset_ShelterModelExterior

Optional: The tent static object exterior (for use with Toggle View feature). 



***
##### <a name="CampTent_TentAsset_ShelterModelMaterialSnow"></a>`Static` TentAsset_ShelterModelMaterialSnow

Optional: The tent (ShelterModel or ShelterModelExterior) with snow directional shader applied. 



***
##### <a name="CampTent_TentAsset_ShelterModelMaterialAsh"></a>`Static` TentAsset_ShelterModelMaterialAsh

Optional: The tent (ShelterModel or ShelterModelExterior) with ash directional shader applied (use _Camp_AshMaterialSolstheim1P_2 instead of a direct dependency on Dragonborn.esm) 



***
##### <a name="CampTent_TentAsset_ClutterStatic1"></a>`Static` TentAsset_ClutterStatic1

Optional: A static to place in or around the tent. 



***
##### <a name="CampTent_TentAsset_ClutterStatic2"></a>`Static` TentAsset_ClutterStatic2

Optional: A static to place in or around the tent. 



***
##### <a name="CampTent_TentAsset_ClutterStatic3"></a>`Static` TentAsset_ClutterStatic3

Optional: A static to place in or around the tent. 



***
##### <a name="CampTent_TentAsset_ClutterStatic4"></a>`Static` TentAsset_ClutterStatic4

Optional: A static to place in or around the tent. 



***
##### <a name="CampTent_TentAsset_ClutterStatic5"></a>`Static` TentAsset_ClutterStatic5

Optional: A static to place in or around the tent. 



***
##### <a name="CampTent_TentAsset_ShelterDestructionCollider"></a>`Activator` TentAsset_ShelterDestructionCollider

Optional: Activator that passes its OnHit data to this object. Used to allow hitting the shelter object to destroy the tent. 



***
##### <a name="CampTent_PositionRef_FrontExitMarker"></a>`ObjectReference` PositionRef_FrontExitMarker

Optional: Position reference of marker to move the player to when exiting a small tent. 



***
##### <a name="CampTent_PositionRef_Shelter"></a>`ObjectReference` PositionRef_Shelter

Optional: The shelter (tent, structure) position reference. 



***
##### <a name="CampTent_PositionRef_Ward"></a>`ObjectReference` PositionRef_Ward

Optional: The ward position reference. 



***
##### <a name="CampTent_PositionRef_Lantern1"></a>`ObjectReference` PositionRef_Lantern1

Optional: The first lantern's position reference. 



***
##### <a name="CampTent_PositionRef_ClutterStatic1"></a>`ObjectReference` PositionRef_ClutterStatic1

Optional: Clutter position reference. 



***
##### <a name="CampTent_PositionRef_ClutterStatic2"></a>`ObjectReference` PositionRef_ClutterStatic2

Optional: Clutter position reference. 



***
##### <a name="CampTent_PositionRef_ClutterStatic3"></a>`ObjectReference` PositionRef_ClutterStatic3

Optional: Clutter position reference. 



***
##### <a name="CampTent_PositionRef_ClutterStatic4"></a>`ObjectReference` PositionRef_ClutterStatic4

Optional: Clutter position reference. 



***
##### <a name="CampTent_PositionRef_ClutterStatic5"></a>`ObjectReference` PositionRef_ClutterStatic5

Optional: Clutter position reference. 



***
##### <a name="CampTent_PositionRef_Player_Backpack"></a>`ObjectReference` PositionRef_Player_Backpack

Optional: Position reference of player's backpack. 



***
##### <a name="CampTent_PositionRef_Player_Shield"></a>`ObjectReference` PositionRef_Player_Shield

Optional: Position reference of player's shield. 



***
##### <a name="CampTent_PositionRef_Player_ShieldInterior"></a>`ObjectReference` PositionRef_Player_ShieldInterior

Optional: Position reference of player's shield when in an interior (usually lying flat). 



***
##### <a name="CampTent_PositionRef_Player_WeaponMainHand"></a>`ObjectReference` PositionRef_Player_WeaponMainHand

Optional: Position reference of player's main hand weapon. 



***
##### <a name="CampTent_PositionRef_Player_WeaponOffHand"></a>`ObjectReference` PositionRef_Player_WeaponOffHand

Optional: Position reference of player's off hand weapon. 



***
##### <a name="CampTent_PositionRef_Player_WeaponTwoHand"></a>`ObjectReference` PositionRef_Player_WeaponTwoHand

Optional: Position reference of player's two-handed weapon. 



***
##### <a name="CampTent_PositionRef_Player_WeaponBow"></a>`ObjectReference` PositionRef_Player_WeaponBow

Optional: Position reference of player's bow. 



***
##### <a name="CampTent_PositionRef_Player_ArmorHelm"></a>`ObjectReference` PositionRef_Player_ArmorHelm

Optional: Position reference of player's head gear. 



***
##### <a name="CampTent_PositionRef_Player_ArmorCuirass"></a>`ObjectReference` PositionRef_Player_ArmorCuirass

Optional: Position reference of player's body gear. 



***
##### <a name="CampTent_PositionRef_Player_ArmorGauntlets"></a>`ObjectReference` PositionRef_Player_ArmorGauntlets

Optional: Position reference of player's hand gear. 



***
##### <a name="CampTent_PositionRef_Player_ArmorBoots"></a>`ObjectReference` PositionRef_Player_ArmorBoots

Optional: Position reference of player's foot gear. 



***
##### <a name="CampTent_PositionRef_CenterObjectOverride"></a>`ObjectReference` PositionRef_CenterObjectOverride

Optional: Set this to specify a different object as the one which all other tent objects "orbit" when rotated. Uses the Shelter or Player Bed if left blank. 



