To execute a crafting combination, call
``` rust 
person.inventory.execute_combination(combination_id)
```
This method will first check this combination for resources availability, and then will execute it. New item will be automatically added to the inventory. If item of this kind already exist, it will increase its count, as it is described in `crafting::Builder`'s `build` method.