To consume an item that has the [consumable](https://github.com/vagrod/zara-rust/wiki/Consumables) option, call
``` rust
person.consume(item_name);
```
where `item_name` is a unique name of the item kind whose instance should be consumed. Method will return `true` on success.

This call will decrease count of the particular item kind, recalculate inventory weight, notify all [disease monitors](https://github.com/vagrod/zara-rust/wiki/Disease-Monitors) and active [diseases](https://github.com/vagrod/zara-rust/wiki/Declaring-a-Disease), and fire the `ItemConsumed` game event.