You can call 
``` rust
person.body.start_sleeping(for_how_many_game_hours);
```
This will set `person.body.is_sleeping` to `true`, and health checks will start to happen much more often.\
When [game time](https://github.com/vagrod/zara-rust/wiki/Game-Time) reaches `game time when start_sleeping happened + for_how_many_game_hours`, event `WokeUp` will be fired, and `person.body.is_sleeping` will be set back to `false`.

You may want to [progress game time](https://github.com/vagrod/zara-rust/wiki/Game-Time) faster during the sleep, not in game seconds but in game hours per real second, but it's up to you :)

Some [disease monitors](https://github.com/vagrod/zara-rust/wiki/Disease-Monitors) and [side effects monitors](https://github.com/vagrod/zara-rust/wiki/Side-effects-Monitors) may look at `is_sleeping` to change some probabilities and behavior.