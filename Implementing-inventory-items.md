To declare a new type of inventory item, you need to create a `struct` that implements the `zara::inventory::InventoryItem` trait.

This trait has a number of functions:
- `get_name`: returns the unique name of this item **kind**, not the unique name of the item instance.
- `get_count`: returns how many items of this kind is present
- `set_count`: sets how many items of this kind is present
- `get_total_weight`: returns the weight of all items of this kind, in grams
- `get_is_infinite`: if `true`, item is an infinite resource
- `consumable`: optional component that can have a value of `zara::inventory::ConsumableDescription` trait object that marks this item kind as a [consumable](https://github.com/vagrod/zara-rust/wiki/Consumables) and describes properties of this item as a food or water of some sort
- `appliance`: optional component that can have a value of `zara::inventory::ApplianceDescription` trait object that marks this item kind as an [appliance](https://github.com/vagrod/zara-rust/wiki/Appliances) and describes properties of this item as an appliance (like injection or bandage)
- `clothes`: optional component that can have a value of `zara::inventory::ClothesDescription` trait object that marks this item kind as a [clothes](https://github.com/vagrod/zara-rust/wiki/Clothes) and describes properties of this item as clothes item
- `as_any`: allows you to downcast inventory item to its actual type.

``` rust
pub struct Meat { pub count: usize }
impl InventoryItem for Meat {
    fn get_count(&self) -> usize { self.count }
    fn set_count(&mut self, new_count: usize) { self.count = new_count; }
    fn get_name(&self) -> String { format!("Meat") }
    fn get_total_weight(&self) -> f32 {
        const WEIGHT_PER_UNIT: f32 = 0.4;

        self.count as f32 * WEIGHT_PER_UNIT
    }
    fn get_is_infinite(&self) -> bool { false }
    fn consumable(&self) -> Option<&dyn ConsumableBehavior> { Some(&MeatConsumableDescription) }
    fn appliance(&self) ->  Option<&dyn ApplianceDescription> { None }
    fn clothes(&self) -> Option<&dyn ClothesDescription> { None }
    fn as_any(&self) -> &dyn std::any::Any { self }
}
```

## Using macros
Zara has a number of macros to help you write less code for your inventory:

### Simple items
`inv_item!` - implements simple inventory item trait. It receives item type, item (kind) name and item weight:
``` rust
pub struct Knife { pub count: usize }
zara::inv_item!(Knife, "Knife", 432.);
```

### Infinite items
`inv_infinite!` - implements infinite inventory item trait. Count of this item will never be affected, and it will always return `true` for all resources checks. It receives item type, item (kind) name and item weight:
``` rust
pub struct NeedleAndThread { pub count: usize }
zara::inv_infinite!(NeedleAndThread, "Needle And Thread", 115.);
```

### Consumable items (foods, pills and drinks)
`inv_item_cons!` - implements inventory item, like above, but with a [consumable option](https://github.com/vagrod/zara-rust/wiki/Consumables) set:
``` rust
pub struct Meat { pub count: usize }
zara::inv_item_cons!(Meat, "Meat", 351., Some(&MeatConsumableOption));
```
Where `MeatConsumableOption` describes options for this item as a consumable, and can be constructed with a `inv_food!` or `inv_water!` macros:
``` rust
pub struct MeatConsumableOption;
zara::inv_food!(
    MeatConsumableOption, 
    /* water gain, 0..100% */ 10., 
    /* food gain, 0..100% */ 30., 
    /* spoil option */ Some(&MeatSpoilOption)
);
```
Where `MeatSpoilOption` describes spoiling options for this item, and can be constructed with `inv_spoil!` macros:
``` rust
pub struct MeatSpoilOption;
zara::inv_spoil!(
    MeatSpoilOption, 
    /* fresh poisoning chance, 0..100% probability */ 2, 
    /* spoiled poisoning chance, 0..100% probability */ 15, 
    /* spoil time */ GameTimeC::new(0,4,30,0.)
);
```

### Appliances (injections, bandages, splints, etc.)
`inv_item_appl!` - implements appliance inventory item.
``` rust
pub struct SyringeOfMorphine { pub count: usize }
zara::inv_item_appl!(SyringeOfMorphine, "Syringe Of Morphine", 62., Some(&SyringeOfMorphineAppliance));
```
Where `SyringeOfMorphineAppliance` describes appliance options, and can be constructed with `inv_body_appliance!` macros (for [body appliances](https://github.com/vagrod/zara-rust/wiki/Body-Appliances) like bandage or splint), or with `inv_injection_appliance!` macros (for injections):
``` rust
pub struct SyringeOfMorphineAppliance;
zara::inv_injection_appliance!(SyringeOfMorphineAppliance)
```

### Clothes
`inv_item_clothes!` - implements clothes inventory item.
``` rust
pub struct Jacket { pub count: usize }
zara::inv_item_clothes!(Jacket, "Jacket", 1874., Some(&JacketClothes));
```
Where `JacketClothes` describes clothes properties for this item, and can be constructed with `inv_clothes!` macros:
``` rust
pub struct JacketClothes;
zara::inv_clothes!(
    JacketClothes,
    /* cold resistance, 0..100% */ 2.,
    /* water resistance, 0..100% */ 38.
);
```