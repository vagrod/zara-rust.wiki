Every injury stage can have a blood drain associated with it. In this case, player's blood level will be gradually decreasing by the amount declared in a stage description.\
You can forcibly stop blood loss for any injury by calling
``` rust
injury.stop_blood_loss();
```

To resume blood loss for the particular injury, call
``` rust
injury.resume_blood_loss();
```

These calls will fire the `BloodLossStopped` and `BloodLossResumed` [game events](https://github.com/vagrod/zara-rust/wiki/Game-events) respectively.

You can check if particular injury has blood drain stopped by calling
``` rust
let value = injury.is_blood_stopped();
```