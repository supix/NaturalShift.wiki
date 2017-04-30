This page describes a typical 24x7 workshift where a day is divided into three 8-hour shifts, to cover the 24 hours: morning shift from 7am to 3pm, afternoon shift from 3pm to 11pm, and overnight shift from 11pm to 7am. Let's suppose that each day there are 5 morning shifts, 5 afternoon shifts, 4 overnight shifts. Thus, there is a total of 14 shifts to be arranged each day. The scheme is 30 days long. This setting is shown in the picture.

![Sample shift scheme](https://github.com/supix/NaturalShift/blob/master/docs/images/554Workshift.png)

In this first example 14 employees concur to fill the scheme: exactly as many employees as the shifts. Employees never rest. This is quite unrealistic, but we will add complexity later on.

The described problem can be fluently configured as follows.

```cs
var problem = ProblemBuilder.Configure()
  .WithDays(30)
  .WithSlots(14)
  .WithItems(14)
  .Build();
```
As you can see, each of the shifts is called _slot_ and employees are called _items_.

Once the problem is configured, a solving environment has to be set up. The solving environment mainly configures the genetic algorithm properties and the computation duration. The following configuration is quite general and can be used almost always. You have not to know anything about genetic algorithms to use this library.

```cs
var solvingEnvironment = SolvingEnvironmentBuilder.Configure()
  .ForProblem(problem)
  .WithPopulationSize(100)
  .RenewingPopulationAfterSameFitnessEpochs(10)
  .StoppingComputationAfter(60).Seconds
  .Build();
```

This code configures a computation lasting 60 seconds. The best solution found within this time is returned. By default, multi threading is used, since genetic algorithms are highly parallelizable, thus best exploiting available computation resources.

Finally, the following line of code starts computation.

```cs
var solution = solvingEnvironment.Solve();
```

The returned solution can be printed on console with

```cs
Console.WriteLine(solution);
```

The printed solution appears similar to this.

```
Fitness: 0,990794956684113
Evaluated solutions: 93400
  1,  6,  1,  9,  7,  2,  6,  8, 10,  3,  2, 10,  9, 11,  5,  5, 13,  9,  4,  5,  3, 11, 13,  7,  0,  0, 12,  6,  4,  8
  5,  0, 10,  1,  2,  6,  8,  1,  9, 13,  6,  7,  3,  4, 13, 11,  2, 11,  0, 13,  9,  3,  9, 10,  4, 12,  8,  8,  7, 12
  4,  3, 11,  7,  1, 13,  7,  5,  8,  4, 12,  5,  1,  3,  0,  9, 10,  5, 10, 10,  6,  8,  6,  0, 13,  9,  2,  7,  9,  2
  2, 10, 13,  6,  9,  8,  3, 13, 11, 11,  9,  0,  8,  7,  1, 10,  1,  4,  2, 12,  8, 13,  7,  5,  3,  4,  0,  5,  3,  6
  7,  7,  0, 13,  5,  0,  1,  2,  1, 12,  8,  8,  4, 12,  3,  6, 11,  7, 13,  3, 12,  2,  0,  8, 11, 13, 11,  9, 10,  9
  0,  1,  2,  0,  6,  1,  9, 11, 12, 10, 10, 13, 11,  5,  4,  0,  8, 13,  9,  6,  7,  6,  8,  3,  7,  2,  7, 12,  2,  3
 11, 13,  6, 11, 12,  7,  4,  6,  0,  7,  0,  2, 12, 13,  9,  8,  3,  3,  1,  8,  4, 12,  2,  9,  5, 10,  1,  3,  5,  7
  8, 11, 12, 10,  3,  9, 12,  9,  4,  6,  5,  1, 13,  6, 12,  2,  4, 12,  5,  1,  2,  5, 10,  2,  8,  7,  3, 10,  0, 11
 10, 12,  8,  2,  0, 12, 11,  0,  3,  1, 11,  6,  7,  9,  2,  1,  7,  6,  8, 11,  5,  9,  3,  1, 10,  5,  4,  4, 13, 10
  6,  8,  5,  3, 13,  4,  2,  7,  7,  2,  1, 11,  2,  1,  6, 13,  5, 10, 12,  9, 11,  0, 12, 12,  6,  8, 10,  0, 11,  4
  9,  4,  4,  5,  8,  3,  5, 10, 13,  8,  7,  9,  6,  2,  7,  4,  0,  0,  3,  2, 10,  7,  1, 11, 12, 11,  5,  1,  6, 13
 13,  9,  3, 12,  4, 10, 13,  3,  6,  5,  4,  4,  0,  8, 11, 12,  6,  8,  7,  4,  0,  1, 11,  6,  2,  1,  9,  2, 12,  1
  3,  2,  9,  8, 11,  5, 10,  4,  5,  0,  3, 12, 10,  0, 10,  3, 12,  1,  6,  7,  1,  4,  4, 13,  9,  6, 13, 11,  8,  5
 12,  5,  7,  4, 10, 11,  0, 12,  2,  9, 13,  3,  5, 10,  8,  7,  9,  2, 11,  0, 13, 10,  5,  4,  1,  3,  6, 13,  1,  0
```

Each row (say r) in the printed solution refers to an employee. Each column (say c) refers to a day. The value in the intersection (r, c) is a number representing the shift performed by the r-th employee in the c-th day. Shifts are numbered from 0 to 14. Numbers from 0 to 4 are the 5 mornings. Numbers from 5 to 9 are the 5 afternoons. Numbers from 10 to 13 are the 4 nights. For example, the first employee performs the shift with index 1 on the first day, which corresponds to one of the five mornings. Translating numbers in the shift name (which is done outside of the library), we have the following workshift matrix.

![Sample computed scheme](https://github.com/supix/NaturalShift/blob/devel/docs/images/SampleSimpleWorkshift.png)

It's worth noting that the scheme is quite fair: each employee has a balanced shift load and shifts are fairly distributed among all employees. Moreover, the scheme is fully filled: there are no empty shifts. Such a solution is better evaluated than other computed solutions having some sort of polarization on shifts.

Finally, we can note that shifts are represented just through their indexes. The algorithm remains agnostic with respect to the eight-hour schedule. In other words, shifts might be whatever slot to be filled independently of the 24 hours coverage and the schedule of every single shift.

As said before, this solution is unrealistic: employees never rest. Furthermore, even after having covered an overnight shift, an employee keeps on working the day after, whereas she should rest. For example, the first employee covers the slot 10 (overnight) in the 9-th day, and the slot 3 (morning) in the 10-th day; so she would work without any break.

In the [next examples](Slot-lengths) we will add complexity to solve these issues.