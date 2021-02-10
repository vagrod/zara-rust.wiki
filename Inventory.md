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
This value is cached, so you can use it frequently. This value is a sum of all inventory items weights minus weight of [clothes](https://github.com/vagrod/zara-rust/wiki/Clothes) character is wearing at that moment.

## Accessing inventory items
To access collection of inventory items directly, use the `items` field. In order to do anything with it, you must borrow the collection:
``` rust
let b = person.inventory.items.borrow();
let meat = match b.get("Meat") {
    Some(item) => item,
    ...
}
```
Every inventory item has `as_any` function that returns this instance as `Any`, allowing you do downcast to the actual type, like
``` rust
let meat = match item.as_any().downcast_ref::<Meat>() {
    Some(m) => m,
    ...
}
```
**Do not alter this collection directly, use add_item, remove_item methods, otherwise inventory weight will not be recalculated.**

## Checking if item exists
You can check if item exists in the inventory by calling the `has_item` function that returns `bool`.
``` rust
let result = person.inventory.has_item(item_name);
```

## Implementing inventory items
You can implement new item types by implementing trait `zara::inventory::items::InventoryItem` by hand, or use macros. More on this [here](https://github.com/vagrod/zara-rust/wiki/Implementing-inventory-items).\
**Do not change `count` of the item directly. If you do so, inventory won't refresh its total weight.**

## How to add items to the inventory
You must create an instance of inventory item and call `add_item`:
``` rust
let item = Box::new(Meat { count: 1 });
person.inventory.add_item(item);
```

## How to remove item from the inventory
To completely remove all items of a particular kind from the inventory, you call
``` rust
person.inventory.remove_item(item_name);
```
where `item_name` is unique name of an item kind. 

## Quickly get weight of a particular item
Use `get_weight_of` function. It will return weight value or `None` if item is not found.

## Quickly get count of a particular item
Use `get_count_of` function. It will return count value or `None` if item is not found.

## Forcing inventory to recalculate its weight
To do that, call
``` rust
person.inventory.recalculate_weight();
```