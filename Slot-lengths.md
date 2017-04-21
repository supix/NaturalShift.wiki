In the real world, employees don't work every day, as the [simple example](A-simple-example) would suggest. In order to configure a more realistic example, an employee must not cover any shift the day after having covered an overnight shift. This can be done exploiting another of the problem configuration parameters: **slot lengths**. Asking for an empty slot in the day n+1 every time we have an overnight shift in the day n *means that overnight shifts actually last 2 days*.

Then, the problem is so configured.

```C#
var problem = ProblemBuilder.Configure()
  .WithDays(30)
  .WithSlots(14)
  .WithItems(18)
  .AssigningLength(2).ToSlots().From(10).To(13)
  .Build();
```

Running such problem gives a solution such as the following.

```
Fitness: 0,986483931541443
Evaluated solutions: 173700
 13,  -,  0,  7,  4, 10,  -,  8, 10,  -,  6, 11,  -, 11,  -,  5,  3,  5,  4,  6,  8,  0, 12,  -,  3,  2,  1,  1, 10,  -
 12,  -, 10,  -,  6,  4,  5, 12,  -,  4,  1,  4,  8,  8,  9,  7, 10,  -,  7,  1, 11,  -,  3,  0,  2, 10,  -, 12,  -,  6
  7,  8,  4, 11,  -,  0,  3,  7,  3,  6,  9, 10,  -,  1,  1, 13,  -,  3,  2, 13,  -,  1, 10,  -, 12,  -,  8,  3,  0,  2
  -,  0,  8,  6, 13,  -, 11,  -,  7,  2,  2,  1,  3, 10,  -,  3,  6,  4,  6,  7,  5, 12,  -,  8,  4,  9, 11,  -,  5, 13
 11,  -, 13,  -,  3,  1, 10,  -,  5,  9,  0,  8, 10,  -,  7,  6,  1, 13,  -,  2, 12,  -,  4,  1, 11,  -,  9,  8,  3,  8
  4, 10,  -,  5,  9,  7, 12,  -,  9,  0,  3,  6,  5,  4, 11,  -,  2,  1,  1,  0, 13,  -,  8, 13,  -, 12,  -, 10,  -,  5
  -,  6,  2,  0, 11,  -,  0,  4,  1, 11,  -,  3, 12,  -,  0,  9,  7, 12,  -,  5,  6, 10,  -,  4,  9,  6, 13,  -,  9,  7
  -,  3,  1,  2,  0, 11,  -,  1,  8,  7, 12,  -,  6,  0,  6,  1,  9,  0, 13,  -,  4, 11,  -,  2,  5,  7, 12,  -,  8,  3
  6,  7, 11,  -,  8,  9,  1,  5,  0, 13,  -,  7, 13,  -,  2,  8,  8, 10,  -, 10,  -,  4,  9,  9,  6, 11,  -,  0,  4, 12
  0,  4,  7,  9,  1,  2,  8,  3, 11,  -, 10,  -,  4, 12,  -, 11,  -,  7, 10,  -,  7,  9,  5, 12,  -,  3,  3,  2,  6,  0
  1, 13,  -,  3,  2, 12,  -, 10,  -,  3,  4,  0,  7,  2,  5,  4, 11,  -,  0,  3,  9,  7,  2, 11,  -,  5,  6,  6, 13,  -
  -, 12,  -,  4,  7, 13,  -,  9, 12,  -,  5,  9,  2, 13,  -,  0,  0,  8, 11,  -,  2, 13,  -,  5,  1,  4,  7,  5,  1, 10
  3,  9,  5, 10,  -,  6,  7, 11,  -,  5, 13,  -,  0,  7, 12,  -,  4,  2,  9, 12,  -,  8,  6,  7, 13,  -,  2,  4, 11,  -
  8,  2, 12,  -, 10,  -,  2,  0,  4, 12,  -,  5,  1,  3,  3,  2,  5, 11,  -,  8,  3,  6, 13,  -, 10,  -,  0, 11,  -,  4
 10,  -,  6, 13,  -,  8,  6, 13,  -,  8,  7, 13,  -,  5,  8, 12,  -,  9, 12,  -,  1,  2,  1, 10,  -,  0,  4,  7,  2, 11
  5,  5,  9,  8, 12,  -,  9,  6,  2,  1, 11,  -, 11,  -, 13,  -, 12,  -,  3,  4, 10,  -,  7,  3,  0,  8,  5, 13,  -,  9
  9, 11,  -, 12,  -,  5, 13,  -,  6, 10,  -,  2,  9,  6,  4, 10,  -,  6,  8,  9,  0,  5, 11,  -,  7,  1, 10,  -,  7,  1
  2,  1,  3,  1,  5,  3,  4,  2, 13,  -,  8, 12,  -,  9, 10,  -, 13,  -,  5, 11,  -,  3,  0,  6,  8, 13,  -,  9, 12,  -
```

Every overnight shift is followed by an empty slot: the employee rests (and possibly sleeps) the day after having covered a night.

The slot length feature can be used in all the cases where a shift spans across more than 1 day.

The problem with this solution is that employees work everyday, seamlessly. The [next example](Employees-must-rest%3A-MaxConsecutiveWorkingDays) will solve this problem.