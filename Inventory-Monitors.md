Inventory monitors can be used to dynamically alter player's inventory as game time progresses. It can be used to control food spoiling or any other case that requires inventory changes over time.

## Creating inventory monitor
All you need is to implement `zara::inventory::monitors::InventoryMonitor` trait containing `check` method, as well as `as_any`:
``` rust
struct SpoiledFoodMonitor;
impl InventoryMonitor for SpoiledFoodMonitor {
    fn check(&self, inventory: &zara::inventory::Inventory, frame_data: &FrameSummaryC) {
        //... some logic
    }
    fn as_any(&self) -> &dyn Any { self }
}
```
`check` method is called once every real second (more frequently while [sleeping](https://github.com/vagrod/zara-rust/wiki/Sleeping)). It has `frame_data` argument that gives you access to the whole Zara state at this point in time. You can get current [game time](https://github.com/vagrod/zara-rust/wiki/Game-Time), player health status, current weather conditions and much more. With `inventory` argument, you can [alter player's inventory](https://github.com/vagrod/zara-rust/wiki/Inventory) here.

## How to register an inventory monitor
To register inventory monitor for a particular Zara instance, call
``` rust
let id = person.inventory.register_monitor(Box::new(monitor_instance));
```

This gives you `id` of this registration that you can use later to unregister this instance.
``` rust
person.inventory.unregister_monitor(id);
```

## Working with instance
You can also get an instance of this monitor using this id:
``` rust
let monitor = match person.inventory.inventory_monitors.borrow().get(id) {
    Some(m) => m,
    ...
}
```

Any inventory monitor has `as_any` function that returns this instance as `Any`, allowing you do downcast to the actual type, like
``` rust
let monitor = match m.as_any().downcast_ref::<SpoiledFoodMonitor>() {
    Some(m) => m,
    ...
}
```