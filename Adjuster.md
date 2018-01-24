# Brief Description
The Adjuster lets you adjust SVs/BPMs

***

## [Input](https://github.com/Eve-ning/amber/wiki/Input-Type)
**❌ Editor HitObject**

**❌ HitObject**

**✔️ TimingPoint**

***

### ⚪️ Parameters

#### ⚫️ Adjust Type
Choose which type of TimingPoint to adjust.

#### ⚫️ Multiply
The program will multiply the function according to the **Zero**.

❕ Multiply is applied **after** Add.

#### ⚫️ Zero
This specifies where the **Zero** should be.

##### Explanation of Zero
> **Zero** is where the graph will **shrink to** if Multiply goes to 0.

> **Zero** is where the graph will **expand from** if Multiply goes to infinity.

#### ⚫️ Offset
This offsets the offset of all Timing Points.

#### ⚫️ Add
This adds directly to the values of Timing Points.

❕ Multiply is applied **after** Add.

***

### ⚪️ Options

#### ⚫️ Auto Zero
The program sets the **Zero** to the average SV.

❗️ This will not be enabled if you have **Multiply** that is not 1.0.

#### ⚫️ Invert
Inverts the value according to the **Zero**.

#### ⚫️ Live Graph Update
You can check this box to immediately see the changes in the graphs when you alter the values

❗️ If you experience heavy lag, turn this off.

***

### ⚪️ Graph Type

**You can specify which type of Graphs you would like to see.**

#### 📈 Line
#### 📈 Scatter

***

## Limits
❗️ Limits to certain values are set to prevent any crashing of the program. The current values given are such that it is beginner friendly.
