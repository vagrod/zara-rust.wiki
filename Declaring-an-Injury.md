Injury can be described by using a `zara::health::injury::Injury` trait and a `zara::health::injury::StageBuilder`:
``` rust
pub struct Cut;
zara::injury!(Cut, "Cut", Some(Box::new(CutTreatment)),
    vec![
        StageBuilder::start()
            .build_for(StageLevel::InitialStage)
                .self_heal(20)
                .drains()
                    .stamina(0.2)
                    .blood_level(0.08)
                .deadly()
                    .with_chance_of_death(1)
                .will_reach_target_in(0.3)
                .will_end()
            .build(),

        StageBuilder::start()
            .build_for(StageLevel::Progressing)
                .self_heal(20)
                .no_drains()
                .no_death_probability()
                .will_reach_target_in(0.1)
                .will_end()
            .build(),
            //... and so on
    ]
);
```
Injury consists of N stages, and each one has its own target parameters and timing. Just like with diseases, the only rule here -- stages must go from initial to critical, but it does not matter if stages will have gaps. For example, injury can start with `Worrying` stage, or can have only `Progressing` and `Critical` stages.

Example above shows how to use `zara::injury!` macros to simplify the process, but you can implement `Injury` trait directly. In this case code above will look like that:
``` rust
pub struct Flu;
impl Injury for Cut {
    fn get_name(&self) -> String { format!("Cut") }
    fn get_stages(&self) -> Vec<StageDescription> {
        StageBuilder::start()
            .build_for(StageLevel::InitialStage)
                .self_heal(20)
                .drains()
                    .stamina(0.2)
                    .blood_level(0.08)
                .deadly()
                    .with_chance_of_death(1)
                .will_reach_target_in(0.3)
                .will_end()
            .build(),

        StageBuilder::start()
            .build_for(StageLevel::Progressing)
                .self_heal(20)
                .no_drains()
                .no_death_probability()
                .will_reach_target_in(0.1)
                .will_end()
            .build(),
            // ... and so on
    }
    fn get_treatment(&self) -> Option<Box<dyn InjuryTreatment>> {
        Some(Box::new(CutTreatment))
    }
    fn get_is_fracture(&self) -> bool { false }
    fn as_any(&self) -> &dyn Any { self }
}
```

Injury can be a fracture. You can mark it as fracture by returning `true` in `get_is_fracture`, or by using the `fracture!` macros. Fractures are not processed by Zara in any special way, it is only here for you to process it in your game logic in the way it needs to.

## Declaring treatment
Injury can have a treatment object attached to it. This is a struct that implements `InjuryTreatment` trait that has only `on_appliance_taken` method. This method will be called every time player takes an appliance (like injection or bandage). This method have an `injury` argument -- an instance of an `ActiveInjury` trait that you can use to call `invert` or `invert_back` to start or stop treatment process. Here you also have read-only access to the whole inventory.

More on it [here](https://github.com/vagrod/zara-rust/wiki/Injury-Treatment).

Any injury has `as_any` function that returns this instance as `Any`, allowing you do downcast to the actual type, like
``` rust
let cut = match injury.as_any().downcast_ref::<Cut>() {
    Some(m) => m,
    ...
}
```