If you want to decrease count of a particular item kind, use `use_item` method:
``` rust
person.inventory.use_item(item_name, amount_to_waste);
```
where `item_name` is unique name of an item kind. This will call `set_count` on the respective item and recalculate total inventory weight. If item is infinite, nothing will happen. If `amount_to_waste` is greater than `count`, `InventoryUseErr::InsufficientResources` will be returned. If `amount_to_waste` is equal to item's `count`, this item will be removed from the inventory.

If item is a [consumable](https://github.com/vagrod/zara-rust/wiki/Consumables), and you want not to waste it but to [consume it properly](https://github.com/vagrod/zara-rust/wiki/How-to-eat-or-drink), use `person.consume` method.\
If item is an [appliance](https://github.com/vagrod/zara-rust/wiki/Appliances), and you want not to waste it but to [apply it properly](https://github.com/vagrod/zara-rust/wiki/Appliances), use `person.take_appliance` method.
