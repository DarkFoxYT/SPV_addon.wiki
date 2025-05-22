# Custom HUD Elements
**You can add custom HUD overlays (bars, icons, etc.) using Fabric's HudRenderCallback:**

```
public class CustomHud implements HudRenderCallback {
    @Override
    public void onHudRender(DrawContext ctx, float tickDelta) {
        // Draw a simple rectangle at the bottom right
        MinecraftClient client = MinecraftClient.getInstance();
        int x = client.getWindow().getScaledWidth() - 60;
        int y = client.getWindow().getScaledHeight() - 20;
        ctx.fill(x, y, x + 50, y + 10, 0x8800FF00);
        ctx.drawText(client.textRenderer, "MyBar", x, y - 10, 0xFFFFFFFF, true);
    }

    public static void register() {
        HudRenderCallback.EVENT.register(new CustomHud());
    }
}
```

## Tip:
Use `.getScaledWidth()` and `.getScaledHeight()` to position HUDs responsively.