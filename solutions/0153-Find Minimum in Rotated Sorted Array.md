
### Find Minimum in Rotated Sorted Array

Suppose an array of length `n` sorted in ascending order is rotated between `1` and `n` times. For example, the array `nums = [0,1,2,4,5,6,7]` might become:
* `[4,5,6,7,0,1,2]` if it was rotated `4` times.
* `[0,1,2,4,5,6,7]` if it was rotated `7` times.

Notice that rotating an array `[a[0], a[1], a[2], ..., a[n-1]]` 1 time results in the array `[a[n-1], a[0], a[1], a[2], ..., a[n-2]]`.

Given the sorted rotated array `nums` of unique elements, return the minimum element of this array.

You must write an algorithm that runs in `O(log n)` time.

__Example 1:__
```
Input: nums = [3,4,5,1,2]
Output: 1
Explanation: The original array was [1,2,3,4,5] rotated 3 times.
```
__Example 2:__
```
Input: nums = [4,5,6,7,0,1,2]
Output: 0
Explanation: The original array was [0,1,2,4,5,6,7] and it was rotated 4 times.
```
__Example 3:__
```
Input: nums = [11,13,15,17]
Output: 11
Explanation: The original array was [11,13,15,17] and it was rotated 4 times.
```

__Constraints:__
* `n == nums.length`
* `1 <= n <= 5000`
* `-5000 <= nums[i] <= 5000`
* All the integers of `nums` are unique.
* `nums` is sorted and rotated between `1` and `n` times.

### Solution
__O(nums) Time - Brute-Force:__
```Swift
class Solution {
    func findMin(_ nums: [Int]) -> Int {
        return nums.reduce(Int.max) { min($1, $0) }
    }
}
```
__O(log(nums)) Time - Binary Search:__
```Swift
class Solution {
    func findMin(_ nums: [Int]) -> Int {
        var start: Int = 0, end: Int = nums.count - 1
        while start + 1 < end {
            let mid: Int = start + (end - start) / 2
            if nums[end] > nums[start] {
                if nums[mid] > nums[start] {
                    end = mid
                } else {
                    start = mid
                }
            } else {
                if nums[mid] > nums[start] {
                    start = mid
                } else {
                    end = mid
                }
            }
        }
        return min(nums[start], nums[end])
    }
}
```