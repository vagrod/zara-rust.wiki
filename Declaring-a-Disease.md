Disease can be described by using a `zara::health::disease::Disease` trait and a `zara::health::disease::StageBuilder`:
``` rust
pub struct Flu;
zara::disease!(Flu, "Flu",
    vec![
        StageBuilder::start()
            .build_for(StageLevel::InitialStage)
                .self_heal(0.5)
                .vitals()
                    .with_target_body_temp(37.3)
                    .with_target_heart_rate(85.)
                    .with_target_blood_pressure(130., 90.)
                    .will_reach_target_in(1.)
                    .will_end()
            .build(),

        StageBuilder::start()
            .build_for(StageLevel::Progressing)
                .self_heal(0.5)
                .vitals()
                    .with_target_body_temp(37.9)
                    .with_target_heart_rate(92.)
                    .with_target_blood_pressure(132., 93.)
                    .will_reach_target_in(0.8)
                    .will_last_forever()
            .build()
    ]
);
```
Disease consists of N stages, and each one has its own target parameters and timing. The only rule here -- stages must go from initial to critical, but it does not matter if stages will have gaps. For example, disease can start with `Worrying` stage, or can have only `Progressing` and `Critical` stages.

This example shows how to use `zara::disease!` macros to simplify the process, but you can implement `Disease` trait directly. In this case code above will look like that:
``` rust
pub struct Flu;
impl Disease for Flu {
    fn get_name(&self) -> String { String::from("Flu") }
    fn get_stages(&self) -> Vec<StageDescription> {
        StageBuilder::start()
            .build_for(StageLevel::InitialStage)
                .self_heal(0.5)
                .vitals()
                    .with_target_body_temp(37.3)
                    .with_target_heart_rate(85.)
                    .with_target_blood_pressure(130., 90.)
                    .will_reach_target_in(1.)
                    .will_end()
            .build(),

        StageBuilder::start()
            .build_for(StageLevel::Progressing)
                .no_self_heal()
                .vitals()
                    .with_target_body_temp(37.9)
                    .with_target_heart_rate(92.)
                    .with_target_blood_pressure(132., 93.)
                    .will_reach_target_in(0.8)
                    .will_last_forever()
            .build()
    }
    fn get_treatment(&self) -> Option<Box<dyn DiseaseTreatment>> {
        Some(FluTreatment)
    }
    fn as_any(&self) -> &dyn Any { self }
}
```

## Declaring treatment
Disease can have a treatment object attached to it. This is a struct that implements `DiseaseTreatment` trait that has `on_consumed` and `on_appliance_taken` methods. Those methods will be called every time player eats something or takes an appliance (like injection or bandage). These methods have a `disease` argument -- an instance of an `ActiveDisease` trait that you can use to call `invert` or `invert_back` to start or stop treatment process. Here you also have read-only access to the whole inventory.

More on it [here](https://github.com/vagrod/zara-rust/wiki/Disease-Treatment).

Any disease has `as_any` function that returns this instance as `Any`, allowing you do downcast to the actual type, like
``` rust
let flu = match disease.as_any().downcast_ref::<Flu>() {
    Some(m) => m,
    ...
}
```