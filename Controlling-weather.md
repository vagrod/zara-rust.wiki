To control weather (environment) options, use `person.environment` field at any time, for example:
``` rust
person.environment.wind_speed.set(8.); // m/s
person.environment.temperature.set(26.3); // degrees C
person.environment.rain_intensity.set(0.14); // 0..1, where 1 is rain storm
```