# 121. Best Time to Buy and Sell Stock

**Difficulty:** `Easy`  
**Topics:** `Array` `Dynamic Programming`

You are given an array `prices` where `prices[i]` is the price of a given stock on the `ith` day.

You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.

Return _the maximum profit you can achieve from this transaction_. If you cannot achieve any profit, return `0`.

## Explanation

Use two pointers: `left` is the day we buy and `right` is the day we sell. `left` always points to the lowest price seen so far.

For each day `right`, check the profit of selling today (`prices[right] - prices[left]`) and keep the best one.

If today's price is lower than the price at `left`, move `left` to `right`, because any later sale makes more profit from this cheaper buy day.

`bestProfit` starts at `0`, so if no sale makes money, we return `0`.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        bestProfit = 0
        left = 0

        for right in range(len(prices)):
            bestProfit = max(bestProfit, prices[right] - prices[left])

            if prices[right] < prices[left]:
                left = right

        return bestProfit
```
