# 853. Car Fleet

**Difficulty:** `Medium`  
**Topics:** `Array` `Stack` `Sorting` `Monotonic Stack`

There are `n` cars at given miles away from the starting mile 0, traveling to reach the mile `target`.

You are given two integer arrays `position` and `speed`, both of length `n`, where `position[i]` is the starting mile of the `ith` car and `speed[i]` is the speed of the `ith` car in miles per hour.

A car cannot pass another car, but it can catch up and then travel next to it at the speed of the slower car.

A car fleet is a single car or a group of cars driving next to each other. The speed of the car fleet is the minimum speed of any car in the fleet.

If a car catches up to a car fleet at the mile `target`, it will still be considered as part of the car fleet.

Return the number of car fleets that will arrive at the destination.

## Explanation

A car can only be slowed down by a car ahead of it. So sort the cars by position, closest to the target first, and compute each car's arrival time: `(target - pos) / spd`.

Keep a stack of fleet arrival times. If a car arrives later than the fleet ahead (`arrival > fleet[-1]`), it can't catch up and forms a new fleet, so push its time. Otherwise it joins the fleet ahead. The stack size is the number of fleets.

## Code

Time complexity: `O(n*logn)`  
Space complexity: `O(n)`

```python
class Solution:
    def carFleet(self, target: int, position: list[int], speed: list[int]) -> int:
        cars = sorted(zip(position, speed), reverse=True)
        fleet = []

        for pos, spd in cars:
            arrival = (target - pos) / spd

            if not fleet:
                fleet.append(arrival)
                continue

            if arrival > fleet[-1]:
                fleet.append(arrival)

        return len(fleet)
```
