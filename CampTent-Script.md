_Extends **_Camp_PlaceableObjectBase**_
## Overview
This script controls all tent behavior. Attach this script to an Activator which will serve as the player's bed roll. Attaching this script and filling out properties in the Creation Kit is how new tents are created; please see the tutorials for more information. Only 3 properties are required in order for the tent to function, with the rest optional. This script supports creating a tent with a single bed roll, a lantern, clutter, and more. See [CampTentEx](#robo33) for even more capability.

#### Properties
* [Setting_BedRollScale](#CampTent_Setting_BedRollScale)
* [Setting_BedRollScale](#CampTent_Setting_BedRollScale)
* [RequiredPositionRef_PlayerBed](#CampTent_RequiredPositionRef_PlayerBed)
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
* [PositionRef_AnimalLayDownMarker](#CampTent_PositionRef_AnimalLayDownMarker)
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
* [Camp_PlaceableObjectBase_Setting_StartUpRotation](#_Camp_PlaceableObjectBase_Setting_StartUpRotation)
* [Camp_PlaceableObjectBase_Setting_Flammable](#_Camp_PlaceableObjectBase_Setting_Flammable)

***
### Properties
##### <a name="CampTent_Setting_BedRollScale"></a>`Float` Setting_BedRollScale



***
##### <a name="CampTent_Setting_BedRollScale"></a>`Float` Setting_BedRollScale



***
##### <a name="CampTent_RequiredPositionRef_PlayerBed"></a>`ObjectReference` RequiredPositionRef_PlayerBed



***
##### <a name="CampTent_TentAsset_ShelterModel"></a>`Static` TentAsset_ShelterModel



***
##### <a name="CampTent_TentAsset_ShelterModelExterior"></a>`Static` TentAsset_ShelterModelExterior



***
##### <a name="CampTent_TentAsset_ShelterModelMaterialSnow"></a>`Static` TentAsset_ShelterModelMaterialSnow



***
##### <a name="CampTent_TentAsset_ShelterModelMaterialAsh"></a>`Static` TentAsset_ShelterModelMaterialAsh



***
##### <a name="CampTent_TentAsset_ClutterStatic1"></a>`Static` TentAsset_ClutterStatic1



***
##### <a name="CampTent_TentAsset_ClutterStatic2"></a>`Static` TentAsset_ClutterStatic2



***
##### <a name="CampTent_TentAsset_ClutterStatic3"></a>`Static` TentAsset_ClutterStatic3



***
##### <a name="CampTent_TentAsset_ClutterStatic4"></a>`Static` TentAsset_ClutterStatic4



***
##### <a name="CampTent_TentAsset_ClutterStatic5"></a>`Static` TentAsset_ClutterStatic5



***
##### <a name="CampTent_TentAsset_ShelterDestructionCollider"></a>`Activator` TentAsset_ShelterDestructionCollider



***
##### <a name="CampTent_PositionRef_FrontExitMarker"></a>`ObjectReference` PositionRef_FrontExitMarker



***
##### <a name="CampTent_PositionRef_AnimalLayDownMarker"></a>`ObjectReference` PositionRef_AnimalLayDownMarker



***
##### <a name="CampTent_PositionRef_Shelter"></a>`ObjectReference` PositionRef_Shelter



***
##### <a name="CampTent_PositionRef_Ward"></a>`ObjectReference` PositionRef_Ward



***
##### <a name="CampTent_PositionRef_Lantern1"></a>`ObjectReference` PositionRef_Lantern1



***
##### <a name="CampTent_PositionRef_ClutterStatic1"></a>`ObjectReference` PositionRef_ClutterStatic1



***
##### <a name="CampTent_PositionRef_ClutterStatic2"></a>`ObjectReference` PositionRef_ClutterStatic2



***
##### <a name="CampTent_PositionRef_ClutterStatic3"></a>`ObjectReference` PositionRef_ClutterStatic3



***
##### <a name="CampTent_PositionRef_ClutterStatic4"></a>`ObjectReference` PositionRef_ClutterStatic4



***
##### <a name="CampTent_PositionRef_ClutterStatic5"></a>`ObjectReference` PositionRef_ClutterStatic5



***
##### <a name="CampTent_PositionRef_Player_Backpack"></a>`ObjectReference` PositionRef_Player_Backpack



***
##### <a name="CampTent_PositionRef_Player_Shield"></a>`ObjectReference` PositionRef_Player_Shield



***
##### <a name="CampTent_PositionRef_Player_ShieldInterior"></a>`ObjectReference` PositionRef_Player_ShieldInterior



***
##### <a name="CampTent_PositionRef_Player_WeaponMainHand"></a>`ObjectReference` PositionRef_Player_WeaponMainHand



***
##### <a name="CampTent_PositionRef_Player_WeaponOffHand"></a>`ObjectReference` PositionRef_Player_WeaponOffHand



***
##### <a name="CampTent_PositionRef_Player_WeaponTwoHand"></a>`ObjectReference` PositionRef_Player_WeaponTwoHand



***
##### <a name="CampTent_PositionRef_Player_WeaponBow"></a>`ObjectReference` PositionRef_Player_WeaponBow



***
##### <a name="CampTent_PositionRef_Player_ArmorHelm"></a>`ObjectReference` PositionRef_Player_ArmorHelm



***
##### <a name="CampTent_PositionRef_Player_ArmorCuirass"></a>`ObjectReference` PositionRef_Player_ArmorCuirass



***
##### <a name="CampTent_PositionRef_Player_ArmorGauntlets"></a>`ObjectReference` PositionRef_Player_ArmorGauntlets



***
##### <a name="CampTent_PositionRef_Player_ArmorBoots"></a>`ObjectReference` PositionRef_Player_ArmorBoots



***
##### <a name="CampTent_PositionRef_CenterObjectOverride"></a>`ObjectReference` PositionRef_CenterObjectOverride



### Inherited Properties
##### <a name="_Camp_PlaceableObjectBase_Setting_StartUpRotation"></a>`Float` Setting_StartUpRotation



***
##### <a name="_Camp_PlaceableObjectBase_Setting_Flammable"></a>`bool` Setting_Flammable



