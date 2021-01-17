Zara relying on player status. It must know, what player is doing at any moment, so you must provide Zara with this information by altering the `person.player_state` object at any time, like this:
``` rust
person.player_state.is_running.set(true);
```