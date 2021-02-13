In order to function correctly, Zara must know a thing or two about the world "outside".\
This is controlled by accessing the `person.environment` field as described [here](https://github.com/vagrod/zara-rust/wiki/Controlling-weather).

Environment data consists of:
- Temperature (degrees C)
- Wind speed (m/s)
- Rain intensity (0..1)

Based on these parameters for example, [warmth](https://github.com/vagrod/zara-rust/wiki/Warmth-level) and [wetness](https://github.com/vagrod/zara-rust/wiki/Wetness-level) levels are calculated.\
You can also use them in your monitors to make a desicions.