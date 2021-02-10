Consumables are [inventory items](https://github.com/vagrod/zara-rust/wiki/Inventory) that have `consumable` option set to an instance that implements the `zara::inventory::ConsumableBehavior` trait.\
This trait describes properties of the item as a consumable:
``` rust
struct MeatConsumableDescription;
impl ConsumableBehavior for MeatConsumableDescription {
    fn is_food(&self) -> bool { true }
    fn is_water(&self) -> bool { false }
    fn water_gain_per_dose(&self) -> f32 { 6.1 }
    fn food_gain_per_dose(&self) -> f32 { 14.2 }
    fn spoiling(&self) -> Option<&dyn SpoilingBehavior> { Some(&MeatSpoilingDescription) }
}
```
- `is_food` tells if this item is a food
- `is_water` tells if this item is a liquid
- `water_gain_per_dose` tells how many water level percents (`0..100` range) single consuming of this item regain
- `food_gain_per_dose` tells how many food level percents (`0..100` range) single consuming of this item regain
- `spoiling` option that if set describes this consumable as [spoilable](https://github.com/vagrod/zara-rust/wiki/Spoilable-consumables).

More on [how to eat or drink?](https://github.com/vagrod/zara-rust/wiki/How-to-eat-or-drink)