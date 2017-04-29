Often, consecutivity of slots is important. For instance, if a shifter shifts in a day until evening, the following day the same shifter should not start her shift on early morning. Similarly, an afternoon shift is better after having done a morning shift the day before.

This aspect is addressed through `ConsecutiveSlot` configuration, as shown below.

```
var problem = ProblemBuilder.Configure()
  ...
  .Multiplying.AptitudeBy(0.05F)
    .WhenSlots().From(5).To(9)
    .IsFollowedBySlots().From(0).To(4)
  ...
```
In this case, morning slots (0-4) have low probability (i.e. aptitude) to be chosen by the engine right after an afternoon slot (5-9). Let's see a sample result.

```
Fitness: 0,949906647205353
Evaluated solutions: 142100
 *5*,  *7*,  *5*,  *5*,  *6*,  -,  -,  *7*,  *8*,  *9*,  *5*, 11,  -,  -,  3, 10,  -,  3,  4,  3,  4,  4,  -,  -,  0,  3,  *8*,  *8*, 12,  -
13,  -,  1, 13,  -,  2, 11,  -,  0,  *8*, 12,  -,  4,  *8*, 11,  -,  1, 11,  -,  *9*, 12,  -,  0,  3,  *8*,  *5*,  *7*,  -,  -,  *9*
 *6*,  *8*, 11,  -,  *9*, 11,  -,  1, 10,  -,  3,  *6*, 11,  -,  4,  0,  *6*,  *5*, 13,  -,  -,  1,  *9*, 12,  -,  *9*, 12,  -,  1, 12
 -,  1,  *7*,  *6*, 13,  -, 10,  -, 13,  -,  4,  1,  2,  *9*,  *5*,  -,  -,  4,  *9*,  *6*, 11,  -,  1,  *8*,  *7*, 12,  -,  0,  *5*, 10
 -,  2,  2,  3, 12,  -,  *6*,  *6*,  *5*,  *7*,  *9*,  -,  -,  4,  *8*,  *5*,  *9*, 10,  -,  -,  1, 12,  -,  0, 10,  -,  *5*,  *7*,  *7*, 13
 -,  4,  4,  2,  0,  *6*,  -,  -,  1,  4,  1, 12,  -,  2,  0,  3,  *8*,  *9*,  -,  -,  *7*,  *9*,  *8*, 11,  -,  1,  *9*, 10,  -,  *7*
 3,  *9*, 12,  -,  4,  3,  2, 11,  -, 12,  -,  4,  3, 10,  -,  2,  3,  0,  *8*,  *5*,  -,  -, 11,  -,  2,  *6*,  0, 13,  -,  4
12,  -,  *9*,  *7*,  *5*, 13,  -,  0,  4, 13,  -, 13,  -,  *5*,  *7*, 12,  -,  1, 10,  -,  *9*, 10,  -,  *7*, 13,  -,  1,  2,  3,  3
 *7*, 11,  -,  0,  *8*,  *7*, 12,  -,  2, 10,  -,  2,  *9*,  *6*,  *9*,  *6*,  -,  -,  3,  *7*, 10,  -, 12,  -,  3, 11,  -,  *6*,  *9*,  *8*
 *9*, 13,  -, 11,  -,  *8*,  *7*, 12,  -,  3,  0,  3, 10,  -,  1, 13,  -,  2,  *6*, 13,  -,  *7*,  *7*, 10,  -,  0,  2, 11,  -,  0
 2,  0,  0, 12,  -,  1,  *9*,  *5*, 11,  -,  2,  *7*,  *5*, 12,  -,  *9*,  *7*,  *6*, 12,  -,  *8*,  *5*,  *6*,  *5*, 12,  -,  -,  *9*, 13,  -
 1,  3,  *6*, 10,  -,  *5*,  3,  2,  *9*, 11,  -,  -,  1,  *7*, 13,  -,  *5*,  *7*,  *7*, 10,  -,  0, 13,  -,  1,  2,  4,  3, 11,  -
 0,  *6*, 10,  -,  3, 10,  -,  3,  *6*,  *5*, 10,  -, 13,  -, 12,  -,  0, 13,  -,  2,  2,  *8*,  *5*, 13,  -,  -,  *6*,  *5*,  *6*,  *5*
10,  -,  *8*,  *9*, 10,  -,  *5*, 13,  -,  2,  *6*,  *8*,  *8*, 11,  -,  -, 13,  -,  1,  0,  3, 11,  -,  *6*,  *6*,  *8*, 11,  -,  0,  2
 4,  *5*, 13,  -,  1,  4,  0, 10,  -,  0,  *7*, 10,  -,  3,  *6*,  *8*, 12,  -,  2, 12,  -,  *6*, 10,  -,  4, 13,  -, 12,  -,  1
 *8*, 10,  -,  4, 11,  -,  *8*,  *9*, 12,  -, 11,  -,  *6*, 13,  -,  1,  4,  *8*, 11,  -, 13,  -,  3,  1,  *5*, 10,  -,  4,  2,  *6*
11,  -,  3,  1,  2,  0,  1,  -,  -,  *6*,  *8*,  *9*, 12,  -,  2,  *7*, 10,  -,  *5*,  4,  0,  2,  4,  -,  -,  4,  3,  1,  *8*,  -
 -, 12,  -,  *8*,  *7*, 12,  -,  4,  3,  1, 13,  -,  0,  0, 10,  -, 11,  -,  0,  1,  *5*, 13,  -,  2,  *9*,  *7*, 10,  -,  4, 11
```

In the above scheme, afternoon shifts (5-9) have been highlighted through asterisks. As you can see, the requirement is actually always respected. Though, this is not guaranteed, being the aptitude, albeit very low (0.05), not null.

In case you want to **strictly** enforce this requirement, it is possible to set aptitude to zero. Anyway this would compromise the workshift global coverage leaving slots empty when the engine is not able to always meet the requirement.