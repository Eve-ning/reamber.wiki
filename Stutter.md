# Brief Description
Stutter is a SV generating function that generates 2 SVs as follows:

#### Initial SV
This SV is placed on the notes given, giving it the initial SV as provided

#### Second SV
This SV is used to normalize the Initial SV effect such that it matches the Average SV provided

#### End SV
This SV is located at the very last note, normalizing the speed according to the Average SV provided

***

## [Input](https://github.com/Eve-ning/amber/wiki/Input-Type)
**✔️ Editor HitObject**

**✔️ HitObject**

**❌ TimingPoint**

***

### ⚪️ Parameters

#### ⚫️ Initial SV
This is where you specify your Initial SV

#### ⚫️ Threshold
Threshold is where you would like to place your **Second SV**

It is measured by % distance from the **current note** and the **following note**

📃 _Eg. **THRESHOLD 50** will put the Second SV in the middle of all notes_

#### ⚫️ Average SV
This is where you specify your Average SV

***

## Limits
❗️ osu!mania limits usable SVs from 0.1 - 10.0, hence adjusting the threshold will result in changing limits to Initial SV.
