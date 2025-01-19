Warmth level describes, how warm our character feels. This score depends on:
- Air Temperature
- Wind Speed
- Player's Wetness Level
- Cold Resistance of character [clothes](https://github.com/vagrod/zara-rust/wiki/Clothes)

This score for the most cosy warm feel is ranged between -5 and +5.\
Higher means warmer\hotter, lower means colder.

Here is a chart that shows how wind coldness score delta is calculated (wind speed (Y axis) vs air temperature (deg C, X axis)):
![Warmth Chart](https://github.com/user-attachments/assets/7a335eb3-1a63-4cb6-9e66-ca5c4c37e613)

This chart shows how clothes cold protection affects warmth score (cold protection on X, air temperature on Y). The green zone is this -5..+5 sweetspot:
![Cold Protection Chart](https://github.com/user-attachments/assets/ec346dd0-cdf5-4783-8a18-4b7381ef9f3b)

All these parameters are calculated and combined to give the final warmth score.\
This score can be used, for example, in [disease monitors](https://github.com/vagrod/zara-rust/wiki/Disease-Monitors) to decide whether is player cold enough to get flu.

If you want to access warmth score, call
``` rust
person.body.warmth_level()
```
This value is cached.