Side effects are used to dynamically affect player's health parameters (like vitals or fatigue).\
Examples of side effects are running side effects and fatigue side effects. Running side effects controller monitors player state and if player starts to run, monitor will increase player's heart rate, blood pressure, fatigue and will decrease his water level and stamina. Fatigue side effects controller will look at the time when player last slept, and affect his fatigue according to it.

Multiple side effects can be registered, and their effects will be combined to determine the final player state.\
Zara has a number of [pre-defined side effects](https://github.com/vagrod/zara-rust/wiki/Built-in-side-effects) that you can use located in the `zara::health::side::builtin` module.

## How to implement new side effects
To create your own side effects monitor, you need to implement the `zara::health::side::SideEffectsMonitor` trait:
``` rust
impl SideEffectsMonitor for MySideEffects {
    fn check(&self, frame_data: &FrameSummaryC) -> SideEffectDeltasC {
      if frame_data.player.is_swimming { // because why not? :)
            ... some logic

            return SideEffectDeltasC {
                body_temp_bonus: zara::utils::lerp(0., MAX_HEART_RATE_IMPACT, p),
                top_pressure_bonus: zara::utils::lerp(0., MAX_TOP_PRESSURE_IMPACT, p),
                bottom_pressure_bonus: zara::utils::lerp(0., MAX_BOTTOM_PRESSURE_IMPACT, p),

                ..Default::default()
            }
        }

        Default::default() // No effects otherwise
    }

    fn as_any(&self) -> &dyn Any { self }
}
```
It has `check` method that is called once every real second (more frequently while [sleeping](https://github.com/vagrod/zara-rust/wiki/Sleeping)). This method has `frame_data` argument that gives you access to the whole Zara state at this point in time. You can get current [game time](https://github.com/vagrod/zara-rust/wiki/Game-Time), player health status, current weather conditions and much more. Based on this data, you can decide, which bonuses to give.\
You need to return `zara::health::side::SideEffectDeltasC` object that contains delta values for the player parameters you want to alter. 

**IMPORTANT!** All deltas **except oxygen, stamina, blood, food and water levels** are absolute, i.e. they will be added to the healthy player state, not the current one. **Stamina, oxygen, blood, food and water deltas** are relative and will be added every update to the **their current values**.

## What are absolute and relative deltas
Every time Zara decides to re-calculate player's health state and vitals, is starts with a "clean sheet" (healthy state) and adds to it bonuses that side monitor returns. Values that are started as default ones every time are called absolute, so all bonuses for those values must be calculated with that in mind. All health/vitals properties **except** these ones are absolute:
```
- stamina
- oxygen level
- blood level
- food level
- water level
```
These ones are **relative**, i.e. on every health state update their values start not with their default values but with their current ones. And when calculating deltas for them, you must account for that.

## How to register a side effect monitor
To register side effects monitor for a particular Zara instance, call
``` rust
let running_effects = RunningSideEffects::new();
let id = person.health.register_side_effect_monitor(Box::new(running_effects));
```
Only effects that you register like that will be affecting player.

This gives you `id` of this registration that you can use later to unregister this instance.
``` rust
person.health.unregister_side_effect_monitor(id);
```

## Working with instance
You can also get an instance of this monitor using this id:
``` rust
let monitor = match person.helath.side_effects.borrow().get(id) {
    Some(m) => m,
    ...
}
```

Any side effects monitor has `as_any` function that returns this instance as `Any`, allowing you do downcast to the actual type, like
``` rust
let monitor = match m.as_any().downcast_ref::<WaterDrainOverTimeSideEffect>() {
    Some(m) => m,
    ...
}
```