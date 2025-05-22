# Component Systems

SPV Addon uses Cardinal Components for persistent player data (battery, sanity, thirst, etc).

**You can read/write these components:**

```
PlayerEntity player = MinecraftClient.getInstance().player;

// Get battery level
FlashlightBatteryComponent battery = InitializeComponents.FLASHLIGHT_BATTERY.get(player);
int level = battery != null ? battery.getBatteryLevel() : 0;

// Set battery level
if (battery != null) battery.setBatteryLevel(50);
```
For custom components, register your own with Cardinal Components API.

Also in you fabric.mod.json add theses to make your components actually work.

```
"custom": {
    "cardinal-components": [
      "yourModID:test",
      "yourModID:template"
      //ext...
      
    ]
  },
