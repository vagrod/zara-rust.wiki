Medical agents represent substances that are active in the blood at the moment. When player [consumes](https://github.com/vagrod/zara-rust/wiki/How-to-eat-or-drink) a pill, or some food, or [makes an injection](https://github.com/vagrod/zara-rust/wiki/Appliances), his body receives a dose of some particular substance that has its own lifetime in a blood, has its own activation dynamics. This all is controlled by the medical agents.

Every medical agent consists of a set of inventory items names -- things that will trigger new dose income for this medical agent when consumed or injected. For example, "epinephrine" medical agent can consist of "adrenaline pill", "syringe of epinephrine", and maybe some food that gives player same effect as an adrenaline shot.\
Medical agent has also an activation curve. It describes how fast or slow this medical agent become active in a blood.

## Registering medical agents
To register medical agents, you need to call
``` rust
person.health.register_medical_agents (
        vec![
            MedicalAgentBuilder::start()
                .for_agent("Epinephrine")
                    .activates(CurveType::Immediately)
                    .and_lasts_for_minutes(23.)
                    .includes(
                        vec![
                            "Adrenaline Pills",
                            "Big Green Leaves",
                            "Syringe With Epinephrine",
                            // ... and so on
                        ]
                    )
                .build(),
               // ... and so on
        ]
    );
```
`MedicalAgentBuilder` allows you to easily describe a medical agent. `and_lasts_for_minutes` tells medical agent, for how long will one "dose" be present in a blood.

## Accessing medical agents
To access medical agents, refer to the `medical_agents` object:
``` rust
person.health.medical_agents...
```
It has methods to get related info:
- `is_active`: checks if a given medical agent is currently active in a blood
- `active_count`: returns count of active medical agents at the moment\
You also have access to the `agents` collection where you can get an instance of a particular medical agent and check its state:
``` rust
person.health.medical_agents.agents.borrow()...
```
Every agent has a number of properties:
- `is_active`: returns if this agent is active now in the blood
- `last_dose_end_time`: returns game time when the last received dose will loose its effects
- `percent_of_presence`: linear representation of agent's lifetime value (0..100)
- `percent_of_activity`: how active this agent in the blood is (0..100)\
Basically, `percent_of_activity = activation_curve.evaluate(percent_of_presence)`.