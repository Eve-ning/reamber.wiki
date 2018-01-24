# Brief Description
Stutter is a SV generating function that generates 2 SVs as follows:

#### Initial SV
This SV is placed on the notes given, giving it the initial SV as provided

#### Second SV
This SV is used to <span style="color:blue">normalize </span>the Initial SV effect such that it matches the average SV provided

#### End SV
This SV is located at the very last note, normalizing the speed according to the average SV provided

## Parameters

#### Initial SV
This is where you specify your Initial SV

#### Threshold
Threshold is where you would like to place your **Second SV**

It is measured by % distance from the **current note** and the **following note**

_Eg. **THRESHOLD 50** will put the Second SV in the middle of all notes_

## Limits
osu!mania limits usable SVs from 0.1 - 10.0, hence adjusting the threshold will result in changing limits to Initial SV