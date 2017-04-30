Often, consecutivity of slots is important. For instance, if a shifter shifts in a day until evening, the following day the same shifter would be sad starting her shift on early morning. Similarly, an afternoon shift is better after having done a morning shift the day before.

This aspect is addressed through `ConsecutiveSlot` configuration, as shown below.

## Discouraging a shift after another

```cs
var problem = ProblemBuilder.Configure()
  ...
  .Multiplying.AptitudeBy(0.05F) // discouraging aptitude (lower than 1)
    .WhenSlots().From(5).To(9) // afternoon shifts
    .IsFollowedBySlots().From(0).To(4) // morning shifts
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

## Encouraging a shift after another

Let's see a second example, using the following configuration.

```cs
var problem = ProblemBuilder.Configure()
  ...
  .Multiplying.AptitudeBy(2.5F) // encourging aptitude (higher than one)
    .WhenSlots().From(0).To(4) // morning shifts
    .IsFollowedBySlots().From(5).To(9) // afternoon shifts
  ...
```

In this case we encourage the engine to choose an afternoon shift after having chosen a morning shift in the day before (which makes happy the shifter). A solution is the following.

```
Fitness: 0,984403729438782
Evaluated solutions: 162500
 -,  3,  9, 11,  -,  3, 11,  -,  2,  3,  8, 10,  -,  1,  7, 12,  -,  4, 11,  -,  1,  9,  1, 13,  -,  2,  5, 13,  -,  1
 2,  9, 11,  -, 11,  -,  4,  3,  7, 12,  -,  9,  2,  6,  8, 10,  -,  -,  4,  5,  5,  1,  0,  -,  -,  9,  1,  1, 10,  -
12,  -,  0,  7, 10,  -,  9,  4,  3,  7, 13,  -,  -, 11,  -,  4, 12,  -,  1,  8, 13,  -,  5, 12,  -,  0,  7,  4, 11,  -
 6, 11,  -,  0,  6,  0, 13,  -, 12,  -,  5,  0, 10,  -,  1,  7, 11,  -, 10,  -,  0,  8, 12,  -,  8,  7,  9, 10,  -, 13
 5, 10,  -,  6,  1,  8, 10,  -,  0,  8, 10,  -, 13,  -,  3,  6,  0,  7,  9,  -,  -, 11,  -,  9, 10,  -, 12,  -,  0,  7
 -, 12,  -,  2,  8,  7,  0,  5,  -,  -,  3,  6, 12,  -,  2,  5, 13,  -,  7,  0, 11,  -,  6,  4,  9, 12,  -,  9,  3,  8
 4,  4,  4, 13,  -,  4,  1, 10,  -,  6,  0,  1,  8, 12,  -,  -,  9, 13,  -,  3,  8,  5, 10,  -,  6,  5, 13,  -,  2,  9
11,  -, 10,  -,  9, 13,  -,  6,  8, 10,  -,  4,  7, 13,  -,  1,  6,  3,  8, 12,  -,  -,  8,  5,  2, 13,  -, 11,  -,  0
 -,  1,  7, 10,  -,  6,  2,  7, 10,  -,  4,  3,  6,  7,  5,  -,  -,  2,  6,  1,  7, 13,  -,  -, 12,  -,  2,  7,  1,  5
10,  -,  3,  4,  3, 10,  -,  1,  9,  1, 12,  -,  3,  3,  9,  3,  5,  -,  -, 13,  -,  3,  7, 11,  -,  4,  6,  5, 12,  -
 1,  7,  6,  8, 13,  -,  -,  2, 11,  -,  9, 12,  -,  4,  4,  8,  2,  8,  -,  -, 12,  -,  3,  3, 11,  -,  4,  2,  5, 11
13,  -,  8,  1,  4, 12,  -, 12,  -,  4,  6,  7, 11,  -, 13,  -,  3, 12,  -,  9,  3,  2,  4,  6,  -,  -,  0,  8,  6,  2
 3,  6,  2,  5,  2,  -,  -,  9, 13,  -,  1,  8,  0,  8, 11,  -,  -,  0,  0,  7,  4, 12,  -,  -,  3,  6,  3,  6, 13,  -
 8,  0, 13,  -,  0,  5,  6,  0,  5,  -,  -,  5,  4,  9, 10,  -,  1,  9, 12,  -, 10,  -, 13,  -,  5,  1,  8, 12,  -, 12
 -,  8,  1,  3,  7, 11,  -,  -,  1,  2,  2, 11,  -,  0,  6, 11,  -,  1,  3,  6,  2,  6,  -,  -,  4,  8, 11,  -,  9, 10
 7, 13,  -, 12,  -,  1,  7, 13,  -, 11,  -,  2,  5,  2, 12,  -,  4,  5, 13,  -,  9,  0,  2,  8,  1,  -,  -,  0,  4,  6
 0,  5, 12,  -,  5,  9,  8, 11,  -, 13,  -, 13,  -, 10,  -,  0,  7, 11,  -,  2,  6, 10,  -,  0,  0,  3, 10,  -,  7,  4
 9,  2,  5,  9, 12,  -,  -,  8,  4,  0, 11,  -,  9,  5,  0, 13,  -, 10,  -, 10,  -,  4,  9, 10,  -, 11,  -,  3,  8,  3
```

In this solution, afternoons (5-9) follow mornings (0-4) 80 times. Mornings (0-4) follow mornings (0-4) 24 times. Nights (10-13) follow mornings (0-4) 25 times. It's clear how the engine is polarized towards the *'morning before afternoon'* rule.

Note. There is a bug (described in [Issue #6](https://github.com/supix/NaturalShift/issues/6)) that throws an exception when configured consecutive slot aptitude is low enough: so, please don't use aptitudes greater then 2.