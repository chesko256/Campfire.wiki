_Extends **_Camp_PlaceableObjectBase**_
## Overview
This script controls all tent behavior. Attach this script to an Activator which will serve as the player's bed roll. Attaching this script and filling out properties in the Creation Kit is how new tents are created; please see the tutorials for more information. Only 3 properties are required in order for the tent to function, with the rest optional. This script supports creating a tent with a single bed roll, a lantern, clutter, and more. See [CampTentEx](#robo13) for even more capability.

#### Properties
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

#### Inherited Properties
* [Camp_PlaceableObjectBase_Required_InventoryItem](#_Camp_PlaceableObjectBase_Required_InventoryItem)
* [Camp_PlaceableObjectBase_Setting_StartUpRotation](#_Camp_PlaceableObjectBase_Setting_StartUpRotation)
* [Camp_PlaceableObjectBase_Setting_Flammable](#_Camp_PlaceableObjectBase_Setting_Flammable)

***
### Properties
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



### Inherited Properties
##### <a name="_Camp_PlaceableObjectBase_Required_InventoryItem"></a>`MiscObject` Required_InventoryItem

Required: The item the player obtains when picking up this object. 



***
##### <a name="_Camp_PlaceableObjectBase_Setting_StartUpRotation"></a>`Float` Setting_StartUpRotation

Optional: The amount, in degrees, to rotate on the Z axis on start-up. 



***
##### <a name="_Camp_PlaceableObjectBase_Setting_Flammable"></a>`bool` Setting_Flammable

Optional: Whether or not this object can be destroyed by fire. 



