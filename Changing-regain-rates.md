To control how fast stamina regains, adjust this value:
``` rust
player.health.stamina_regain_rate.set(value);
```

Value is in `0..100` percents per game second. Default value is `0.1`.

To control how fast blood level recovers, adjust this value:
``` rust
player.health.blood_regain_rate.set(value);
```

Value is in `0..100` percents per game second. Default value is `0.006`.

To control oxygen regain rate, adjust this value:
``` rust
player.health.oxygen_regain_rate.set(value);
```

Value is in `0..100` percents per game second. Default value is `0.05`.