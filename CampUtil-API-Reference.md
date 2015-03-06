## Overview
The `CampUtil` script is the primary way most mods should interact with Campfire and contains many helpful functions. To call any of the following functions, download the SDK and in your script include the line: <pre>import CampUtil</pre> Alternatively, you can call `CampUtil.FunctionName()` without importing CampUtil.

#### Global Functions
* [GetPlayerEquippedHead](#CampUtil_GetPlayerEquippedHead)
* [GetPlayerEquippedBody](#CampUtil_GetPlayerEquippedBody)
* [GetPlayerEquippedHands](#CampUtil_GetPlayerEquippedHands)
* [GetPlayerEquippedFeet](#CampUtil_GetPlayerEquippedFeet)
* [GetPlayerEquippedBackpack](#CampUtil_GetPlayerEquippedBackpack)
* [GetPlayerEquippedAmmo](#CampUtil_GetPlayerEquippedAmmo)
* [IsRefInInterior](#CampUtil_IsRefInInterior)
* [PlayerCanPlaceObjects](#CampUtil_PlayerCanPlaceObjects)
* [IsPlayerPlacingObject](#CampUtil_IsPlayerPlacingObject)
* [IsPlaceableObject](#CampUtil_IsPlaceableObject)
* [LegalToCampHere](#CampUtil_LegalToCampHere)
* [GetAreaCampingFaction](#CampUtil_GetAreaCampingFaction)


### Global Functions
#### <a name="CampUtil_GetPlayerEquippedHead"></a>GetPlayerEquippedHead

Gets the player's currently equipped head armor.

**Syntax**

    Armor function GetPlayerEquippedHead() global

**Parameters**

None

**Return Value**

The player's currently equipped head armor.

**Examples**

    Armor PlayerHelm = GetPlayerEquippedHead()

***
#### <a name="CampUtil_GetPlayerEquippedBody"></a>GetPlayerEquippedBody

Gets the player's currently equipped body armor.

**Syntax**

    Armor function GetPlayerEquippedBody() global

**Parameters**

None

**Return Value**

The player's currently equipped body armor.

**Examples**

    Armor PlayerArmor = GetPlayerEquippedBody()

***
#### <a name="CampUtil_GetPlayerEquippedHands"></a>GetPlayerEquippedHands

Gets the player's currently equipped hand armor.

**Syntax**

    Armor function GetPlayerEquippedHands() global

**Parameters**

None

**Return Value**

The player's currently equipped hand armor.

**Examples**

    Armor PlayerGauntlets = GetPlayerEquippedHands()

***
#### <a name="CampUtil_GetPlayerEquippedFeet"></a>GetPlayerEquippedFeet

Gets the player's currently equipped foot armor.

**Syntax**

    Armor function GetPlayerEquippedFeet() global

**Parameters**

None

**Return Value**

The player's currently equipped foot armor.

**Examples**

    Armor PlayerBoots = GetPlayerEquippedFeet()

***
#### <a name="CampUtil_GetPlayerEquippedBackpack"></a>GetPlayerEquippedBackpack

Gets the player's currently equipped backpack.

**Syntax**

    Armor function GetPlayerEquippedBackpack() global

**Parameters**

None

**Return Value**

The player's currently equipped backpack.

**Examples**

    Armor PlayerBackpack = GetPlayerEquippedBackpack()

**Notes**

An Armor item is considered to be a backpack if it is in the _Camp_Backpacks FormList.

***
#### <a name="CampUtil_GetPlayerEquippedAmmo"></a>GetPlayerEquippedAmmo

Gets the player's currently equipped ammo.

**Syntax**

    Ammo function GetPlayerEquippedAmmo() global

**Parameters**

None

**Return Value**

The player's currently equipped ammo.

**Examples**

    Armor PlayerArrows = GetPlayerEquippedAmmo()

***
#### <a name="CampUtil_IsRefInInterior"></a>IsRefInInterior

Whether or not the reference is in an interior cell, or a cell that "looks like" an interior.

**Syntax**

    bool function IsRefInInterior(ObjectReference akReference) global

**Parameters**

-   akReference: The object reference to check.

**Return Value**

True if the reference is in an interior or "interior-like" cell, false otherwise.

**Examples**

    ;Is the box in an interior?
    if IsRefInInterior(Box)
            Debug.Trace("Box is inside!")
    endif

**Notes**

The standard IsInInterior() function can only return whether or not the current cell is marked as an Interior. There are numerous worldspaces (such as AlftandWorld, Blackreach, BlindCliffCaveWorld, etc) that look and act like interiors, but are set as external worldspaces. This can cause IsInInterior() to return undesirable results. This function takes these known base game (and DLC) worldspaces into account when evaluating the object reference's location.

***
#### <a name="CampUtil_PlayerCanPlaceObjects"></a>PlayerCanPlaceObjects

Whether or not the player can currently place Placeable Objects (tents, etc).

**Syntax**

    bool function PlayerCanPlaceObjects(bool abShowMessage = true, bool abPlayerBusyCheck = true) global

**Parameters**

-   abShowMessage: Whether to show an informative message detailing why the player can't place a Placeable Object right now if returning false.

-   abPlayerBusyCheck: Whether or not to check if the player is already placing an object.

**Return Value**

True if the player can currently place Placeable Objects, false otherwise.

**Examples**

            if PlayerCanPlaceObjects()
                    debug.trace("The player can place objects!")
            endif

**Notes**

Reasons that this function might return false are:

-   The player is being attacked.

-   The player is already trying to place something.

-   The player is swimming.

-   The player is mounted.

-   The player is sleeping.

-   The player is sitting down.

-   The player is using another object (crafting bench, etc).

-   The player is currently transformed into a Vampire Lord or Werewolf.

***
#### <a name="CampUtil_IsPlayerPlacingObject"></a>IsPlayerPlacingObject

Whether or not the player is currently placing a Placeable Object (tent, etc).

**Syntax**

    bool function IsPlayerPlacingObject() global

**Parameters**

None

**Return Value**

True if the player is currently placing a Placeable Object, false otherwise.

**Examples**

    if IsPlayerPlacingObject()
            debug.trace("The player is placing an object right now!")
    endif

***
#### <a name="CampUtil_IsPlaceableObject"></a>IsPlaceableObject

Whether or not the Form is a Placeable Object.

**Syntax**

    bool function IsPlaceableObject(Form akBaseObject) global

**Parameters**

-   akBaseObject: The base object to check.

**Return Value**

True if the Form is a Placeable Object, false otherwise.

**Examples**

    if IsPlaceableObject()
            debug.trace("The item is a placeable object.")
    endif

***
#### <a name="CampUtil_LegalToCampHere"></a>LegalToCampHere

Whether or not the player's current location is considered a legal camping area.

**Syntax**

    bool function LegalToCampHere(bool abIgnoreSetting = false) global

**Parameters**

-   abIgnoreSetting: Whether or not to ignore Campfire's "Camping Illegal in Settled Areas" setting. If true, returns the legality of the player's current position regardless of the setting.

**Return Value**

True if player's location is a legal camping area; false otherwise.

**Examples**

    if !LegalToCampHere()
            debug.trace("We can't stop here. This is bat country.")
    endif

**Notes**

In Campfire, it is illegal for the player to place Placeable Objects inside houses, other owned buildings (inns, taverns), and within range of / inside settled areas like towns and cities.

***
#### <a name="CampUtil_GetAreaCampingFaction"></a>GetAreaCampingFaction

Returns the faction that dictates camping legality in this area.

**Syntax**

    Faction function GetAreaCampingFaction(ObjectReference akCenter) global

**Parameters**

akCenter: The object whose surroundings to check.

**Return Value**

If akCenter is in an illegal camping area, returns the faction responsible for making it illegal, else, returns None.

**Examples**

    Faction property MyCoolFaction auto
    if GetAreaCampingFaction() == MyCoolFaction
            debug.trace("MyCoolFaction are a bunch of facists for not letting me camp here!")
    endif

