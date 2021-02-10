Crafting combination (crafting recipe) described with the `zara::inventory::crafting::CraftingCombination` object.

You can create it two ways:
1. By using `CraftingCombination::new` method where you pass the `name` of the resulted item and the `Vec` of `zara::inventory::crafting::ItemInCombination` items. Every `ItemInCombination` contains `item_name` and `count` -- how many items of this kind you need to have to do this combination:
``` rust 
let combination = CraftingCombination::new(format!("Fishing Rod"), 
    vec![
	ItemInCombination::new("Stick", 1),
	ItemInCombination::new("Liana", 1),
	ItemInCombination::new("Pin", 1),
	ItemInCombination::new("Worm", 2),
    ], Box::new(|| Box::new(FishingRod { count: 1 })));
```

2. By using `zara::inventory::crafting::Builder` that allows you to create combination in a fluent manner:
``` rust
let combination = crafting::Builder::start()
    .build_for("FishingRod")
        .is("Stick", 1)
        .plus("Liana", 1)
        .plus("Pin", 1)
        .and("Worm", 2)
    .build(zara::inv_result!(FishingRod { count: 1 }));
```
Closure you pass is a function that creates actual inventory item that you can set up any way you want. See more [here](https://github.com/vagrod/zara-rust/wiki/Executing-crafting-combinations).

Both of these approaches will result in a same `CraftingCombination` instance.\
Order of the items does not matter.

Every crafting combination has its unique `unique_key` that is calculated dynamically for every set of items. Every particular set of items will always have the same `unique_key` regardless of their order.