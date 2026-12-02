# 901. Online Stock Span

**Difficulty:** `Medium`  
**Topics:** `Stack` `Monotonic Stack`

Design an algorithm that collects daily price quotes for some stock and returns the span of that stock's price for the current day.

The span of the stock's price in one day is the maximum number of consecutive days (starting from that day and going backward) for which the stock price was less than or equal to the price of that day.

For example, if the prices of the stock in the last four days are `[7,2,1,2]` and the price of the stock today is 2, then the span of today is 4 because starting from today, the price of the stock was less than or equal to 2 for 4 consecutive days.
Also, if the prices of the stock in the last four days is `[7,34,1,2]` and the price of the stock today is `8`, then the span of today is `3` because starting from today, the price of the stock was less than or equal `8` for `3` consecutive days.

Implement the `StockSpanner` class:

`StockSpanner()` Initializes the object of the class.
`int next(int price)` Returns the span of the stock's price given that today's price is `price`.

## Explanation

Keep a stack of `(price, span)` pairs with prices decreasing from bottom to top. For each new price, start with `span = 1` and pop every pair whose price is `<=` today's, adding its span. Each popped block of days is also below today's price, so it never has to be checked again. Push `(price, span)` and return `span`.

Each price is pushed and popped at most once, so each call is O(1) amortized.

## Code

Time complexity: `O(1)`  
Space complexity: `O(n)`

```python
# Python 3
class StockSpanner:

    def __init__(self):
        self.stack = []

    def next(self, price: int) -> int:
        span = 1

        while self.stack and self.stack[-1][0] <= price:
            span += self.stack.pop()[1]

        self.stack.append((price, span))
        return span
```
