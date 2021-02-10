## Disease Inversion
Disease has stages. Disease gradually progresses through them changing vital health values accordingly. To make disease heal, you must invert it. When disease is inverted, its direction of flow if reversed "around" the given point in time, and it goes from the current state to its beginning.

To make disease get worse again, you must invert it back, to "flip" the flow of a disease.

```
|InitialStage------------->|Progressing----------->|Worrying--------------->|Critical...
                                                             ^
                                                        current time
                                                        (Worrying 5%)
```
After the inversion (after `invert` call):
```
|Critical------------->|Worrying----------->|Progressing--------------->|InitialStage----------->|Cured
                                         ^
                                    current time
                                   (Worrying 95%)
```
After another inversion (after `invert_back` call):
```
|InitialStage------------->|Progressing----------->|Worrying--------------->|Critical...
                                                             ^
                                                        current time
                                                        (Worrying 5%)
```

## Treatment
Disease object can have associated treatment.

This is a struct that implements `DiseaseTreatment` trait that has `on_consumed` and `on_appliance_taken` methods. Those methods will be called every time player eats something or takes an appliance (like injection or bandage). These methods have a `disease` argument -- an instance of an `ActiveDisease` trait that you can use to call `invert` or `invert_back` to start or stop treatment process. Here you also have read-only access to the whole inventory.

``` rust
impl DiseaseTreatment for Flu {
    fn on_consumed(&self, game_time: &GameTimeC, item: &ConsumableC, active_stage: &ActiveStage, disease: &ActiveDisease, inventory_items: &HashMap<String, Box<dyn InventoryItem>>) {
        // some logic here ...
        disease.invert(game_time); // start curing
        // more logic ...
        disease.invert_back(game_time); // activate disease again
    }

    fn on_appliance_taken(&self, game_time: &GameTimeC, _item: &ApplianceC, _body_part: BodyPart, _active_stage: &ActiveStage, _disease: &ActiveDisease, _inventory_items: &HashMap<String, Box<dyn InventoryItem>>) {
        // some logic here ...
    }
}
```