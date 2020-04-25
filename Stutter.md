# Brief Description
Stutter is a SV/BPM generating function that generates multiple SV as follows:

#### Initial SV/BPM
This SV/BPM is placed on the notes given, giving it the initial SV/BPM as provided

#### Threshold SV/BPM
This SV/BPM is used to normalize the Initial SV/BPM effect such that it matches the Average SV/BPM provided

#### End SV/BPM
This SV/BPM is located at the very last note, normalizing the speed according to the Average SV/BPM provided

***

## [Input](https://github.com/Eve-ning/amber/wiki/Input-Type)
**✔️ Editor HitObject**

**✔️ HitObject**

**✔️ TimingPoint**

***

### ⚪️ Parameters

#### ⚫️ Initial SV/BPM
This is where you specify your Initial SV/BPM

#### ⚫️ Threshold
Threshold is where you would like to place your **Threshold SV/BPM**

It is measured by % distance from the **current note** and the **following note**

📃 _Eg. **THRESHOLD 0.5** will put the Threshold SV/BPM in the middle of all notes_

#### ⚫️ Average SV/BPM
This is where you specify your Average SV/BPM

***

## Limits
❗️ osu!mania limits usable SVs from 0.01 - 10.0, hence adjusting the threshold will result in changing limits to Initial SV.
