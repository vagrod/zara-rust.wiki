Clothes are a kind of inventory items. More on how to declare them [here](https://github.com/vagrod/zara-rust/wiki/Implementing-inventory-items).

Every clothes item has its own cold- and water-resistance levels that are directly affecting player's `warmth` and `wetness` levels.\
Inventory will ignore clothes items that player is wearing when calculating the total inventory weight.

## Put on clothes
To put on clothes, call
``` rust
person.put_on_clothes(clothes_item_name);
```
Where `clothes_item_name` is a unique name of the inventory item.

## Take off clothes
To take off clothes item, call
``` rust
person.take_off_clothes(clothes_item_name);
```

Clothes items can be grouped into the [clothes groups](https://github.com/vagrod/zara-rust/wiki/Clothes-groups) that can give extra cold- and water-resistance.

## Access clothes
To access clothes, use `clothes` collection
``` rust
person.body.clothes.borrow()...
```
This is a list of inventory items names.

## Get the total resistance levels
To get final value of cold- and water-resistances of a player, call
``` rust
person.body.total_cold_resistance();
person.body.total_water_resistance();
```