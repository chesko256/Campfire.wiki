_Extends **CampTent**_
## Overview
This script is an expanded version of [CampTent](#robo74), and includes a larger number of optional properties in order to create more elaborate tents. CampTentEx includes support for up to 3 follower bed rolls, 2 additional lanterns, new clutter options, and more. As with [CampTent](#robo74), only the PlayerBed, SitFurniture, and LieDownFurniture Position References are required for the tent to work.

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
* [Camp_PlaceableObjectBase_Setting_StartUpRotation](#_Camp_PlaceableObjectBase_Setting_StartUpRotation)
* [Camp_PlaceableObjectBase_Setting_Flammable](#_Camp_PlaceableObjectBase_Setting_Flammable)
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

***
### Properties
##### <a name="CampTentEx_TentAsset_ClutterActivator1"></a>`Activator` TentAsset_ClutterActivator1



***
##### <a name="CampTentEx_TentAsset_ClutterActivator2"></a>`Activator` TentAsset_ClutterActivator2



***
##### <a name="CampTentEx_TentAsset_ClutterActivator3"></a>`Activator` TentAsset_ClutterActivator3



***
##### <a name="CampTentEx_TentAsset_ClutterActivator4"></a>`Activator` TentAsset_ClutterActivator4



***
##### <a name="CampTentEx_TentAsset_ClutterActivator5"></a>`Activator` TentAsset_ClutterActivator5



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture1"></a>`Furniture` TentAsset_ClutterFurniture1



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture2"></a>`Furniture` TentAsset_ClutterFurniture2



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture3"></a>`Furniture` TentAsset_ClutterFurniture3



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture4"></a>`Furniture` TentAsset_ClutterFurniture4



***
##### <a name="CampTentEx_TentAsset_ClutterFurniture5"></a>`Furniture` TentAsset_ClutterFurniture5



***
##### <a name="CampTentEx_PositionRef_Lantern2"></a>`ObjectReference` PositionRef_Lantern2



***
##### <a name="CampTentEx_PositionRef_Lantern3"></a>`ObjectReference` PositionRef_Lantern3



***
##### <a name="CampTentEx_PositionRef_ClutterActivator1"></a>`ObjectReference` PositionRef_ClutterActivator1



***
##### <a name="CampTentEx_PositionRef_ClutterActivator2"></a>`ObjectReference` PositionRef_ClutterActivator2



***
##### <a name="CampTentEx_PositionRef_ClutterActivator3"></a>`ObjectReference` PositionRef_ClutterActivator3



***
##### <a name="CampTentEx_PositionRef_ClutterActivator4"></a>`ObjectReference` PositionRef_ClutterActivator4



***
##### <a name="CampTentEx_PositionRef_ClutterActivator5"></a>`ObjectReference` PositionRef_ClutterActivator5



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture1"></a>`ObjectReference` PositionRef_ClutterFurniture1



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture2"></a>`ObjectReference` PositionRef_ClutterFurniture2



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture3"></a>`ObjectReference` PositionRef_ClutterFurniture3



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture4"></a>`ObjectReference` PositionRef_ClutterFurniture4



***
##### <a name="CampTentEx_PositionRef_ClutterFurniture5"></a>`ObjectReference` PositionRef_ClutterFurniture5



***
##### <a name="CampTentEx_PositionRef_Follower1_Bed"></a>`ObjectReference` PositionRef_Follower1_Bed



***
##### <a name="CampTentEx_PositionRef_Follower1_Shield"></a>`ObjectReference` PositionRef_Follower1_Shield



***
##### <a name="CampTentEx_PositionRef_Follower1_WeaponMainHand"></a>`ObjectReference` PositionRef_Follower1_WeaponMainHand



***
##### <a name="CampTentEx_PositionRef_Follower1_WeaponOffHand"></a>`ObjectReference` PositionRef_Follower1_WeaponOffHand



***
##### <a name="CampTentEx_PositionRef_Follower1_WeaponTwoHand"></a>`ObjectReference` PositionRef_Follower1_WeaponTwoHand



***
##### <a name="CampTentEx_PositionRef_Follower1_WeaponBow"></a>`ObjectReference` PositionRef_Follower1_WeaponBow



***
##### <a name="CampTentEx_PositionRef_Follower2_Bed"></a>`ObjectReference` PositionRef_Follower2_Bed



***
##### <a name="CampTentEx_PositionRef_Follower2_Shield"></a>`ObjectReference` PositionRef_Follower2_Shield



***
##### <a name="CampTentEx_PositionRef_Follower2_WeaponMainHand"></a>`ObjectReference` PositionRef_Follower2_WeaponMainHand



***
##### <a name="CampTentEx_PositionRef_Follower2_WeaponOffHand"></a>`ObjectReference` PositionRef_Follower2_WeaponOffHand



***
##### <a name="CampTentEx_PositionRef_Follower2_WeaponTwoHand"></a>`ObjectReference` PositionRef_Follower2_WeaponTwoHand



***
##### <a name="CampTentEx_PositionRef_Follower2_WeaponBow"></a>`ObjectReference` PositionRef_Follower2_WeaponBow



***
##### <a name="CampTentEx_PositionRef_Follower3_Bed"></a>`ObjectReference` PositionRef_Follower3_Bed



***
##### <a name="CampTentEx_PositionRef_Follower3_Shield"></a>`ObjectReference` PositionRef_Follower3_Shield



***
##### <a name="CampTentEx_PositionRef_Follower3_WeaponMainHand"></a>`ObjectReference` PositionRef_Follower3_WeaponMainHand



***
##### <a name="CampTentEx_PositionRef_Follower3_WeaponOffHand"></a>`ObjectReference` PositionRef_Follower3_WeaponOffHand



***
##### <a name="CampTentEx_PositionRef_Follower3_WeaponTwoHand"></a>`ObjectReference` PositionRef_Follower3_WeaponTwoHand



***
##### <a name="CampTentEx_PositionRef_Follower3_WeaponBow"></a>`ObjectReference` PositionRef_Follower3_WeaponBow



### Inherited Properties
##### <a name="_Camp_PlaceableObjectBase_Setting_StartUpRotation"></a>`Float` Setting_StartUpRotation



***
##### <a name="_Camp_PlaceableObjectBase_Setting_Flammable"></a>`bool` Setting_Flammable


***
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



