# Brief Description
Two Point Bezier is similar to the old Two Point Function.

Two points are created, and you create your own bezier & anchor function with it.

## [Input](https://github.com/Eve-ning/amber/wiki/Input-Type)
**✔️ Editor HitObject (2 Notes)**

**✔️ HitObject**

**✔️ TimingPoint**

***

### ⚪️ Parameters

#### ⚫️ Start & End Anchor Parameters
- Start Offset
- End Offset
- Start Value
- End Value

These are self explanatory.

❗️ Start Offset cannot be larger than End

#### ⚫️ Input Bounds
You can input any object with 2 offsets to update the bounds.

📝 If there are more than 2 objects, the program will only take the first 2

📝 It must be more than or equal to 2 objects.

#### ⚫️ Interval
This value tells the program how often to add a Timing Point.

The lower the value, the smoother the function. However, due to the nature of bezier calculation,
the intervals aren't fixed in bezier adjusted sections.

❗️ If your interval is larger than the offset domain, bezier points cannot be generated.

#### ⚫️ Average
This value tells you the average SV or BPM of the function.

📝 The average omits invalid values, e.g. SV < 0.01.

***

### ⚪️ Controls
The basic controls would be to hover over the graph and press the corresponding keys to add points.

You can also scroll and drag the graph to fine tune your points.

| Shortcut     | Function                        |
|--------------|---------------------------------|
| A            | Add Anchor                      |
| B            | Add Bezier                      |
| D/DEL        | Remove point close to the mouse |
| SCROLL       | Zoom                            |
| CLICK & DRAG | Move Y-axis Range               |

***

## Limits

❗️ osu!mania limits usable SVs from 0.01 - 10.0, values beyond this range will not be generated.

❗️ Due to bezier mathematical formula, the program can only handle up to 66 Bezier Points between 2 anchors.

