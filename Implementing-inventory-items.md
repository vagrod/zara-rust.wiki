To declare a new type of inventory item, you need to create a `struct` that implements the `zara::inventory::InventoryItem` trait.

This trait has a number of functions:
- `get_name`: returns the unique name of this item **kind**, not the unique name of the item instance.
- `get_count`: returns how many items of this kind is present
- `set_count`: sets how many items of this kind is present
- `get_total_weight`: returns the weight of all items of this kind, in grams
- `consumable`: optional component that can have a value of `zara::inventory::ConsumableBehavior` trait object that marks this item kind as a [consumable](https://github.com/vagrod/zara-rust/wiki/Consumables) and describes properties of this item as a food or water of some sort

``` rust
struct MeatItem { count: Cell<usize> }
impl InventoryItem for MeatItem {
    fn get_count(&self) -> usize { self.count.get() }
    fn set_count(&self, new_count: usize) { self.count.set(new_count); }
    fn get_name(&self) -> String { String::from("Meat") }
    fn get_total_weight(&self) -> f32 {
        const WEIGHT_PER_UNIT: f32 = 0.4;

        self.count.get() as f32 * WEIGHT_PER_UNIT
    }
    fn consumable(&self) -> Option<&dyn ConsumableBehavior> { Some(&MeatConsumableDescription) }
}
```

## Using macros
Zara has a number of macros to help you write less code for your inventory:
- `inv_item!` - implements simple inventory item trait, without consumable part. It receives item type, item (kind) name and item weight:
``` rust
struct Knife { count: Cell<usize> }
zara::inv_item!(Knife, "Knife", 432.);
```
This macros handles `count` change and weight calculation as well, so for the basic inventory item implementation it is all you need.
- `inv_item_cons!` - implements inventory item, like above, but with a consumable option:
``` rust
struct Meat { count: Cell<usize> }
zara::inv_item_cons!(Meat, "Meat", 351., Some(&MeatConsumableOption));
```
- `inv_food!` and `inv_water!` - implements `ConsumableBehavior` trait for food and water item respectively:
``` rust
pub struct MeatConsumableOption;
zara::inv_food!(
    MeatConsumableOption, 
    /* water gain, 0..100% */ 10., 
    /* food gain, 0..100% */ 30., 
    /* spoil option */ Some(&MeatSpoilOption)
);
```
- `inv_spoil!` - implements `SpoilingBehavior` trait for consumable:
``` rust
pub struct MeatSpoilOption;
zara::inv_spoil!(
    MeatSpoilOption, 
    /* fresh poisoning chance, 0..100% probability */ 2, 
    /* spoiled poisoning chance, 0..100% probability */ 15, 
    /* spoil time */ GameTimeC::new(0,4,30,0.)
);
```