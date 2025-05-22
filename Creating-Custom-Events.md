# Creating Custom Events
**You can create custom world events (cutscenes, effects, interactions):**

## Template event class
```
public class MyCustomEvent extends AbstractEvent {
    @Override
    public void init(World world) {
        // Start your event logic here
        // Example: Send a custom packet, trigger sound, apply status effect, etc.
    }

    @Override
    public void tick(World world) {
        // Per-tick event logic
    }

    @Override
    public void end(World world) {
        // Clean up (if needed)
    }
}
```

## To register your event:
```
EventManager.INSTANCE.register(new Identifier("yourmod", "my_event"), MyCustomEvent::new);


[Back to main page](https://github.com/DarkFoxYT/SPV_addon/wiki)