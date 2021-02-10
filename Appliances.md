Appliances are a kind of inventory items. More on how to declare them [here](https://github.com/vagrod/zara-rust/wiki/Implementing-inventory-items).

Appliances are separated into injections and body appliances. No matter what type of appliance it is, you should call
``` rust 
person.take_appliance(item_name, body_part)
```
to apply it. \
Any appliance is linked to a body part. For injection -- in which body part this substance was injected; for body appliances -- which part of the body received a bandage or splint (or anything like that).

There is no special logic for appliances-injections, but body appliances have [their own logic](https://github.com/vagrod/zara-rust/wiki/Body-Appliances).