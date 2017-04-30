By default, all shifters have the same aptitude to perform every shift. And, by default, global aptitude is equal to 1. Anyway, a special aptitude can be explicitly configured for certain shifts and certain shifters in certain days. This can happen when a shifter better (or worse) fits a certain shift.

For example, let's suppose that the first shifter has a good aptitude at performing night shift. So we would like to encourage computation to _preferably_ reserve night shift for her. This is the configuration.

```cs
var problem = ProblemBuilder.Configure()
  ...
  .AssigningAptitude(5).ToItem(0).ForSlots().From(10).To(13).Always()
  .Build();
```
A possible solution stemming from this configuration is the following.

```
Fitness: 0,766257524490356
Evaluated solutions: 289000
 12,  -, 12,  -, 11,  -, 11,  -, 13,  -,  2,  6,  2, 10,  -, 13,  -, 11,  -,  0,  2, 13,  -,  5,  6, 12,  -,  4,  7, 10
  4,  6, 11,  -,  3,  7,  1, 10,  -,  5,  1,  9, 11,  -,  8,  2,  4, 12,  -, 12,  -,  3, 10,  -,  2,  9, 13,  -, 11,  -
  1,  3,  5, 10,  -,  5, 13,  -,  4,  9,  7,  2, 12,  -,  -,  8,  9,  0,  3,  2,  -,  -, 12,  -,  0, 11,  -,  7,  1,  1
 13,  -,  8, 12,  -, 11,  -,  9,  5,  6, 10,  -,  9,  6,  7, 11,  -,  2,  8,  9,  5,  7,  -,  -,  1,  1,  6,  3,  4,  -
  2, 11,  -,  6,  1,  1,  9,  3,  -,  -, 13,  -,  1,  4, 13,  -,  7,  7,  5,  7, 12,  -,  -,  9, 13,  -,  1,  9, 12,  -
  5,  9,  6,  5, 10,  -,  -,  7,  7, 13,  -,  4,  0, 12,  -,  6,  1,  1, 11,  -,  8,  5,  1, 10,  -,  3,  8, 11,  -,  2
  3,  7,  9, 13,  -,  9,  7, 13,  -,  1,  4,  1,  6,  2,  -,  -,  5,  8, 13,  -,  0,  0, 11,  -,  8, 10,  -,  5, 13,  -
  8, 12,  -,  4,  0,  2, 10,  -,  6,  0, 11,  -,  5,  1,  5, 12,  -,  5,  4,  6, 11,  -, 13,  -,  3,  4, 12,  -, 10,  -
  6,  4,  4,  0, 13,  -,  -,  1, 12,  -,  9, 13,  -,  5,  2,  4,  2,  4,  -,  -,  7,  1,  8, 11,  -,  7,  5, 12,  -,  9
 10,  -,  0,  1,  7, 10,  -,  5,  1,  2,  -, 11,  -,  0, 12,  -,  0,  9,  7, 10,  -,  9,  4,  8,  7,  6,  -,  -,  8, 12
 11,  -, 13,  -,  2, 13,  -,  2,  8, 12,  -,  5, 10,  -,  9,  1,  3,  6, 10,  -,  -,  4,  0,  0, 11,  -,  2,  0,  5,  4
  -,  1, 10,  -,  6,  4,  5, 12,  -,  3,  0,  7,  7, 11,  -,  -,  8, 10,  -,  8,  3, 12,  -,  4,  9, 13,  -,  6,  0, 11
  9,  8,  1,  2,  5,  -,  -,  0,  3, 10,  -,  8,  4,  7,  1,  9,  -,  -, 12,  -,  9,  6,  7,  3,  4,  -,  -,  2,  3,  5
  7,  2,  3,  8,  9,  -,  -,  6,  2,  8, 12,  -,  3,  9,  0, 10,  -, 13,  -,  4,  6, 10,  -, 13,  -,  2,  4, 13,  -,  7
  -, 10,  -,  7,  4,  8,  6, 11,  -,  -,  6, 12,  -,  3,  4,  5, 13,  -,  2,  3,  4, 11,  -,  2,  5,  8, 10,  -,  9,  8
  0, 13,  -,  3, 12,  -,  2,  4, 10,  -,  3,  0,  8, 13,  -,  0, 11,  -,  0, 11,  -,  8,  6,  6, 12,  -,  9, 10,  -,  3
  -,  5,  2,  9,  8,  6,  -,  -, 11,  -,  8,  3, 13,  -,  3,  3, 10,  -,  1,  5, 13,  -,  9, 12,  -,  5,  7,  8,  2, 13
  -,  0,  7, 11,  -, 12,  -,  8,  0,  4,  5, 10,  -,  -,  6,  7, 12,  -,  9,  1,  1,  2,  2,  -,  -,  0,  3,  1,  6,  0
```

As you can see, the first shifter is highly polarized towards the night shifts, although night is not mandatory for her. In this case the engine tries to assign night shift while not compromising overall workshift score.

_Note: in case you want to strictly enforce a shift for one or more items, you have to resort to [slot closures](Slot-closures)._

In the same way, if you want to discourage the engine to assign a shift to a shifter you can assign her an aptitude between 0 and 1 (e.g. 0,2).

Aptitude can be easily assigned to a shift range, shifter range and day range as in the following example.

```cs
var problem = ProblemBuilder.Configure()
  ...
  .AssigningAptitude(0.2f)
    .ToItems().From(0).To(4)
    .ForSlots().From(10).To(13)
    .InDays().From(3).To(5)
  ...
```