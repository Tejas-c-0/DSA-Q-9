# Add Binary

## Problem
Given two binary strings `a` and `b`, return their sum as a binary string.

---

## Approach
- Traverse both strings from right to left
- Add digits along with carry
- Store result using (total % 2)
- Update carry using (total // 2)
- Continue until all digits and carry are processed

---

## Complexity
- Time: O(n)
- Space: O(n)

---

## Key Insight
Binary addition is similar to normal addition, but base is 2:
- write = total % 2
- carry = total // 2

---

## Example
Input: a = "101", b = "11"  
Output: "1000"

---

## Code
```python
def addBinary(a, b):
    i, j = len(a) - 1, len(b) - 1
    carry = 0
    result = ""

    while i >= 0 or j >= 0 or carry:
        total = carry

        if i >= 0:
            total += int(a[i])
            i -= 1

        if j >= 0:
            total += int(b[j])
            j -= 1

        result = str(total % 2) + result
        carry = total // 2

    return result
