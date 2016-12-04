As an example, let's take a typical workshift by dividing a day into three eight-hour shifts, to cover the 24 hours. Each day, there are 5 morning shifts, 5 afternoon shifts, 4 overnight shifts: there is a total of 14 shifts to be arranged each day. The scheme is 30 days long. This setting is shown in the picture.



18 employees concur to fill the scheme. Let's suppose that employees cannot work longer than 5 consecutive days. Whenever an employee performs five consecutive working days, she must rest 2 days.

The above configuration is represented by the code below.

```C#
            var problem = ProblemBuilder.Configure()
                .WithDays(30)
                .WithSlots(14)
                .WithItems(18)
                .WithMaxConsecutiveWorkingDaysEqualTo(5)
                .RestAfterMaxWorkingDaysReached(2)
                .Build();
```
The computation searches for an optimal workshift scheme which respects the above constraints.

