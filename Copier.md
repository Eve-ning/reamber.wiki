# Brief Description
Copier copies Timing Points to specified Hit Objects

📄 Eg.

❕ **TP offset and HO column doesn't matter**

| offset |    1   |    2   |    3   |    4   |    5   | 6 | 7      | 8      |
|:------:|:------:|:------:|:------:|:------:|:------:|:-:|--------|--------|
|   HO   |        |    X   |        |    X   |        |   | X      |        |
|   TP   | 2.0 SV | 1.0 SV |        |        |        |   |        |        |
| result |        | 2.0 SV | 1.0 SV | 2.0 SV | 1.0 SV |   | 2.0 SV | 1.0 SV |

***

## [Input](https://github.com/Eve-ning/amber/wiki/Input-Type)

👍 You can copy to and from any type of input.

📝 Editor HitObjects will be casted to HitObjects.

**✔️ Editor HitObject**

**✔️ HitObject**

**✔️ TimingPoint**

***

## ✖️ No Parameters

***

## Limits
❗️ Take note that copied Timing Points may overlap.
