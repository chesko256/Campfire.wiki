## 1.0 (Initial Release)

_These notes are for an **unreleased** version of Campfire. Please be patient until it is finished; these notes can change at any time as development progresses._

These notes are mainly for current Frostfall 2.6 players who want to know what changes and improvements have been made to the former Frostfall camping system.

#### Features and Enhancements (Users)

* Completely overhauled the code that places objects and moves the blue placement indicator. The placement indicator moves along the ground **up to 2x** faster. Tents and other objects spawn **up to 10x** faster than in Frostfall 2.6. Placing camping equipment should now be more friendly to heavily-modded games and lower-performance systems.

* There is a new, faster **Quick Use Mode** for doing things with all campsite items without a menu prompt. Quick Use Mode is Off by default.

	* Activating a campsite item while standing will use it as normal.

	* Activating a campsite item while sneaking will pick it up.

	* Because their interaction is more complex, tents still have menus when activated while standing. They are picked up immediately when activated while sneaking, however.

* Campsite items **can now be destroyed** with weapons, spells and abilities. This feature is toggleable with "Destructible Campsite Items" and is On by default.

	* Attacking most campsite items 5 times with a weapon in a narrow span of time will destroy it.

	* Attacking some campsite items with fire (including fire magic, fire shouts, bashing with a torch, or dragon's breath) will cause them to burn down if enough damage is received.

	* Arrows cannot destroy campsite items.

	* Players as well as creatures / NPCs can destroy campsite items this way.

* Tents now have collision with weapons, spells, and other environmental effects again. They remain collisionless to actors moving through them (to prevent followers and other NPCs in the world from getting stuck on them) and to projectiles (arrows, etc).

* You can now toggle "Camping Illegal in Settled Areas" On or Off.

* Camping too close to settled areas is no longer an arbitrary restriction, and now ties into the crime system. You can now place camping equipment even when it is illegal. 

	* If seen by a guard, they will approach you and tell you to leave. They will leave you alone when all placed items are picked up. If you do nothing, they will charge you with trespassing and may try to arrest you.

	* Innkeepers and homeowners will also demand that you leave if camping equipment is placed inside a home, inn, etc. They will stop once all equipment is picked up. If nothing is done, they will report you for trespassing.

	* You will still be notified with a red indicator when placing equipment in an illegal location.

* You can now **remove and lay down your body armor** inside your tent. All tents have been updated to support this feature.

* **Followers can now remove and lay down their weapons** and shield when inside a tent. All tents have been updated to support this feature.

* You can now define a **sleepwear outfit** to be worn when removing your gear when sitting or lying down in a tent.

* You can toggle the sleepwear outfit to Sitting and Sleeping, Sleeping Only, or Off.

* You can individually toggle each category of gear (gloves, boots, etc) to remove or not remove inside a tent.

#### Features and Enhancements (Mod Developers)

* A **new, easy-to-use system for modders** has been added for creating your own Campfire-enabled mods. Create your own tents, placeable objects, and more, complete with out of the box compatibility with Frostfall and others. In most cases, no scripting is necessary; see the Tutorials page for more details. For those that have more specific needs, most functions of the Object Placement System can be easily overridden so you can modify the way things are placed as you see fit.

* A new **Campfire API** (accessed via the `CampUtil` script) has been added so that existing mods can more easily ensure compatibility with Campfire and leverage some of its features.

* Several new keywords have been added that can be checked. See the Compatibility guide for more details.

* An optional `required_perk` property has been added to all Placeable Objects, making integration patches with other mods that ordinarily require the player to have a certain perk to use certain kinds of items easier.

#### Changes

* Wood harvesting has been changed significantly.

	* Axe durability has been removed.

	* Wood harvesting is no longer an 'ability' accessed from Survival Skills. Instead, deadwood can be picked up by finding loose pieces or at the base of some trees in the world.

	* Deadwood can be obtained by chopping fallen trees and hollow logs in the world.

	* Kindling can be obtained occasionally when obtaining deadwood.

	* Firewood is now only obtainable by using a wood chopping block, and is never found in the wilderness.

* The way campfires are built has changed significantly.

	* Campfires are still created using the *Survival Skills* power and selecting *Build Campfire*.

	* There is now a hotkey for *Build Campfire*.

	* Selecting the fire ring now brings up a crafting menu, which lists all available campfire recipes.

	* The number of things a campfire can be created from has been substantially increased.

	* Different campfires now produce different amounts of light, based on their size. If Frostfall is installed, campfires produce different amounts of heat according to their size.

	* Kindling is now required to create all campfires. Kindling can be created from a wide variety of items, or found when obtaining deadwood.

* It is now no longer illegal to camp near the Solitude Sawmill.

* The placement indicator when placing objects is no longer transparent.

* Camping equipment can be created via Survival Skills or at a Tanning Rack at any time. Campfire is lightweight and is "always on", similar to other existing stand-alone camping mods.

#### Bug Fixes
* Every script has been carefully profiled and fine-tuned for performance while maintaining code readability and eliminating Papyrus log errors.

* The reliability of error messages and when they appear (can't place items while swimming, can't place items while mounted, can't place something while placing something else, etc) has been improved.

* Being "in combat" is no longer used as a flag for any checks; the system checks if the player was recently hit with an attack instead. The player can become "in combat" for a variety of reasons and at long distances from an enemy, resulting in players being unable to place things in otherwise safe situations.