# 238. Product of Array Except Self

[Problem](https://leetcode.com/problems/product-of-array-except-self/)

## Intuition
Division is not allowed, so we cannot divide the total product by `nums[i]` (that would also break on zeros).

The product of everything except `nums[i]` is
**(product of everything to its left) × (product of everything to its right)**.

## Approach
1. Use the output array `answer`. First fill `answer[i]` with the product of all elements to the left of `i`. `answer[0] = 1` because there is nothing on its left.
2. Walk from right to left with one variable `right`, the product of all elements to the right of `i`. Multiply `answer[i]` by `right`, then update `right *= nums[i]`.

Example: `[1, 2, 3, 4]`
- After pass 1: `[1, 1, 2, 6]` (left products)
- Pass 2 from the right: `right` goes 1 → 4 → 12 → 24 → 24, giving `[24, 12, 8, 6]`

If you prefer to see the idea before the optimisation, you can store the left and right products in two separate arrays `L` and `R` and return `L[i] * R[i]`. That is O(n) extra space; the version below reuses the output array to get to O(1).

## Complexity
- Time: O(n), two passes.
- Space: O(1) extra, the output array does not count.

## Code
```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        n = len(nums)
        answer = [1] * n

        # answer[i] = product of everything to the left of i
        for i in range(1, n):
            answer[i] = answer[i - 1] * nums[i - 1]

        # multiply by the product of everything to the right of i
        right = 1
        for i in range(n - 1, -1, -1):
            answer[i] *= right
            right *= nums[i]

        return answer
```
