`CrossItemAptitude` can be used when two (or more) shifters should not, or should, do the same shift. For instance, this can happen when:

* two shifters are particularly smart, lead the group, and it is better that they do not shift together;
* a shifter is going to be trained, and it is better that she shifts together with her trainer;
* two shifters tend to quarrel, and it is better that they do not shift together.

In order for two shifters to shift together, the engine can be configured as follows:

```cs
  var problem = ProblemBuilder.Configure()
    ...
    .ConsideringThat
      .WhenItem(0).CoversSlot(0)
      .AptitudeIsMultipliedBy(5).ForItem(1).CoveringSlot(1)
    ...
```

In this case, the engine is encouraged to make item 1 shift on slot 1 when item 0 shifts on slot 0. A solution is the following.

```
Fitness: 0,959936082363129
Evaluated solutions: 65400
 1, 12,  *0*, 13,  *0*,  -,  -,  3,  8,  7,  5,  5,  -,  -,  2,  *0*, 11,  9,  3,  -,  -, 11,  2, 13, 13,  *0*,  -,  -, 12,  6
 0,  2,  *1*,  5,  *1*,  -,  -, 13,  3,  2,  0,  9,  -,  -,  0,  *1*,  7,  4,  4,  -,  -,  3, 13,  9,  6,  *1*,  -,  -, 10,  8
 9, 13,  -,  7,  2,  6,  9, 10,  -,  -, 10,  2, 11,  5,  7,  -,  -,  8,  0,  0,  3,  1,  -,  -,  5,  3,  0,  4, 13,  -
 -,  1,  6,  6,  -,  9, 13,  4,  7, 10,  -,  -,  5, 11,  5,  7,  8,  -,  -,  9,  0,  2, 11,  8,  -,  -,  6, 12,  3, 10
11,  5,  3,  0,  -,  8, 12,  2,  5,  6,  -,  -,  4,  7,  9, 13,  1,  -,  -,  1, 13,  6,  8,  6,  -,  -,  2, 10,  0,  4
 -,  8,  2,  -,  6,  0,  7, 12, 10,  -,  -, 10,  2,  1,  8, 11,  -,  -,  5,  3, 12, 10,  9,  -,  -,  5,  1,  1,  6,  7
 8,  4,  -,  8, 13, 10,  6,  1,  -,  -,  9,  8, 12, 12,  1,  -,  -,  5,  6, 11,  4,  7,  -,  -,  3, 10,  5,  0,  2,  -
13,  9,  -,  1,  5,  4,  2,  -,  9, 13, 13, 12, 10,  -,  -,  6,  3,  1,  1,  8,  -,  -, 10, 11,  4,  2,  7,  -,  -,  5
 6,  0,  9, 10, 12,  -,  -,  7, 12,  5,  1,  6,  -,  -,  6,  8,  9,  2,  8,  -,  -, 13,  5,  4,  0, 11,  -,  -,  1,  3
 -,  3, 13,  9,  -,  5,  0,  0,  2,  1,  -,  -,  7,  8, 12,  4,  5,  -,  -,  6,  6,  0,  1, 10,  -,  -,  8,  7, 11,  9
 3,  -,  4, 12,  7,  1, 11,  -,  -,  9,  2,  3,  1,  0,  -,  -,  2,  6,  9,  7,  5,  -,  -, 12, 12, 13, 10,  8,  -,  -
10,  -,  7,  4,  9,  7,  4,  -,  -, 12,  8,  1,  8,  3,  -,  -, 10,  0, 12,  2, 11,  -,  -,  3,  2,  6,  9,  5,  -,  -
 4,  7,  -,  2,  3, 12,  8,  -,  1, 11, 11,  7, 13,  -,  -,  5,  6, 10, 13,  4,  -,  -, 12,  5, 11,  4,  3,  -,  -,  0
 7,  -,  5,  3,  -,  3,  1, 11,  0,  3,  -,  -,  6, 10, 11,  9, 12,  -,  -, 10,  2,  4,  6,  7,  -,  -, 12,  6,  5, 13
 5, 11, 12,  -, 10,  2,  5,  6,  4,  -,  -,  4,  9,  6,  4, 10,  -,  -,  2,  5,  8,  9,  3,  -,  -,  7, 13,  3,  8, 11
12,  -, 10,  -,  8, 13, 10,  5,  6,  -,  -, 13,  3,  9,  3,  2,  -,  -,  7, 12,  1, 12,  0,  -,  -,  8, 11, 11,  9,  2
 2,  6, 11, 11, 11,  -,  -,  8, 13,  8, 12, 11,  -,  -, 10,  3, 13,  3, 10,  -,  -,  5,  7,  0,  8,  9,  -,  -,  4, 12
 -, 10,  8,  -,  4, 11,  3,  9, 11,  -,  -,  0,  0,  2, 13, 12,  -,  -, 11, 13,  9,  8,  4,  -,  -, 12,  4,  2,  7,  1
```

Every time the item 0 covers slot 0, the item 1 covers slot 1, as highlighted through asterisks in the schema.

As always, using an aptitude lower than 1, the engine is discouraged to let two items shift together.