## Declaring events listener

First of all, you need to declare a `struct` that implements `zara::utils::event::Listener` trait, like so:
``` rust 
struct ZaraEventsListener;
impl Listener for ZaraEventsListener {
    fn notify(&mut self, event: &Event) {
        match event {
            Event::ItemConsumed(item) => {
                println!("Item {} consumed", item.name);
            },
            Event::WokeUp => {
                println!("Woke up!");
            },
            _ => println!("Other event")
        }
    }
}

```
This structure will receive all Zara events from the instance you pass it to.\
After that, create an instance of the `events listener`. It will be passed to the Zara initialization method later:
``` rust
// Instantiate our events listener
let events_listener = ZaraEventsListener;
```
Complete list of all supported game events you can see [here](https://github.com/vagrod/zara-rust/wiki/Game-events).

## Initializing Zara instance
Zara can be initialized using the pre-defined [environment](https://github.com/vagrod/zara-rust/wiki/Environment), or with the default one.\
To create a new instance of Zara (new "person") with pre-defined environment, use this code:
``` rust
// Initialize Zara instance
let person =
    zara::ZaraController::with_environment (
    events_listener, environment
);
```
where `environment` is an instance of `zara::utils::EnvironmentC`.

To create an instance of Zara with default environment, use this:
``` rust
// Initialize Zara instance
let person = zara::ZaraController::new(events_listener);
```

## Registering monitors (optional)
Now you can define which [disease monitors](https://github.com/vagrod/zara-rust/wiki/Disease-Monitors), [inventory monitors](https://github.com/vagrod/zara-rust/wiki/Inventory-Monitors) and [side effects monitors](https://github.com/vagrod/zara-rust/wiki/Side-effects-Monitors) to add to this particular instance of Zara.

## Setting up crafting (optional)
Now you can register your crafting recipes as described [here](https://github.com/vagrod/zara-rust/wiki/Register-crafting-combinations).

## Registering medical agents (optional)
You can also register your medical agents as described [here](https://github.com/vagrod/zara-rust/wiki/Medical-Agents).

## Registering clothes groups (optional)
Also at this stage you can register any clothes groups, if you have any -- as described [here](https://github.com/vagrod/zara-rust/wiki/Clothes-groups).

## Progressing Zara state
You need to call `update` method **every frame** for every Zara instance and pass `frame_time` parameter to it. `frame_time` is a measure of time, in real seconds, that are elapsed since last `update` call.
``` rust
// Update Zara state
person.update(frame_time);
```

## Progressing game time
You must [progress game time](https://github.com/vagrod/zara-rust/wiki/Game-Time) **every frame**.

## Actualize player state (optional)
Zara needs to know, what player is doing at every game moment, so you need to make sure to [pass to Zara always actual player state data](https://github.com/vagrod/zara-rust/wiki/Controlling-player-status).

## Actualize the environment (optional)
It you have dynamic environment, be sure to [tell Zara when weather changes](https://github.com/vagrod/zara-rust/wiki/Controlling-weather).