Disease monitors are nodes that can look at Zara state and decide to spawn (or not to spawn) a [disease](https://github.com/vagrod/zara-rust/wiki/Declaring-a-Disease).

## How to declare disease monitor

To define a new disease monitor, you need to create a `struct` that implements `zara::health::disease::DiseaseMonitor` trait:
``` rust
struct FluMonitor;
impl DiseaseMonitor for FluMonitor {
    fn check(&self, health: &Health, frame_data: &FrameSummaryC) {
        // some logic here...
    }

    fn on_consumed(&self, health: &Health, game_time: &GameTimeC, item: &ConsumableC) {
        // some logic here...
    }

    fn on_appliance_taken(&self, health: &Health, game_time: &GameTimeC, item: &ApplianceC, body_part: BodyPart, inventory_items: &HashMap<String, Box<dyn InventoryItem>>) {
        // some logic here...
    }

    fn as_any(&self) -> &dyn Any { self }
}
```

It has two methods, `check` and `on_consumed`.
- `check` method is called once every real second (more frequently while [sleeping](https://github.com/vagrod/zara-rust/wiki/Sleeping)) and provides all necessary information ("snapshot") about Zara instance state at that moment. It is accessible via the `frame_data` argument. You can look at the current [game time](https://github.com/vagrod/zara-rust/wiki/Game-Time), current weather conditions, player health status, his diseases, fatigue, and much more. With this information in hand, you can decide to [spawn a new disease](https://github.com/vagrod/zara-rust/wiki/Spawning-a-Disease).

- `on_consumed` method is called every time player eats or drinks something. It is useful, for example, it you want to spawn food poisoning. This method also has `health` argument; this method has no access to the whole Zara state, and knows only the current [game time](https://github.com/vagrod/zara-rust/wiki/Game-Time) and [item that has been consumed](https://github.com/vagrod/zara-rust/wiki/Consumables).

- `on_appliance_taken` is called every time appliance is being taken (like injection or bandage)

## How to spawn a disease 
To do that, you have access to the `Health` object that has method `spawn_disease`:
``` rust
health.spawn_disease(
    Box::new(Flu),
    game_time.add_minutes(60)
);
```
This will spawn a new `Flu` that will activate in `60` game minutes. `Flu` is a struct that implements `Disease` trait.

## Registering disease monitors
In order for a disease monitor to work, you need to register it. You can decide which monitors you want to register for each Zara instance. Just call `register_disease_monitor` method and pass an instance of your monitor:
``` rust
let flu_monitor = FluMonitor;
let id = person.health.register_disease_monitor(Box::new(flu_monitor));
```

This gives you `id` of this registration that you can use later to unregister this instance.
``` rust
person.health.unregister_disease_monitor(id);
```

## Working with instance
You can also get an instance of this monitor using this id:
``` rust
let monitor = match person.helath.disease_monitors.borrow().get(id) {
    Some(m) => m,
    ...
}
```

Any disease monitor has `as_any` function that returns this instance as `Any`, allowing you do downcast to the actual type, like
``` rust
let monitor = match m.as_any().downcast_ref::<FluMonitor>() {
    Some(m) => m,
    ...
}
```