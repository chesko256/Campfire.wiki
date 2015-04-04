## Overview
The `CampUtil` script is the primary way most mods should interact with Campfire and contains many helpful functions. To call any of the following functions, download the SDK and in your script include the line: <pre>import CampUtil</pre> Alternatively, you can call `CampUtil.FunctionName()` without importing CampUtil. }

#### Global Functions
* [GetAPIVersion](#CampUtil_GetAPIVersion)
* [GetPlayerEquippedHead](#CampUtil_GetPlayerEquippedHead)
* [GetPlayerEquippedBody](#CampUtil_GetPlayerEquippedBody)
* [GetPlayerEquippedHands](#CampUtil_GetPlayerEquippedHands)
* [GetPlayerEquippedFeet](#CampUtil_GetPlayerEquippedFeet)
* [GetPlayerEquippedBackpack](#CampUtil_GetPlayerEquippedBackpack)
* [GetPlayerEquippedAmmo](#CampUtil_GetPlayerEquippedAmmo)
* [IsRefInInterior](#CampUtil_IsRefInInterior)
* [GetTrackedFollower](#CampUtil_GetTrackedFollower)
* [IsTrackedFollower](#CampUtil_IsTrackedFollower)
* [GetTrackedFollowerCount](#CampUtil_GetTrackedFollowerCount)
* [GetTrackedAnimal](#CampUtil_GetTrackedAnimal)
* [IsTrackedAnimal](#CampUtil_IsTrackedAnimal)
* [GetTrackedAnimalCount](#CampUtil_GetTrackedAnimalCount)
* [PlayerCanPlaceObjects](#CampUtil_PlayerCanPlaceObjects)
* [IsPlayerPlacingObject](#CampUtil_IsPlayerPlacingObject)
* [LegalToCampHere](#CampUtil_LegalToCampHere)
* [GetAreaCampingFaction](#CampUtil_GetAreaCampingFaction)
* [GetLastUsedCampfire](#CampUtil_GetLastUsedCampfire)
* [GetCurrentTent](#CampUtil_GetCurrentTent)
* [IsCurrentTentWaterproof](#CampUtil_IsCurrentTentWaterproof)
* [IsCurrentTentWarm](#CampUtil_IsCurrentTentWarm)
* [IsCrimeToPlaceInTowns](#CampUtil_IsCrimeToPlaceInTowns)


### Global Functions
#### <a name="CampUtil_GetAPIVersion"></a>GetAPIVersion

Get the [CampUtil](#robo0) API version number.

**Syntax**

    float function GetAPIVersion() global

**Parameters**

None

**Return Value**

The [CampUtil](#robo0) API version number. This is NOT the same thing as the version number of Campfire. [CampUtil](#robo0)'s version number will increment only when changes have been made to the API itself.

**Examples**

    float ver = CampUtil.GetAPIVersion()

***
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
#### <a name="CampUtil_GetTrackedFollower"></a>GetTrackedFollower

Returns the tracked follower at the specified index.

**Syntax**

    Actor function GetTrackedFollower(int aiIndex) global

**Parameters**

-   aiIndex: The index (1 - 3) to check. Returns None if index is out of range or there

is no follower filling the specified index.

**Return Value**

The Actor occupying this index, or None if no tracked follower in this index.

**Examples**

    int i = 1
    while i < 4
            debug.trace("Follower " + i + " is " + CampUtil.GetTrackedFollower(i))
            i += 1
    endWhile

***
#### <a name="CampUtil_IsTrackedFollower"></a>IsTrackedFollower

Whether or not this actor is a tracked follower.

**Syntax**

    bool function IsTrackedFollower(Actor akActor) global

**Parameters**

-   akActor: The actor to check.

**Return Value**

True if this actor is a tracked follower; false if not.

**Examples**

    if CampUtil.IsTrackedFollower(myActor)
            debug.trace(myActor + " is a follower!")
    endif

***
#### <a name="CampUtil_GetTrackedFollowerCount"></a>GetTrackedFollowerCount

Return the number of tracked followers.

**Syntax**

    int function GetTrackedFollowerCount() global

**Parameters**

None

**Return Value**

The number of followers currently being tracked, from 0 to 3.

**Examples**

    debug.trace("I have " + CampUtil.GetTrackedFollowerCount() + " followers.")

***
#### <a name="CampUtil_GetTrackedAnimal"></a>GetTrackedAnimal

Returns the tracked animal in the player's service.

**Syntax**

    Actor function GetTrackedAnimal() global

**Parameters**

None

**Return Value**

The tracked animal Actor currently in the player's service, or None if no animal currently following the player.

**Examples**

    debug.trace("My dog is " + CampUtil.GetTrackedAnimal())

***
#### <a name="CampUtil_IsTrackedAnimal"></a>IsTrackedAnimal

Whether or not the Actor is a tracked animal.

**Syntax**

    bool function IsTrackedAnimal(Actor akActor) global

**Parameters**

None

**Return Value**

True if the Actor is a tracked animal; False if not.

***
#### <a name="CampUtil_GetTrackedAnimalCount"></a>GetTrackedAnimalCount

Get the number of animals currently in the player's service.

**Syntax**

    int function GetTrackedAnimalCount() global

**Parameters**

None

**Return Value**

The number of animals currently being tracked, from 0 to 1.

**Examples**

    debug.trace("I have " + CampUtil.GetTrackedAnimalCount() + " doggies.")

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

***
#### <a name="CampUtil_GetLastUsedCampfire"></a>GetLastUsedCampfire

Returns the last campfire used by the player.

**Syntax**

    ObjectReference function GetLastUsedCampfire() global

**Parameters**

None

**Return Value**

The last campfire used by the player, or None if it no longer exists.

***
#### <a name="CampUtil_GetCurrentTent"></a>GetCurrentTent

Returns the current tent being used.

**Syntax**

    ObjectReference function GetCurrentTent() global

**Parameters**

None

**Return Value**

The current tent being used, or None if the player is not using a tent.

**Notes**

Return value used as input to [IsCurrentTentWaterproof](#robo21)() and [IsCurrentTentWarm](#robo22)().

***
#### <a name="CampUtil_IsCurrentTentWaterproof"></a>IsCurrentTentWaterproof

Is the current tent waterproof?

**Syntax**

    bool function IsCurrentTentWaterproof(ObjectReference akTent) global

**Parameters**

akTent: The Tent ObjectReference to check. Use the return value of [GetCurrentTent](#robo20)().

**Return Value**

True if the current tent is flagged as being waterproof, or false if not.

***
#### <a name="CampUtil_IsCurrentTentWarm"></a>IsCurrentTentWarm

Is the current tent warm?

**Syntax**

    bool function IsCurrentTentWarm(ObjectReference akTent) global

**Parameters**

akTent: The Tent ObjectReference to check. Use the return value of [GetCurrentTent](#robo20)().

**Return Value**

True if the current tent is flagged as being warm, or false if not.

***
#### <a name="CampUtil_IsCrimeToPlaceInTowns"></a>IsCrimeToPlaceInTowns

Is it a crime to place this base object in towns, inside owned houses, etc?

**Syntax**

    bool function IsCrimeToPlaceInTowns(Form akBaseObject) global

**Parameters**

akBaseObject: The base object to check.

**Return Value**

True if the Form is illegal to place in settled areas, or False if not.

**Notes**

This function returns true or false without regard to the current legality setting.

