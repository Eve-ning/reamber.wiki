# Brief Description
Two Point Function is where you specify the Initial and End Offset and you create a function between it.

## 💹 Sub-Functions

### Linear Function
### Sine Function

Both of these functions are **added** directly to each other to create the Two-Point Function.

***

## [Input](https://github.com/Eve-ning/amber/wiki/Input-Type)
**✔️ Editor HitObject (2 Notes)**

**❌ HitObject**

**❌ TimingPoint**

***

### ⚪️ Parameters

#### ⚫️ Live Graph Update
You can check this box to immediately see the changes in the graphs when you alter the sliders.

❗️ If you experience heavy lag, turn this off or lower the **Intermediate Point** value.

#### ⚫️ Intermediate Points
This value changes the number of SVs/BPMs generated in the program and in the graph.

❗️ Note that the higher the value, the slower it would be to process the graph.

***

### ⚪️ Linear Function
#### ⚫️ Initial SV 
This SV specifies the initial SV which is placed on the first note.

#### ⚫️ End SV
This SV specifies the end SV which is placed on the last note.

***

### ⚪️ Sine Function
#### ⚫️ Amplitude
This value specifies the amplitude of the function by **%**.

This is relative to the **Initial SV**.

#### ⚫️ Offset
This value offsets the sine function by **% of π**.

#### ⚫️ Frequency
This value alters the **x value** through multiplication by **%**.

***

## Limits
❗️ Limits to certain values are set to prevent any crashing of the program. The current values given are such that it is beginner friendly.

❗️ As said in **Intermediate Points**, do not raise the value too high, else it will cause a lot of lag to the program.

❗️ osu!mania limits usable SVs from 0.1 - 10.0, values beyond this range will not be generated.