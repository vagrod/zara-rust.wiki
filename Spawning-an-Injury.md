To spawn an injury, you must call
``` rust
person.health.spawn_injury(injury, body_part, activation_time);
```
where `injury` is an [injury description](https://github.com/vagrod/zara-rust/wiki/Declaring-an-Injury), `body_part` is a value from a `zara::body::BodyPart` enum, and `activation_time` is the time when this injury will become active.

On success, this method will return a key that was used to store this injury in a `health.injuries` collection.