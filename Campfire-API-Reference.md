## Overview
The CampUtil script is the primary way most mods should interact with Campfire and contains many helpful functions. To call any of the functions mentioned on this page, download the SDK and in your script include the line:
	import CampUtil
Alternatively, you can call <pre>CampUtil.FunctionName()</pre> without importing CampUtil.

### Functions
* [GetAPI](#CampUtil_GetAPI)
* [GetPlayerEquippedAmmo](#CampUtil_GetPlayerEquippedAmmo)
* [GetPlayerEquippedBackpack](#CampUtil_GetPlayerEquippedBackpack)
* [GetPlayerEquippedBody](#CampUtil_GetPlayerEquippedBody)
* [GetPlayerEquippedFeet](#CampUtil_GetPlayerEquippedFeet)
* [GetPlayerEquippedHands](#CampUtil_GetPlayerEquippedHands)
* [GetPlayerEquippedHead](#CampUtil_GetPlayerEquippedHead)
* [IsPlaceableObject](#CampUtil_IsPlaceableObject)
* [IsPlayerPlacingObject](#CampUtil_IsPlayerPlacingObject)
* [IsRefInInterior](#CampUtil_IsRefInInterior)
* [LegalToCampHere](#CampUtil_LegalToCampHere)
* [PlayerCanPlaceObjects](#CampUtil_PlayerCanPlaceObjects)

## Functions

### <a name="CampUtil_GetAPI"></a>CampUtil/GetAPI

**Description**

Gets the CampfireAPI script so that its member functions can be called. Generally not used; use CampUtil member functions to interact with the Campfire API instead.

**Syntax**

    CampfireAPI function GetAPI() global

**Parameters**

None

**Return value**

The CampfireAPI script instance.

**Examples**

            CampfireAPI Campfire = GetAPI()
            if Campfire == none
                    RaiseCampAPIError()
                    return None
            endif

***
### <a name="CampUtil_GetPlayerEquippedAmmo"></a>CampUtil/GetPlayerEquippedAmmo

**Description**

Gets the player's currently equipped ammo.

**Syntax**

    Ammo function GetPlayerEquippedAmmo() global

**Parameters**

None

**Return value**

The player's currently equipped ammo.

**Examples**

            Armor PlayerArrows = GetPlayerEquippedAmmo()

***
### <a name="CampUtil_GetPlayerEquippedBackpack"></a>CampUtil/GetPlayerEquippedBackpack

**Description**

Gets the player's currently equipped backpack.

**Syntax**

    Armor function GetPlayerEquippedBackpack() global

**Parameters**

None

**Return value**

The player's currently equipped backpack.

**Examples**

            Armor PlayerBackpack = GetPlayerEquippedBackpack()

**Notes**

An Armor item is considered to be a backpack if it is in the \_Camp\_Backpacks FormList.

***
### <a name="CampUtil_GetPlayerEquippedBody"></a>CampUtil/GetPlayerEquippedBody

**Description**

Gets the player's currently equipped body armor.

**Syntax**

    Armor function GetPlayerEquippedBody() global

**Parameters**

None

**Return value**

**Examples**

            Armor PlayerArmor = GetPlayerEquippedBody()

***
### <a name="CampUtil_GetPlayerEquippedFeet"></a>CampUtil/GetPlayerEquippedFeet

**Description**

Gets the player's currently equipped foot armor.

**Syntax**

    Armor function GetPlayerEquippedFeet() global

**Parameters**

None

**Return value**

The player's currently equipped foot armor.

**Examples**

            Armor PlayerBoots = GetPlayerEquippedFeet()

***
### <a name="CampUtil_GetPlayerEquippedHands"></a>CampUtil/GetPlayerEquippedHands

**Description**

Gets the player's currently equipped hand armor.

**Syntax**

    Armor function GetPlayerEquippedHands() global

**Parameters**

None

**Return value**

The player's currently equipped hand armor.

**Examples**

            Armor PlayerGauntlets = GetPlayerEquippedHands()

***
### <a name="CampUtil_GetPlayerEquippedHead"></a>CampUtil/GetPlayerEquippedHead

**Description**

Gets the player's currently equipped head armor.

**Syntax**

    Armor function GetPlayerEquippedHead() global

**Parameters**

None

**Return value**

The player's currently equipped head armor.

**Examples**

            Armor PlayerHelm = GetPlayerEquippedHead()

***
### <a name="CampUtil_IsPlaceableObject"></a>CampUtil/IsPlaceableObject

**Description**

Whether or not the Form is a Placeable Object.

**Syntax**

    bool function IsPlaceableObject(Form akBaseObject) global

**Parameters**

-   akBaseObject: The base object to check.

**Return value**

True if the Form is a Placeable Object, false otherwise.

**Examples**

            if IsPlaceableObject()
                    debug.trace("The item is a placeable object.")
            endif

***
### <a name="CampUtil_IsPlayerPlacingObject"></a>CampUtil/IsPlayerPlacingObject

**Description**

Whether or not the player is currently placing a Placeable Object (tent, etc).

**Syntax**

    bool function IsPlayerPlacingObject() global

**Parameters**

None

**Return value**

True if the player is currently placing a Placeable Object, false otherwise.

**Examples**

            if IsPlayerPlacingObject()
                    debug.trace("The player is placing an object right now!")
            endif

***
### <a name="CampUtil_IsRefInInterior"></a>CampUtil/IsRefInInterior

**Description**

Whether or not the reference is in an interior cell, or a cell that "looks like" an interior.

**Syntax**

    bool function IsRefInInterior(ObjectReference akReference) global

**Parameters**

-   akReference: The object reference to check.

**Return value**

True if the reference is in an interior or "interior-like" cell, false otherwise.

**Examples**

            ;Is the box in an interior?
            if IsRefInInterior(Box)
                    Debug.Trace("Box is inside!")
            endif

**Notes**

The standard IsInInterior() function can only return whether or not the current cell is marked as an Interior. There are numerous worldspaces (such as AlftandWorld, Blackreach, BlindCliffCaveWorld, etc) that look and act like interiors, but are set as external worldspaces. This can cause IsInInterior() to return undesirable results. This function takes these known base game (and DLC) worldspaces into account when evaluating the object reference's location.

***
### <a name="CampUtil_LegalToCampHere"></a>CampUtil/LegalToCampHere

**Description**

Whether or not the player's current location is considered a legal camping area.

**Syntax**

    bool function LegalToCampHere(bool abIgnoreSetting = false) global

**Parameters**

-   abIgnoreSetting: Whether or not to ignore Campfire's "Camping Illegal in Settled Areas" setting. If true, returns the legality of the player's current position regardless of the setting.

**Return value**

True if player's location is a legal camping area; false otherwise.

**Examples**

      if !LegalToCampHere()
        debug.trace("We can't stop here. This is bat country.")
      endif

**Notes**

In Campfire, it is illegal for the player to place Placeable Objects inside houses, other owned buildings (inns, taverns), and within range of / inside settled areas like towns and cities.

***
### <a name="CampUtil_PlayerCanPlaceObjects"></a>CampUtil/PlayerCanPlaceObjects

**Description**

Whether or not the player can currently place Placeable Objects (tents, etc).

**Syntax**

    bool function PlayerCanPlaceObjects(bool abShowMessage = true) global

**Parameters**

-   abShowMessage: Whether to show an informative message detailing why the player can't place a Placeable Object right now if returning false.

**Return value**

True if the player can currently place Placeable Objects, false otherwise.

**Examples**

            if PlayerCanPlaceObjects()
                    debug.trace("The player can place objects!")
            endif

**Notes**

Reasons that this function might return false are:

-   The player is already trying to place something.

-   The player is swimming.

-   The player is mounted.

-   The player is sleeping.

-   The player is sitting down.

-   The player is using another object (crafting bench, etc).

-   The player is currently transformed into a Vampire Lord or Werewolf.


