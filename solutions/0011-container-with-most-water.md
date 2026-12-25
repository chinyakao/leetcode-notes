# 11. Container With Most Water

[Problem](https://leetcode.com/problems/container-with-most-water/)

## Intuition
The area between lines `i` and `j` is `(j - i) * min(height[i], height[j])`. The shorter line limits the height, so the taller line does not matter for that pair.

Brute force checks all pairs: O(n²), too slow for n = 10⁵.

## Approach
Start with the widest container (left = 0, right = n - 1), then repeat:
1. Compute the area and update the best answer.
2. Move the pointer at the **shorter** line one step inward.

**Why this does not miss the best answer:** suppose `height[left] < height[right]`. Any other container that keeps the left line and uses a closer right line has a smaller width, and its height is still capped by `height[left]`, so it cannot beat the area we just computed. So the left line is finished and can be dropped. If both lines are equal, moving either one is fine.

Example: `[1, 8, 6, 2, 5, 4, 8, 3, 7]`
- (1, 7): area 8, left is shorter, move left.
- (8, 7): area 7 × 7 = **49**, right is shorter, move right.
- The remaining areas (18, 40, ...) are all below 49, so the answer is 49.

## Complexity
- Time: O(n), each pointer moves at most n times in total.
- Space: O(1).

## Code
```python
class Solution:
    def maxArea(self, height: List[int]) -> int:
        left, right = 0, len(height) - 1
        best = 0

        while left < right:
            width = right - left
            best = max(best, width * min(height[left], height[right]))
            # Only the shorter line limits the area, so only moving it can help
            if height[left] < height[right]:
                left += 1
            else:
                right -= 1

        return best
```
