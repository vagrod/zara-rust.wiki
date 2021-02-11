## What is clothes group?

Clothes items can be combined into a sets. If player is wearing the whole set, additional water- and cold-resistance bonuses are applied when calculating `warmth` and `wetness` levels.

## Registering groups
To register clothes groups, use this method:
``` rust 
person.body.register_clothes_groups(
    vec![
        ClothesGroupBuilder::start()
            .with_name("Water Resistant Suit")
                .bonus_cold_resistance(2)
                .bonus_water_resistance(7)
                .includes(
                    vec![
                        ("Pants", Box::new(PantsClothes)),
                        ("Jacket", Box::new(JacketClothes)),
                        // ... and so on
                    ]
                )
            .build(),
         // ... and so on
    ]
);
```

`zara::body::ClothesGroupBuilder` allows you to easily describe clothes group: how much bonus water- and cold-resistance it gives, and which items are defining it.

To the `.include` method you must pass an array of `inventory item name`-`ClothesDescription` pairs. More on clothes inventory items [here](https://github.com/vagrod/zara-rust/wiki/Implementing-inventory-items).

## Checking for clothes group
To see if player is wearing a set of clothes that is matching one of registered clothes groups, use
``` rust
person.body.clothes_group()
```
It will return clothes group data or `None` if there is no match.