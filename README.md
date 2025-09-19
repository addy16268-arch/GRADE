# GRADE
# Python Grading System

This is a simple Python program that assigns a grade based on the marks provided.

## Code

```python
def grade(marks):
    if marks >= 90:
        print("A")
    elif marks >= 80:
        print("B")
    elif marks >= 70:
        print("C")
    else:
        print("D")

grade(78)
```

## Explanation
- If `marks >= 90`, the program prints **"A"**.
- If `80 <= marks < 90`, the program prints **"B"**.
- If `70 <= marks < 80`, the program prints **"C"**.
- Otherwise, it prints **"D"**.

## Example Output
For input:
```python
grade(78)
```

The output will be:
```
C
```

## How to Run
1. Save the code in a file, e.g., `grading.py`.
2. Open a terminal and run:
   ```bash
   python grading.py
   ```
3. You will see the grade printed based on the marks you input.

