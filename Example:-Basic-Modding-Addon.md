# Basic Modding Addon

**A minimal example that adds a custom HUD and a tick event:**

```
public class MyAddonClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        HudRenderCallback.EVENT.register((ctx, td) -> {
            MinecraftClient client = MinecraftClient.getInstance();
            int w = client.getWindow().getScaledWidth();
            ctx.drawText(client.textRenderer, "Hello, Backrooms!", w/2, 20, 0xFFFF00, true);
        });

        ClientTickEvents.END_CLIENT_TICK.register(client -> {
            // Your tick logic here (e.g., trigger event)
        });
    }
}
