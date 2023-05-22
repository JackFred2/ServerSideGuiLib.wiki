# Input Types

The currently supported inputs are as follows:

| Name                     | Player Interaction Equivalent   | Player-Rebindable | Needs an item to trigger | Works off-screen | Notes                                                              |
|--------------------------|---------------------------------|-------------------|--------------------------|------------------|--------------------------------------------------------------------|
| Left Click               | Picking up or placing a stack   |                   |                          | ✅                |                                                                    |
| Shift Left Click         | Quick-moving a stack            |                   |                          |                  |                                                                    |
| Right Click              | Split a stack                   |                   |                          | ✅                |                                                                    |
| Shift Right Click        | ?                               |                   |                          |                  |                                                                    |
| Middle Click             | Clone an ItemStack              |                   |                          | ✅                | Only triggered if the player is in Creative Mode                   |
| Double Left Click        | Pick up all similar Items       |                   |                          |                  | Always preceded by 2 Left Click events; not sent if Shift is held. |
| Drop (default Q)         | Drop a single item              | ✅                 | ✅                        |                  |                                                                    |
| Control Drop (default Q) | Drop a stack of items           | ✅                 | ✅                        |                  |                                                                    |
| Hotbar (default 1-9)     | Swap with a stack on the hotbar | ✅                 |                          |                  | Will continuously trigger if held                                  |

If using `LabelBuilder#addInputHint`, then rebindable inputs will correctly show the client's bound key.