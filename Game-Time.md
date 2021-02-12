Zara uses its own `zara::utils::GameTime` structure to describe game time.\
Game time is crucial for Zara, it is heavily relying on the passage of time.

`GameTime` is basically glorified `Duration`. It can be converted from and to it without any losses. `GameTime` in comparison has more comfortable facade, giving you fields like `day`, `hour`, `minute` and `second`. The idea is -- your new game starts at game time `0:0:0:0`, and progresses in some way with every frame. And Zara always knows the current game time, so you can for example schedule a new [disease](https://github.com/vagrod/zara-rust/wiki/Diseases).\
Value of `5:6:12:34` reads as "5th day, 6th hour, 12th minute and 34th second of gameplay".

To progress game time, you must call **every frame**
``` rust
person.environment.game_time.add_seconds(amount_of_game_seconds);
```
`amount_of_game_seconds` most likely will be calculated like `frame_time * some_multiplier`, where `some_multiplier` controls, how much faster or slower game time progresses in comparison to the real time. `some_multiplier=10.` will make game time tick ten times faster that the real time.

Game time structure has its lighter cousin -- `GameTimeC`. This is the structure you will be working most often with. It is a simple snapshot of a gametime, and is passed to all callback methods in Zara for you to interact.