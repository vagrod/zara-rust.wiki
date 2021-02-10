Declaring instance dead will set according flag, and `person.is_alive()` call will return `false`.\
Zara can declare instance dead when death probability of a disease of injury stage is satisfied. You can do this any time by calling 
``` rust
person.declare_dead();
```
If `is_alive()` is `false`, any methods calls on this instance will fail with `Err`.