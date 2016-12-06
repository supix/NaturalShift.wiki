This page describes the simplest possible case. Let's take a typical workshift by dividing a day into three eight-hour shifts, to cover the 24 hours. Each day, there are 5 morning shifts, 5 afternoon shifts, 4 overnight shifts: there is a total of 14 shifts to be arranged each day. The scheme is 30 days long. This setting is shown in the picture.



In this example 14 employees concur to fill the scheme, exactly as many employees as the shifts. In this simple example, employees have not rest. This problem can be fluently configured as follows.

```C#
var problem = ProblemBuilder.Configure()
  .WithDays(30)
  .WithSlots(14)
  .WithItems(14)
  .Build();
```
As you can see, shifts are called _slots_ and employees are calld _items_.

Once the problem is configured, a solving environment has to be set up. The solving environment mainly configures the genetic algoritm properties and the computation duration. The following configuration is quite general and can be used almost always. You have not to know anything about genetic algoritms to use this library.

```C#
var solvingEnvironment = SolvingEnvironmentBuilder.Configure()
  .ForProblem(problem)
  .WithPopulationSize(100)
  .RenewingPopulationAfterSameFitnessEpochs(10)
  .StoppingComputationAfter(1).Minutes
  .Build();
```

This code configures a computation lasting 1 minute. The best solution found within this time is returned. By default, multi threading is used, since genetic algoritms are highly parallelizable, thus best exploiting your computation resources.

Finally, the following line of code starts computation.

```C#
var solution = solvingEnvironment.Solve();
```

The returned solution can be printed on console with `Console.WriteLine()` system call.

```C#
Console.WriteLine(solution);
```

The printed solution appears similar to this.

```
Fitness: 0,750299572944641
Evaluated solutions: 8600
 12,  -,  0, 13,  -,  1,  2,  1, 11,  -,  1,  2,  0, 12,  -,  3,  4,  2,  1,  2,  -,  -,  3,  1,  2, 12,  -,  4,  3,  1
  2, 11,  -,  5, 13,  -,  9,  8,  7,  5, 11,  -,  -,  9,  8,  0, 11,  -,  4,  3, 13,  -, 11,  -,  9,  3,  1,  1,  4,  -
 10,  -,  1,  2,  8,  7, 13,  -,  -, 13,  -, 12,  -,  3, 10,  -,  1,  5,  6,  7,  6,  -,  -,  0,  5,  8,  5, 11,  -,  -
  1,  3,  9, 12,  -,  0, 11,  -,  1,  6,  6,  9, 12,  -,  -,  1,  6,  8,  5,  5,  -,  -,  7, 10,  -,  6,  7,  8, 10,  -
  4,  5,  5, 11,  -,  3,  3,  3, 13,  -,  2,  1,  5, 13,  -,  4, 10,  -,  2,  6, 10,  -,  4,  3, 11,  -, 11,  -,  8,  3
  -,  0,  3,  7,  3,  4,  -,  -,  5,  7, 13,  -,  4,  4, 13,  -,  3, 11,  -,  4,  3, 13,  -,  7, 13,  -,  4,  9,  9, 12
  8, 12,  -,  0,  7,  6,  6, 13,  -,  -,  3,  6,  9,  1,  1,  -,  -,  6, 11,  -, 11,  -,  1,  5, 10,  -,  0,  2, 12,  -
  -,  1,  4,  3,  6, 10,  -,  -,  4, 11,  -, 13,  -,  2,  3, 10,  -,  7,  8,  8,  9, 10,  -,  -,  4,  5,  8, 12,  -, 13
  0, 10,  -,  4,  9, 13,  -, 11,  -,  0,  7,  5,  2,  -,  4,  5, 13,  -,  0,  1, 12,  -,  0,  8,  1,  0, 13,  -,  -, 11
  3, 13,  -,  1, 10,  -,  7,  7, 10,  -,  0,  3,  7,  6, 11,  -,  -, 13,  -, 11,  -,  7,  5,  9, 12,  -,  9,  3,  1,  7
  -,  7,  6,  9,  0,  5,  -,  -,  0,  8, 12,  -,  8, 11,  -,  7, 12,  -,  9, 12,  -,  0,  6, 12,  -,  1,  3,  0,  2,  5
  6,  2, 12,  -,  1,  9, 12,  -,  9,  9,  5, 10,  -,  8,  5,  6,  0, 12,  -,  -,  7,  6,  8, 13,  -,  2, 12,  -,  5,  8
  9,  6, 10,  -, 11,  -,  4,  9,  6, 10,  -,  0,  1,  5, 12,  -,  5,  9, 13,  -,  8,  5, 12,  -,  3,  7,  6, 13,  -,  4
  5,  9, 13,  -,  2,  8,  5, 10,  -,  4,  8,  7,  6,  7,  -,  -,  7,  1, 10,  -,  5, 11,  -,  6,  6, 10,  -, 10,  -,  0
 11,  -,  2, 10,  -,  2,  8,  5, 12,  -,  9, 11,  -, 10,  -, 11,  -,  0,  3,  0,  4,  4,  -,  -,  8,  9, 10,  -,  0,  2
  -,  4, 11,  -,  4, 12,  -, 12,  -,  1, 10,  -,  3,  0,  7, 12,  -,  3, 12,  -,  1,  1,  2,  2,  7,  -,  -,  5,  6, 10
  7,  8,  8,  6, 12,  -,  -,  0,  8, 12,  -,  8, 11,  -,  6, 13,  -,  4,  7, 10,  -,  9,  9, 11,  -,  4,  2,  6, 11,  -
 13,  -,  7,  8,  5, 11,  -,  2,  3,  3,  4,  4,  -,  -,  9,  8,  9, 10,  -, 13,  -,  2, 10,  -,  0, 11,  -,  7, 13,  -
```

Each row (row) in the printed solution refers to an employee. Each column (col) refers to a day. The value in the intersection (row, col) is a number representing the shift performed by the row-th employee in the col-th day. Shifts are numbered from 0 to 14. Numbers from 0 to 4 are the 5 mornings. Numbers from 5 to 9 are the 5 afternoons. Numbers from 10 to 13 are the 4 nights. In this example, the first employee performs the 12-th shift on the first day, which corresponds to one of the four nights. Translating numbers in the shift name, we have the following workshift matrix.