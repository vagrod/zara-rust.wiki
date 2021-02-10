To check if player has everything he needs in his inventory to execute a particular crafting combination, call
``` rust
person.inventory.check_for_resources(combination_id)
```
It will return `Ok` if this combination can be executed.