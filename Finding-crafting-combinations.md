To check which [registered crafting recipes](https://github.com/vagrod/zara-rust/wiki/Register-crafting-combinations) are suitable for a given set of items, call this function:
``` rust
let res = person.inventory.get_available_combinations_for(items_names_list);
```
where `items_names_list` is a `Vec` of inventory items `names`. Order of items does not matter.\
This function will return a list of `unique ids` for all suitable combinations.