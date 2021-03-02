To spawn a disease, you must call
``` rust
person.health.spawn_disease(disease, activation_time);
```
where `disease` is a [disease description](https://github.com/vagrod/zara-rust/wiki/Declaring-a-Disease), and `activation_time` is the time when this disease will become active.

On success, this method will return a key that was used to store this disease in a `health.diseases` collection.