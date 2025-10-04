Macro Title: RollTable Sorted Preview
Author: TheJoester (https://github.com/thejoester)
Foundry VTT Version: 12+

**Description:**

This macro allows a user to preview the contents of any RollTable in the world, sorted alphabetically by result text (ignoring leading numbers and Foundry link syntax).

**Features:**
- Prompts the user to select a RollTable from a dropdown list of all tables.
- Cleans up each entry by:
  - Removing Foundry-style inline links (@UUID[…]{Label})
  - Ignoring leading numeric prefixes (e.g., "01 Goblin" → "Goblin")  
  - Comparing case-insensitively
- Sorts entries alphabetically by cleaned text, then by description.
- Displays the sorted list in a scrollable, read-only preview window.
- Useful for quickly checking or organizing table data in a readable order.

	Usage:
	1. Run the macro.
	2. Choose a RollTable from the list.
	3. The macro displays a scrollable text preview of the sorted results.


<img width="890" height="678" alt="image" src="https://github.com/user-attachments/assets/a66207dc-f45b-477c-b7af-b6b5379d4afa" />

