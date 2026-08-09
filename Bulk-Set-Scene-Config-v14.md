## [Macro](https://github.com/thejoester/foundryvtt-macros/blob/main/macros/set-scene-v14.js)

Macro to bulk set scene configurations. 

- Macro shows list of scenes, select scenes you want to change configuration for, then which configurations to set.
<img width="727" height="534" alt="483512567-f9bcef01-0f9e-447e-9be6-4f615a080415" src="https://github.com/user-attachments/assets/2699637c-7cba-4892-b69a-56cb4a293d59" />

### To change the configuration options
Edit the macro and at the top set this section: 
```
// ================== CONFIGURATION DEFAULTS ==================
// Set background color to hex code (https://htmlcolorcodes.com/)
const CONFIG_BACKGROUND_COLOR = "#000000";

// Set Grid Type
//  0 = GRIDLESS
//  1 = SQUARE
//  2 = HEX ODD ROW
//  3 = HEX EVEN ROW
//  4 = HEX ODD COLUMN
//  5 = HEX EVEN COLUMN
const CONFIG_GRID_TYPE = 0;

// Set Padding ratio (0 = none, 0.5 = max) — corresponds to 0–50%
const CONFIG_PADDING = 0;

// Token Vision: true = enabled, false = disabled
const CONFIG_TOKEN_VISION = false;

// Set Fog Exploration mode (v14). On v13 anything non-zero counts as enabled.
//  0 = NONE (disabled)
//  1 = INDIVIDUAL (each user has their own fog of war)
//  2 = SHARED (fog of war shared among all users)
const CONFIG_FOG_EXPLORATION = 0;

// Global Illumination: true = enabled, false = disabled
const CONFIG_GLOBAL_LIGHT = true;

// Darkness level (0–1 | 0 = fully lit, 1 = fully dark)
const CONFIG_DARKNESS = 0;

// ============================================================
```

