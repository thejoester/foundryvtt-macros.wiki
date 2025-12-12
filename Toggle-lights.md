## [Macro](https://github.com/thejoester/foundryvtt-macros/blob/main/macros/toggle-lights.js)

Macro to toggle lights on/off

### To change the configuration options
Edit the macro and at the top set this section: 
```
//  =================== CONFIGUREATION ===================
```

To get the id from the light, open the light properties and click the "Copy Dodument UUID" button on the toolbar, and paste it in the macro wrapped in quotemarks. 

<img width="582" height="111" alt="image" src="https://github.com/user-attachments/assets/aa05eb7d-cfda-4ba6-91f2-1885655f1a0b" />

Example: 

```
const LIGHT_UUIDS = [
  "Scene.xEBFNVU0qmKDM1wg.AmbientLight.dAYRfqMnz9S7JDtH",
  "Scene.xEBFNVU0qmKDM1wg.AmbientLight.fOxacgk6QYYrrJNe",
  "Scene.xEBFNVU0qmKDM1wg.AmbientLight.DWvZELDvJQEdHjF4"
];
```


