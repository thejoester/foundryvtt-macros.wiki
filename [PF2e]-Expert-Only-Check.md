# [PF2e] Expert Only Check

Prompts only the party member who is *best* at a chosen check (skill / Perception / save).  
Useful for “who’s the expert?” moments—like Recall Knowledge, Perception checks, or saves where you only want the top modifier to roll.

## What it does

- Looks at **selected PC tokens** (characters with a player owner).
- Prompts you to pick a check:
  - **Perception**
  - **Saves:** Fortitude, Reflex, Will
  - **Skills:** Acrobatics, Arcana, Athletics, Crafting, Deception, Diplomacy, Intimidation, Medicine, Nature, Occultism, Performance, Religion, Society, Stealth, Survival, Thievery
- Finds the actor with the **highest total modifier** for that check.
- If there’s a tie for highest modifier:
  - **Prompt** you to choose who rolls, *or*
  - **Randomly** select one of the tied actors (your choice).
- Posts a chat message naming the winner and includes an inline **PF2e `@Check[...]`** link to roll.

## Requirements

- Foundry VTT: **v13.346+**
- System: **Pathfinder 2e (PF2e)**
- You must have **one or more PC tokens selected** before running.

## How to use

1. Select one or more **PC tokens** on the scene.
2. Run the macro: `macros/pf2e/expert-check.js`
3. Choose the check type (skill / Perception / save).
4. Choose tie handling (prompt or random).
5. Click the posted `@Check` link in chat to roll.

## Notes

- The chat link is posted without a DC so you can apply DCs however you prefer.

## Source

- Macro: `macros/pf2e/expert-check.js` (MIT License)