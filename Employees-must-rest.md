In the real world, employees don't work every day, as [the simple example](A-simple-example) would suggest. In order to configure a more realistic example, an employee must not cover any shift just after having covered an overnight shift. Moreover, in the following example employees do not work continuously, but we force a rest after reaching a maximum number of consecutive working days. For example we can force 2 mandatory rest days after reaching 5 consecutive working days. In this case we cannot aspire to cover the scheme using as many employees as the shifts: we need more employees. More precisely, introducing the above rest contraint, employee efficiency reduces from 1 to 5/7=0,714 (5 working days over 7 total days). Therefore, we need at least (14 / 5 * 7) = 19,6 (then 20) employees to give the algorithm a chance to perfectly fill the scheme. In this example we will use just 18 employees, thus tolerating the presence of empty slots. The problem is configured as follows.

```C#
var problem = ProblemBuilder.Configure()
  .WithDays(30)
  .WithSlots(14)
  .WithItems(18)
  .WithMaxConsecutiveWorkingDaysEqualTo(5)
  .RestAfterMaxWorkingDaysReached(2)
  .Build();
```

The solving environment configuration is exactly equal to the previous example.

The solution is something similar to the following.

```
Fitness: 0,953380227088928
Evaluated solutions: 90700
 10,  3,  6,  6,  3,  -,  -,  6, 12,  9,  8,  7,  -,  -,  7,  5,  0, 10,  3,  -,  -, 13,  2,  8, 13,  4,  -,  -, 12,  5
 12,  5,  -, 13,  4,  8,  3,  2,  -,  -,  3,  9, 11, 10,  -,  1,  2,  7,  8, 10,  -,  -,  5, 13, 12,  1,  0,  -,  -,  6
  0,  -, 11,  -, 10,  0, 12,  9, 13,  -,  -,  6,  6,  7,  5,  4,  -,  -,  0,  8,  8,  3, 12,  -,  -,  2,  9, 11,  7, 11
  1,  -,  4,  9,  5, 10, 11,  -,  -, 13,  1, 12,  9,  8,  -,  -, 12,  2, 13, 11,  5,  -,  -, 10,  3,  7,  6,  8,  -,  -
  5,  4, 12, 12,  9,  -,  -,  0,  5,  3,  6,  3,  -,  -,  6,  0,  9, 12,  7,  -,  -,  9,  1,  2, 11,  0,  -,  -,  2, 13
  9,  -, 13,  -, 12,  5,  8, 12,  1,  -,  -,  8,  1, 11,  0,  2,  -,  -,  9,  6, 10, 10,  3,  -,  -, 13,  2,  3,  4,  7
 11,  8,  -, 10, 13,  1,  9, 11,  -,  -,  9,  5,  7,  2,  1,  -,  -,  4, 11, 13, 12,  0,  -,  -,  4,  6,  8,  0,  3,  -
  6,  -,  2,  8,  1,  7,  5,  -,  -, 12, 12,  0,  3,  1,  -,  -, 13,  8, 10,  0, 11,  -,  -,  4,  9,  5, 10,  2,  -,  -
  -,  2,  7, 11,  -,  3,  2,  1,  6, 11,  -,  -,  2,  4,  8, 10, 10,  -,  -,  5,  0,  7,  4, 12,  -,  -,  5, 13, 11, 12
  8, 11,  -,  7,  2,  6,  0, 13,  -,  -,  7, 11, 10,  9,  4,  -,  -,  3,  1,  9, 13,  5,  -,  -,  1, 10,  4,  5,  0,  -
 13, 13,  -,  5,  7,  2, 13,  5,  -,  -,  0,  2,  4,  3, 10,  -,  -,  9, 12,  4,  6,  1,  -,  -,  8, 12,  3,  6,  1,  -
  -,  9,  9,  -,  6, 11,  7,  -,  7,  1,  2,  4,  -,  0, 13,  3,  5,  5,  -,  -,  2,  4,  8,  6,  5,  -,  -, 12,  8,  3
  7,  7,  5,  4,  0,  -,  -, 10,  3,  5, 13,  1,  -,  -,  2, 12,  6,  1,  6,  -,  -,  8, 10,  9,  6,  8,  -,  -,  9,  4
  2, 12,  1,  0, 11,  -,  -,  4, 11,  8, 10,  -,  5,  6,  3,  7,  8,  -,  -, 12,  4,  2,  7,  3,  -,  -, 11, 10,  5,  9
  -,  6, 10,  2,  -,  9, 10,  7,  0,  6,  -,  -,  8,  5,  9, 11,  4,  -,  -,  3,  1, 12, 13,  7,  -,  -, 12,  4, 13,  8
  3,  1,  8,  3,  -, 12,  1,  -,  4,  0,  5, 13, 12,  -,  -,  6,  7, 13,  4,  2,  -,  -,  9,  5,  7, 11, 13,  -,  -, 10
  4, 10,  0,  1,  -, 13,  6,  8,  9,  2,  -,  -, 13, 13, 12,  9,  3,  -,  -,  7,  3,  6, 11,  0,  -,  -,  1,  7, 10,  1
  -,  0,  3,  -,  8,  4,  4,  3, 10,  -,  -, 10,  0, 12, 11, 13,  -,  -,  5,  1,  7, 11,  6,  -,  -,  9,  7,  9,  6,  2
```
In this solution, not all slots are covered every single day, because of lack of enough employees. For example, the 9-th day 2 slots are empty: 2 and 8 (corresponding to a morning and an afternoon). Anyway, slots are fairly distributed among employees, as in [the previous example](A-simple-example).

All of the following examples will retain the policy on rest days introduced in this page.