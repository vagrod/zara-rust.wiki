Zara comes with a number of ready-to use [side effects monitors](https://github.com/vagrod/zara-rust/wiki/Side-effects-Monitors) that you can apply to your Zara instance. These are located in a `zara::health::side::builtin` module:
- `DynamicVitalsSideEffect`\
Makes player's vitals fluctuate by small margin, making them more life-like.
- `RunningSideEffects`\
Enables stamina, fatigue and water drain; heart rate, blood pressure and body temperature increase when running.
- `FatigueSideEffects`\
Will increase player's fatigue value according to the time he last slept and for how long. Use `new` method to create.
- `FoodDrainOverTimeSideEffect`\
Will permanently drain player's food level over time. Use `new` method to create.
- `WaterDrainOverTimeSideEffect`\
Will permanently drain player's water level over time. Use `new` method to create.
- `UnderwaterSideEffect`\
Will gradually decrease player's oxygen level and stamina when under water. Will also affect fatigue, blood pressure and heart rate.