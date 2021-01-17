## Accessing the inventory

Every Zara instance has its own inventory.\
To access it, use the `inventory` field, for example
``` rust
person.inventory.add_item(...);
```

To access total inventory weight (in grams), call
``` rust
let weight = person.inventory.get_weight();
```
This value is cached, so you can use it frequently.

## Accessing inventory items
To access collection of inventory items directly, use the `items` field. In order to do anything with it, you must borrow the collection:
``` rust
let b = person.inventory.items.borrow();
let item = b.get("Meat").unwrap();
```
In this example `item` will contain boxed instance of the item.\
**Do not alter this collection directly, use add_item, remove_item methods, otherwise inventory weight will not be recalculated.**

## Checking if item exists
You can check if item exists in the inventory by calling the `has_item` function that returns `bool`.
``` rust
let result = person.inventory.has_item(item_name);
```

## Implementing inventory items
To declare a new type of inventory item, you need to create a `struct` that implements the `zara::inventory::InventoryItem` trait.

This trait has a number of functions:
- `get_name`: returns the unique name of this item **kind**, not the unique name of the item instance.
- `get_count`: returns how many items of this kind is present
- `set_count`: sets how many items of this kind is present
- `get_total_weight`: returns the weight of all items of this kind, in grams
- `consumable`: optional component that can have a value of `zara::inventory::ConsumableBehavior` trait object that marks this item kind as a [consumable](https://github.com/vagrod/zara-rust/wiki/Consumables) and describes properties of this item as a food or water of some sort

``` rust
struct MeatItem {
    count: Cell<usize>
}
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
**Do not change `count` of the item directly. If you do so, inventory won't refresh its total weight.**

## How to add items to the inventory
You must create an instance of inventory item and call `add_item`:
``` rust
let item = Box::new(MeatItem { count: Cell::new(0) });
person.inventory.add_item(item);
```

## How to remove item from the inventory
To completely remove all items of a particular kind from the inventory, you call
``` rust
person.inventory.remove_item(item_name);
```
where `item_name` is unique name of an item kind. 

## How to update items count
To update items count of a particular items kind, call
``` rust
person.inventory.change_item_count(item_name, new_count);
```
where `item_name` is unique name of an item kind. This will call `set_count` on the respective item and recalculate total inventory weight.