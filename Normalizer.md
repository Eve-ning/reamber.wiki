# Brief Description
Normalizes charts with changing BPMs

📄 Eg.

#### To normalize to 100 BPM
| offset |    1    |    2    | 3 | 4 |    5    |
|:------:|:-------:|:-------:|:-:|:-:|:-------:|
|   TP   | 200 BPM | 100 BPM |   |   | 500 BPM |
| result | 1.0 SV  | 2.0 SV  |   |   | 0.4 SV  |

***

## [Input](https://github.com/Eve-ning/amber/wiki/Input-Type)
**❌ Editor HitObject**

**❌ HitObject**

**✔️ TimingPoint (Must Contain BPM)**

***

### ⚪️ Parameters

#### ⚫️ Manual Override
Instead of picking BPMs from the list, you can manually override and pick a BPM on your own to normalize to.
