# Brief Description
Copier copies Timing Points to specified Hit Objects

***

## [Input](https://github.com/Eve-ning/amber/wiki/Input-Type)
❗️ **Take note that one input must be HitObject/Editor HitObject and the other should be Timing Point**

**✔️ Editor HitObject**

**✔️ HitObject**

**✔️ TimingPoint**

***

## ✖️ No Parameters

***

## Example

❕ **TP offset and HO column doesn't matter**

| offset |    1   |    2   |    3   |    4   |    5   | 6 | 7      | 8      |
|:------:|:------:|:------:|:------:|:------:|:------:|:-:|--------|--------|
|   HO   |        |    X   |        |    X   |        |   | X      |        |
|   TP   | 2.0 SV | 1.0 SV |        |        |        |   |        |        |
| result |        | 2.0 SV | 1.0 SV | 2.0 SV | 1.0 SV |   | 2.0 SV | 1.0 SV |

## Limits
❗️ Take note that copied Timing Points may overlap.
