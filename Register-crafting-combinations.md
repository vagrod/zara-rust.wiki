To register crafting combinations (recipes) for the particular Zara instance, you need to call `register_crafting_combinations` method on the `inventory` and pass `Vec` of [combination descriptions](https://github.com/vagrod/zara-rust/wiki/Build-a-crafting-recipe), like this:
``` rust
person.inventory.register_crafting_combinations(
    vec! [
        crafting::Builder::start()
            .build_for("StoneAxe")
                .is("SharpenStone", 1)
                .plus("Stick", 3)
                .and("Rope", 2)
            .build(zara::inv_resullt!(StoneAxe { count: 1 })),

        crafting::Builder::start()
            .build_for("LeafHat")
                .is("Leaf", 30)
                .and("NeedleAndThread", 1)
            .build(zara::inv_resullt!(LeafHat { count: 1 })),

        crafting::Builder::start()
            .build_for("FishingRod")
                .is("Stick", 1)
                .plus("Liana", 1)
                .plus("Pin", 1)
                .and("Worm", 2)
            .build(zara::inv_resullt!(FishingRod { count: 1 })),
    ]
);
```