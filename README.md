# Two Sum - Java

##  Problem Description

Given an integer array `nums` and an integer `target`, find two different elements in the array whose sum is equal to the target.

Return the **indices** of those two elements.

### Example

**Input:**

```text
nums = [2, 7, 11, 15]
target = 9
```

**Output:**

```text
[0, 1]
```

**Explanation:**

`nums[0] + nums[1] = 2 + 7 = 9`

Therefore, the answer is `[0, 1]`.

---

##  Programming Language

* Java

##  File Name

`TwoSum.java`

---

## 🔹 Algorithm

1. Start with the first element of the array using index `i`.
2. Use a second loop with index `j`, starting from `i + 1`.
3. Add `nums[i]` and `nums[j]`.
4. Check whether their sum is equal to the `target`.
5. If the sum equals the target, return the indices `i` and `j`.
6. Continue checking all possible pairs if the sum is not equal to the target.
7. If no pair is found, return an empty array.

---

## 🔹 Step-by-Step Example

Given:

```text
nums = [2, 7, 11, 15]
target = 9
```

### Iteration 1

```text
i = 0
j = 1

nums[0] + nums[1]
2 + 7 = 9
```

The sum is equal to the target.

Therefore:

```text
Output = [0, 1]
```

---

##  Time Complexity

The program uses two nested `for` loops.

```text
Time Complexity: O(n²)
```

## 💾 Space Complexity

The program uses constant extra space apart from the returned result.

```text
Space Complexity: O(1)
```
##  Sample Input

```text
nums = [2, 7, 11, 15]
target = 9
```

##  Sample Output

```text
[0, 1]
```

> Note: The given code is written in the `Solution` format commonly used by LeetCode. On LeetCode, you can submit the `Solution` class directly. For running it independently in Java, you would need to add a `main()` method.

---

##  Concepts Used

* Java Arrays
* `for` loops
* Nested loops
* Conditional statements
* Returning arrays
* Brute-force approach

---

## Author

K.Anu Ananda

##  Purpose

This project is a simple implementation of the **Two Sum** problem using Java and the brute-force approach. It is useful for practicing arrays, loops, conditions, and basic problem-solving.
