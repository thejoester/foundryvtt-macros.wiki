## [Macro](https://github.com/thejoester/foundryvtt-macros/blob/main/macros/pf2e/light-spell-orb.js)

[Light Spell Orb Actor .JSON file](https://github.com/thejoester/foundryvtt-macros/blob/main/macros/pf2e/light-spell-orb.json) (Create Familiar, then import this .json)

This macro automates the creation and placement of a glowing Light Orb when a token casts or uses the "Light" spell. It supports both GM and player usage and dynamically assigns ownership and color options.

Features:
- Ensures a token is selected before running.
- Confirms that the selected actor has the "Light" spell available.
- Checks for an existing Light Orb actor named `light-spell-<ActorName>`, if it doesn't exist, clones it from the base `light-spell` actor.
- Prompts for Light Orb color and player ownership:
  - GMs can select a player and a color from dropdown menus.
  - Players can only select a color (their user ID is automatically assigned).
- Creates a new Light Orb token at the caster's current position with:
  - Light color matching the selected hue.
  - Friendly disposition and visible token state.  
  - Slight elevation (5 feet) for visual distinction.
- Assigns actor and token ownership to the chosen player.

**Usage:**
1. Select a token that has the "Light" spell.
2. Run the macro.
3. If GM:
  - Choose which player controls the orb and select its color. 
4. If Player:
  - Choose a color (the orb is automatically assigned to you).
5. A glowing Light Orb token appears near the selected token.

**Notes:**
- Requires a base world actor named "light-spell" to clone from.
- Requires "create actor" permission to create new Light Orb actors.
- Automatically creates persistent, uniquely named Light Orb actors
- Designed for both GM and player execution in cooperative scenes.