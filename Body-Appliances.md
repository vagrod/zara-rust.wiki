Body appliances can be anything like bandages or splints. These are things that stay on a body after being applied.

After the `take_appliance` call with an item that implements `ApplianceDescription` trait with `is_body_appliance` `true`, player's `appliances` collection will be altered to display this appliance. You can access this information at any time:
``` rust
person.body.appliances.borrow()...
```
This collection holds a set of body appliances that contain name of the inventory item and body part to which this appliance has been applied to.\
If `person.take_appliance` is called for a body appliance, it will fail if this kind of body appliance already applied to this body part.

To remove body appliance, call
``` rust
person.remove_appliance(item_name, body_part)
```
This call will not add this appliance item back to the inventory.