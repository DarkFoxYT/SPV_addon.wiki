🧩 SPV-Addon Modding API: Modder’s Guide (this will be temp until separate mod for modders api)
Welcome, modders!
This page documents the all-in-one SpvAddonAPI—the Backrooms Found Footage and SPB-Revamped toolkit for extending levels, HUDs, events, entities, player stats, effects, and more.
No more hunting through code: everything is at your fingertips!
🔗 Getting Started
1. Add the API to your build:
   - Include the SPV-Addon mod as a dependency in your build.gradle or mods.toml.
   - Place the SpvAddonAPI.java in your source code, or depend on the mod directly.
2. Import in your code:
import net.dark.spv_addon.api.SpvAddonAPI;
🎛️ HUD & UI Overlays
Add a custom HUD bar or icon:
SpvAddonAPI.registerHudOverlay((context, tickDelta) -> {
    MinecraftClient mc = MinecraftClient.getInstance();
    int x = 10, y = 10;
    context.drawText(mc.textRenderer, "Example Stat: " + getStat(mc.player), x, y, 0xFFFFFF, false);
});
Add a progress/fill bar:
SpvAddonAPI.registerProgressBar(
    "energy", 
    player -> player.experienceLevel / 30.0f,
    (ctx, x, y, value) -> {
        int w = 80, h = 8;
        ctx.fill(x, y, x + (int)(w * value), y + h, 0xFF00FF00);
    }
);
👤 Player Data & Components
Register custom player data (with Cardinal Components):
// Registration (usually in your mod init)
SpvAddonAPI.registerPlayerComponent("my_mod:energy", MyEnergyComponent.class, MyEnergyComponentImpl::new);

// Getting/syncing
Optional<MyEnergyComponent> comp = SpvAddonAPI.getPlayerComponent(player, "my_mod:energy", MyEnergyComponent.class);
comp.ifPresent(energy -> energy.setEnergy(100));
SpvAddonAPI.syncPlayerComponent(player, "my_mod:energy");
🌍 Level, Room, and Structure Generation
Register a new Backrooms level:
SpvAddonAPI.registerLevel("my_new_level", new LevelConfig(/* settings */));
Register a custom room type or structure:
SpvAddonAPI.registerRoom("dark_corridor", (world, pos, rand) -> {
    // Build blocks/entities for your structure at 'pos'
});
Custom chunk generator:
SpvAddonAPI.registerChunkGenerator(
    new Identifier("my_mod", "my_level"), 
    new MyCustomChunkGenerator(/* ... */)
);
👹 Entities, Bosses, Events
Register a custom entity:
SpvAddonAPI.registerEntity("shadow_thing", MyEntityType.INSTANCE, entity -> {
    // Set up entity properties here
});
Register a boss fight:
SpvAddonAPI.registerBossFight("death_moth", (player, world) -> {
    // Start boss event at player's position
});
Register a random event (ambience, static, etc):
SpvAddonAPI.registerLevelEvent("my_level", (world, rand, pos) -> {
    // Flickering lights, static, random scare
});
🎬 Cutscenes, FX, and Shaders
Register a cutscene:
SpvAddonAPI.registerCutscene("fall_through_floor", player -> {
    SpvAddonAPI.showBlackScreen((ServerPlayerEntity) player, 100, true);
    // Move camera, fade, teleport, show static, etc.
});
Trigger from code:
SpvAddonAPI.playCutscene(player, "fall_through_floor");
Register a custom shader/Veil effect:
SpvAddonAPI.registerShaderEffect("weird_vision", (player, intensity) -> {
    // Apply GLSL or Veil shader logic here
});
🗺️ World/Level Hooks
Noclip player into Backrooms:
SpvAddonAPI.onPlayerNoclip((player, world) -> {
    // Custom teleport or effects
});
On level enter/exit:
SpvAddonAPI.onLevelEnter((player, levelId) -> {
    // Play SFX, show message, apply debuffs
});
🔊 Sound, Music, and Ambience
Play a sound at a location:
SpvAddonAPI.playSound(world, pos, MySounds.SCREAM, 1.0f, 1.0f);
Register custom sound events:
SpvAddonAPI.registerSoundEvent("entity_whisper", MySounds.WHISPER);
⚙️ Config, Resource, and Loot
Register a runtime config value:
SpvAddonAPI.registerConfig("show_hints", true, newValue -> {
    // React to changes in config
});
Register data-driven rooms or loot tables:
SpvAddonAPI.registerDataDrivenRoom("weird_room", (world, pos, rand) -> {
    // Place blocks based on JSON/resource
});
SpvAddonAPI.registerLootTable("strange_box", new Identifier("my_mod", "loot/strange_box"));
📦 Utility Functions
- SpvAddonAPI.smoothFade(a, b, speed) — interpolate smoothly for HUD/FX.
- SpvAddonAPI.clamp(value, min, max) — keep a value in range.
- SpvAddonAPI.teleportPlayer(player, "level_3", pos) — quick teleport.
- SpvAddonAPI.showBlackScreen(player, ticks, noEscape) — instant cutscene effect.
- SpvAddonAPI.giveItem(player, stack) — give item.
🧰 Custom Player Stats
Register dynamic stats for player:
SpvAddonAPI.registerDynamicStat("fear", p -> getFear(p), (p, v) -> setFear(p, v));
💬 Networking, Packets, Logging
Register packets for inter-mod comms:
SpvAddonAPI.registerPacket(new Identifier("my_mod", "do_thing"), buf -> {
    // Handle packet
});
Logging:
SpvAddonAPI.log("Hello from my addon!");
🛠️ Example: Complete HUD Bar Addon
public class MyCustomHud implements HudRenderCallback {
    @Override
    public void onHudRender(DrawContext ctx, float tickDelta) {
        MinecraftClient mc = MinecraftClient.getInstance();
        int energy = SpvAddonAPI.getPlayerComponent(mc.player, "my_mod:energy", MyEnergyComponent.class)
                                .map(MyEnergyComponent::getEnergy)
                                .orElse(0);
        int x = 12, y = 30, w = 60, h = 6;
        ctx.fill(x, y, x + (int)(w * (energy / 100f)), y + h, 0xFFFF3300);
        ctx.drawText(mc.textRenderer, "Energy: " + energy, x, y + 10, 0xFFFFFF, false);
    }
}
// Register in your mod initializer:
SpvAddonAPI.registerHudOverlay(new MyCustomHud());
🚩 FAQ / Troubleshooting

- Can I use this for levels, bosses, HUD, loot, everything?
  Yes! It’s a full toolkit.
- How do I access player components or stats?
  Use the provided getPlayerComponent and setPlayerStat helpers.
- How to make sure my content is synced to multiplayer?
  Register with registerPlayerComponent, and use syncPlayerComponent after changes.
- Can I trigger Backrooms FX (static, cutscene, black screen) easily?
  Yup—see showBlackScreen, showStatic, and registerCutscene.
- Can I trigger events from data packs/resources?
  Yes, use the data-driven registration methods.

📚 See Also

- SPB-Revamped Github: https://github.com/SpacePotatoee/MinecraftFoundFootage
- Fabric API Docs: https://fabricmc.net/wiki/tutorial:setup
- Cardinal Components API: https://ladysnake.github.io/cca/
- Veil Shader Docs: https://veil.dev/

**Questions? Feature requests?  Open an issue, or join the modding Discord!**
