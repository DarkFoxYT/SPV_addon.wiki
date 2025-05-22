# Getting Started

**Add the SPV Addon as a dependency in your build.gradle or mods.toml.**

**Import relevant API classes from the mod (see [API Reference](https://github.com/DarkFoxYT/SPV_addon/wiki/_new#api-reference)).**

**Register your hooks/events in your mod's onInitialize or client initializer.**

```
  // Example: Register a custom HUD in your client initializer
  public class MyAddonClient implements ClientModInitializer {
      @Override
      public void onInitializeClient() {
          CustomHud.register();
      }
  }

