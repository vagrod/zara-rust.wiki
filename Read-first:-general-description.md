Zara consists of a number of "submodules": some are built-in, some are optional, and some can be added or removed at any time.\
The core "entry point" is [ZaraController](https://github.com/vagrod/zara-rust/blob/master/zara/src/lib.rs). It consists of:
- [health](https://github.com/vagrod/zara-rust/tree/master/zara/src/health) subcontroller
- [body](https://github.com/vagrod/zara-rust/tree/master/zara/src/body) subcontroller
- [inventory](https://github.com/vagrod/zara-rust/tree/master/zara/src/inventory) subcontroller
- [player_state](https://github.com/vagrod/zara-rust/blob/master/zara/src/player.rs) node
- [environment](https://github.com/vagrod/zara-rust/blob/master/zara/src/world.rs) node

These are built-in. `player_state` and `environment` are simple nodes that contain information about player movement and environment, and are designed to be controlled only from "outside", at any time.

`ZaraController` contains a number of methods to do most common things, like eat/drink, take appliance (make injection, put bandage), dress and undress.\
Then we have optional nodes that we can add (and in some cases remove at any time):
- Crafting recipes
- Clothes groups
- Disease monitors
- Side effects monitors
- Inventory monitors

First two are "register-only", they cannot be removed later. Monitors can be added and removed at any time.\
Generally speaking, initializing Zara instance will look like this:
```
create instance of Zara with events listener
register on it crafting recipes (if any)
register on it clothes groups (if any)
add to it all disease monitors (if any)
add to it all side effects monitors (if any)
add to it all inventory monitors (if any)
```
and then
```
call update method on this instance every frame
```
Adjust environment properties and player status any time they need to be changed (tell Zara that character starts running or swimming, that wind speed changed, or rain started -- and so on).