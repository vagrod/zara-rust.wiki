To mark [consumable](https://github.com/vagrod/zara-rust/wiki/Consumables) spoilable, you need to set its `spoiling` option. This option must be an instance of an object that implements the `zara::inventory::SpoilingBehavior` trait.

``` rust
struct MeatSpoilingDescription;
impl SpoilingBehavior for MeatSpoilingDescription {
    fn fresh_poisoning_chance(&self) -> usize { 2 }
    fn spoil_poisoning_chance(&self) -> usize { 15 }
    fn spoil_time(&self) -> GameTimeC { GameTimeC { day: 0, hour: 2, minute: 30, second: 0. } }
}
```
This means that this item will spoil in `2 hours 30 minutes` after being picked up fresh, and have `2%` of getting food poisoning when consumed fresh, and `15%` when consumed spoiled.

This `SpoilingBehavior` is not processed by Zara in any special way. But you can use [inventory monitors](https://github.com/vagrod/zara-rust/wiki/Inventory-Monitors) to track when items become "bad" and remove them (or do anything else you want with them), it's really up to your particular use case.\
Then you can for example have `FoodPoisoning` [disease](https://github.com/vagrod/zara-rust/wiki/Declaring-a-Disease) and food poisoning [disease monitor](https://github.com/vagrod/zara-rust/wiki/Disease-Monitors) where you can look if consumed item is spoiled, and trigger your `FoodPoisoning` disease in this case. Or use any other logic your project demands.