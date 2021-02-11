Warmth level describes, how warm our character feels. This score depends on:
- Air Temperature
- Wind Speed
- Player's Wetness Level
- Cold Resistance of character [clothes](https://github.com/vagrod/zara-rust/wiki/Clothes)

This score for the most cosy warm feel is ranged between -5 and +5.\
Higher means warmer\hotter, lower means colder.

Here is a chart that shows how wind coldness score delta is calculated (wind speed (Y axis) vs air temperature (deg C, X axis)):
![Warmth Chart](http://imw.su/WarmthChart_Wind.png)

This chart shows how clothes cold protection affects warmth score (cold protection on X, air temperature on Y). The green zone is this -5..+5 sweetspot:
![Warmth Chart](http://imw.su/WarmthChart_Protection.png)

All these parameters are calculated and combined to give the final warmth score.\
This score can be used, for example, in [disease monitors](https://github.com/vagrod/zara-rust/wiki/Disease-Monitors) to decide whether is player cold enough to get flu.

If you want to access warmth score, call
``` rust
person.body.warmth_level()
```
This value is cached.