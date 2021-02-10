If you need to pause Zara instance so it ignores all `update` calls, do this:
``` rust
person.pause();
```
To unpause the instance, do
``` rust
person.resume();
```

To check if instance is paused, call
``` rust
person.is_paused()
```

If you call any methods like `consume`, `put_on_clothes`, `take_appliance`, etc. when instance is paused, you'll get `Err`.