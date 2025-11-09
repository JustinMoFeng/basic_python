## 作业题目与参考答案

### 1. 编写函数实现闰年的判断

题目：函数 `leapyear(year)` 返回 1 表示闰年，返回 0 表示平年。

判定规则：能被 400 整除，或能被 4 整除但不能被 100 整除。

```python
def leapyear(year: int) -> int:
    is_leap = (year % 400 == 0) or (year % 4 == 0 and year % 100 != 0)
    return 1 if is_leap else 0

# 示例
# print(leapyear(2000))  # 1
# print(leapyear(1900))  # 0
# print(leapyear(2024))  # 1
```

---

### 2. 编写函数统计输入字符串的单词个数（空格分隔）

题目：假设单词以空格分隔，统计单词数量。

```python
def count_words(line: str) -> int:
    # 去除首尾空白并按空白分割（多个空格也能正确处理）
    if not line or line.strip() == "":
        return 0
    return len(line.split())

# 示例
# print(count_words("hello world python"))  # 3
```

---

### 3. 编写函数 getMax() 与计算 s(n) = 1 + 2 + ... + n

题目A：`getMax()` 返回从键盘输入的任意个整数的最大值（一行输入，空格分隔）。

题目B：编写函数 `s(n)` 计算 1 到 n 的和。

```python
def getMax() -> int:
    # 一行输入任意多个整数，空格分隔，例如：10 3 -2 9 21
    raw = input("请输入一行整数（空格分隔）: ")
    numbers = list(map(int, raw.split()))
    return max(numbers)

def s(n: int) -> int:
    # 等差数列求和：n*(n+1)//2，更快更准确
    if n < 0:
        raise ValueError("n 应为非负整数")
    return n * (n + 1) // 2

# 示例（交互）
# m = getMax()
# print(m)
# print(s(100))
```

---

### 4. 根据输入的数字 n 打印等腰直角三角形（长宽均为 n）

示例（n=4）：

```
*
**
***
****
```

```python
def print_right_isosceles_triangle(n: int) -> None:
    if n <= 0:
        return
    for i in range(1, n + 1):
        print("*" * i)

# 示例
# print_right_isosceles_triangle(4)
```

---

### 5. 列表处理：偶数索引元素降序，奇数索引元素保持不变

题目：对输入列表 `ls`，将索引为偶数的元素提取出来做降序排序，随后放回原来的偶数索引位置；索引为奇数的元素原样保留（值与相对顺序都不改变）。

```python
from typing import List

def sort_even_index_desc(ls: List[int]) -> List[int]:
    # 拷贝，避免修改原列表
    result = ls[:]
    even_values = [result[i] for i in range(0, len(result), 2)]
    even_values.sort(reverse=True)
    # 回填到偶数索引位
    idx = 0
    for i in range(0, len(result), 2):
        result[i] = even_values[idx]
        idx += 1
    return result

# 示例
# ls = [321,112,325,321,30,2,5,6,456,789,83,239,2002,2024]
# print(sort_even_index_desc(ls))
```

---

### 6. 判断一个数组是否为对称数组（回文）

题目：若列表与其反转完全相同则为对称数组。示例 `[1,2,0,2,1]` 与 `[1,2,3,3,2,1]` 均为对称。

```python
from typing import Sequence, Any

def is_symmetric(arr: Sequence[Any]) -> bool:
    return list(arr) == list(arr)[::-1]

# 示例
# print(is_symmetric([1, 2, 0, 2, 1]))  # True
# print(is_symmetric([1, 2, 3, 3, 2, 1]))  # True
# print(is_symmetric([1, 2, 3]))  # False
```

---

### 附：简易交互菜单（可选）

将以上函数集中到一个脚本中，借助简单菜单便于逐题体验：

```python
def main():
    print("1) 闰年判断   2) 单词计数   3) getMax   4) 打印三角形   5) 偶数位降序   6) 对称判断")
    choice = input("选择功能: ").strip()

    if choice == "1":
        y = int(input("year: "))
        print(leapyear(y))
    elif choice == "2":
        line = input("请输入一句话: ")
        print(count_words(line))
    elif choice == "3":
        print(getMax())
    elif choice == "4":
        n = int(input("n: "))
        print_right_isosceles_triangle(n)
    elif choice == "5":
        raw = input("请输入整数列表，空格分隔: ")
        ls = list(map(int, raw.split()))
        print(sort_even_index_desc(ls))
    elif choice == "6":
        raw = input("请输入序列，空格分隔: ")
        ls = raw.split()
        print(is_symmetric(ls))
    else:
        print("无效选择")

# if __name__ == "__main__":
#     main()
```

