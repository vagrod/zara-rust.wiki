## Injury Inversion
Injury, just like a disease, has stages. It gradually progresses through them changing vital health values accordingly. To make injury heal, you must invert it. When injury is inverted, its direction of flow if reversed "around" the given point in time, and it goes from the current state to its beginning.

To make injury get worse again, you must invert it back, to "flip" the flow of a disease.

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
Injury object can have associated treatment.

This is a struct that implements `InjuryTreatment` trait that has `on_appliance_taken` method. This method will be called every time player takes an appliance (like injection or bandage). It have an `injury` argument -- an instance of an `ActiveInjury` trait that you can use to call `invert` or `invert_back` to start or stop treatment process. Here you also have read-only access to the whole inventory.

``` rust
impl InjuryTreatment for Cut {
    fn on_appliance_taken(&self, game_time: &GameTimeC, item: &ApplianceC, body_part: BodyPart, active_stage: &ActiveStage, injury: ActiveInjury, inventory_items: &HashMap<String, Box<dyn InventoryItem>>) {
        // some logic here ...
        injury.invert(game_time); // start curing
        // more logic ...
        injury.invert_back(game_time); // activate injury again
    }
}
```