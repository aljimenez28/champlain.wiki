# Midterm Review - Python Fundamentals

This GitHub Wiki is a complete breakdown of each part of the midterm exam. For each part, you will find:
- The **original prompt**
- The **final working solution**
- A note on **how it connects to what you learned**
- A **super simple explanation** of why it works

---

## Part 1: `calculate_discounted_price`

**Original Prompt:**
```python
"""
Write a function named exactly "calculate_discounted_price" which receives 2 parameters: price(float)
and discount(float) in percentage, and returns the final price after applying the discount.
"""
def calculate_discounted_price(price, discount):
    # code here
    pass
```

**Final Working Code:**
```python
def calculate_discounted_price(price, discount):
    return price - (price * discount / 100)
```

**What You Learned:**
- Python functions and return values
- Math operations: `*`, `/`, `-`

**Why It Works (Simple):**
If something is 20% off, you multiply by 20% and subtract it. That’s what the code does.

---

## Part 2: `divide_and_remainder`

**Original Prompt:**
```python
def divide_and_remainder(num, b):
    # code here
    pass
```

**Final Working Code:**
```python
def divide_and_remainder(num, b):
    return (num // b, num % b)
```

**What You Learned:**
- Integer division (`//`) and modulus (`%`)
- Returning tuples

**Why It Works (Simple):**
`//` gives how many times it fits. `%` gives what’s left. Together, they’re like a division calculator.

---

## Part 3: `lucas`

**Original Prompt:**
```python
def lucas(n):
    # code here
    pass
```

**Final Working Code:**
```python
def lucas(n):
    a = 2
    b = 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

**What You Learned:**
- Loops and variables
- Lucas is like Fibonacci but starts with 2, 1

**Why It Works (Simple):**
Each number is made by adding the two before it. The loop just keeps doing that.

---

## Part 4: `last2`

**Original Prompt:**
```python
def last2(lst):
    # code here
    pass
```

**Final Working Code:**
```python
def last2(lst):
    if len(lst) < 2:
        return None
    return lst[-2]
```

**What You Learned:**
- Lists and indexing
- Conditional statements

**Why It Works (Simple):**
`-2` means “second from the end.” We check the list isn’t too short first.

---

## Part 5: `median`

**Original Prompt:**
```python
def median(numbers):
    # code here
    pass
```

**Final Working Code:**
```python
def median(numbers):
    nums = sorted(numbers)
    n = len(nums)
    mid = n // 2
    if n % 2 == 1:
        return nums[mid]
    else:
        return (nums[mid - 1] + nums[mid]) / 2
```

**What You Learned:**
- Sorting, indexing
- Even vs odd number of items

**Why It Works (Simple):**
The median is the middle number. If there's two in the middle, average them.

---

## Part 6: `manage_playlist`

**Original Prompt:**
```python
def manage_playlist(playlist, new_song, search_song):
    # code here
    pass
```

**Final Working Code:**
```python
def manage_playlist(playlist, new_song, search_song):
    playlist.append(new_song)
    if search_song in playlist:
        return playlist.index(search_song)
    else:
        return None
```

**What You Learned:**
- Modifying lists with `.append()`
- Checking membership and index

**Why It Works (Simple):**
We add a new song and then look for another song. If it’s there, show its spot.

---

## Part 7: `split_full_name`

**Original Prompt:**
```python
def split_full_name(full_name):
    # code here
    pass
```

**Final Working Code:**
```python
def split_full_name(full_name):
    parts = full_name.split()
    if len(parts) == 1:
        return (parts[0], '')
    return (parts[-1], parts[0])
```

**What You Learned:**
- Strings and `.split()`
- Returning tuples

**Why It Works (Simple):**
It breaks the name into words. First is the first name. Last is the last name.

---

## Part 8: `countdown`

**Original Prompt:**
```python
def countdown(n):
    # code here
    pass
```

**Final Working Code:**
```python
def countdown(n):
    if n < 0:
        return []
    return list(range(n, -1, -1))
```

**What You Learned:**
- `range()` and lists
- Using steps to count backward

**Why It Works (Simple):**
`range(n, -1, -1)` counts down from `n` to `0`. We just turn that into a list.

---

## Part 9: `above_main_diagonal`

**Original Prompt:**
```python
def above_main_diagonal(matrix):
    # code here
    pass
```

**Final Working Code:**
```python
def above_main_diagonal(matrix):
    total = 0
    for i in range(len(matrix)):
        for j in range(len(matrix[i])):
            if i < j:
                total += matrix[i][j]
    return total
```

**What You Learned:**
- Nested loops and 2D lists
- Matrix indexing

**Why It Works (Simple):**
Above the diagonal means row index is less than column index. That’s what we check.

---

## Part 10: `spiral_matrix` (Bonus)

**Original Prompt:**
```python
def spiral_matrix(n):
    # create an empty n x n matrix filled with zeros
    matrix = [[0 for i in range(n)] for j in range(n)]
    # code here
    pass
```

**Final Working Code:**
```python
def spiral_matrix(n):
    matrix = [[0 for i in range(n)] for j in range(n)]
    left = 0
    right = n - 1
    top = 0
    bottom = n - 1
    num = 1

    while left <= right and top <= bottom:
        for i in range(left, right + 1):
            matrix[top][i] = num
            num += 1
        top += 1

        for i in range(top, bottom + 1):
            matrix[i][right] = num
            num += 1
        right -= 1

        for i in range(right, left - 1, -1):
            matrix[bottom][i] = num
            num += 1
        bottom -= 1

        for i in range(bottom, top - 1, -1):
            matrix[i][left] = num
            num += 1
        left += 1

    return matrix
```

**What You Learned:**
- Nested loops, 2D lists
- Loop patterns for spirals

**Why It Works (Simple):**
We fill the matrix in layers — top row, right column, bottom row, left column — moving inward.

---

Let this wiki be your cheat sheet and guide. If you understand these ten parts, you're golden. 🎯
