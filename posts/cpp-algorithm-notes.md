## 题目描述

**时间限制** 1000 ms　**内存限制** 64 MB

某网站记录了一段时间的访问日志。每条记录包含一个 IP 地址和一个成功标志，`1` 表示成功，`0` 表示失败。统计每个 IP 的成功次数和失败次数，按以下顺序输出。

1. 成功次数降序。
2. 成功次数相同，按失败次数降序。
3. 两项次数都相同，按 IP 的字符串字典序升序。例如 `"10.0.0.1" < "192.168.0.1" < "8.8.8.8"`。

## 输入输出

**输入** 第一行是记录数 `n`。接下来 `n` 行，每行是一个点分十进制 IP 地址和一个 `0` 或 `1`，用一个空格分隔。

**输出** 每个 IP 输出一行，按顺序写出 IP、成功次数和失败次数，字段之间用一个空格分隔。

## 样例

**输入**

```text
7
192.168.0.1 1
10.0.0.1 0
192.168.0.1 0
8.8.8.8 1
10.0.0.1 1
8.8.8.8 0
8.8.4.4 1
```

**输出**

```text
10.0.0.1 1 1
192.168.0.1 1 1
8.8.8.8 1 1
8.8.4.4 1 0
```

前三个 IP 的成功和失败次数都是 `1 1`，按字符串字典序排列。`8.8.4.4` 的成功次数也为 `1`，失败次数为 `0`，所以排在最后。

## C++17 知识点

### 结构体的聚合初始化

**口诀** 花括号里的值，按成员声明顺序一个个填。

```cpp
struct item {
    std::string ip;
    int success;
    int fail;
};

item entry{ip, 0, 0};
```

第一次遇到某个 IP 时，填入 IP，把两个计数都设为 `0`。

### 遍历 map

**口诀** `first` 是键，`second` 是值，遍历用 `const auto&` 省复制。

```cpp
std::vector<item> items;
for (const auto& kv : m) {
    items.push_back(kv.second);
}
```

`std::map` 和 `std::unordered_map` 都能这样遍历。本题把每个 IP 对应的统计结果复制到 `vector` 里排序。

### 用 lambda 排序

**口诀** 返回 `true`，`a` 就排在 `b` 前。大值在前用 `a > b`，是降序。小值在前用 `a < b`，是升序。当前项打平，再比下一项。

```cpp
std::sort(items.begin(), items.end(), [](const item& a, const item& b) -> bool {
    if (a.success != b.success) {
        return a.success > b.success;
    }
    if (a.fail != b.fail) {
        return a.fail > b.fail;
    }
    return a.ip < b.ip;
});
```

`[]` 是空捕获，`const item&` 让比较器直接读取元素，`-> bool` 显式声明返回类型。所有字段相等时返回 `false`。

## 完整代码

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <unordered_map>
#include <vector>

struct item {
    std::string ip;
    int success;
    int fail;
};

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    int n;
    std::cin >> n;

    std::unordered_map<std::string, item> m;
    for (int i = 0; i < n; ++i) {
        std::string ip;
        int success_flag;
        std::cin >> ip >> success_flag;

        if (m.count(ip) == 0) {
            m[ip] = item{ip, 0, 0};
        }

        item& entry = m[ip];
        if (success_flag == 1) {
            ++entry.success;
        } else {
            ++entry.fail;
        }
    }

    std::vector<item> items;
    for (const auto& kv : m) {
        items.push_back(kv.second);
    }

    std::sort(items.begin(), items.end(), [](const item& a, const item& b) -> bool {
        if (a.success != b.success) {
            return a.success > b.success;
        }
        if (a.fail != b.fail) {
            return a.fail > b.fail;
        }
        return a.ip < b.ip;
    });

    for (const auto& entry : items) {
        std::cout << entry.ip << ' ' << entry.success << ' ' << entry.fail << '\n';
    }
}
```

设共有 `k` 个不同的 IP。用哈希表统计的平均时间为 `O(n)`，对统计结果排序的时间为 `O(k log k)`，额外空间为 `O(k)`。

## 2887 能被 3、5、7 整除的数

输入包含多组数据，每组一个整数。对每个整数输出一行，按从小到大的顺序列出能整除它的 `3`、`5`、`7`，相邻数字用一个空格分隔。三个数都不能整除它时，输出小写字母 `n`。

**样例输入**

```text
0 5 15 105
```

**样例输出**

```text
3 5 7
5
3 5
3 5 7
```

### 用 `while (cin >> n)` 读取多组输入

**口诀** 读到一个就处理一个，读不出下一个就停。

```cpp
int n;
while (std::cin >> n) {
    // 处理刚读到的 n
}
```

每次判断循环条件时，`std::cin >> n` 都会尝试读取下一个整数。读取成功才进入循环体，遇到文件末尾或读取失败就退出。读取整数时会跳过空格、换行和制表符，所以样例的四个整数写在同一行或分成四行，结果都一样。

### 判断整除与拼接输出

依次用三个独立的 `if` 检查余数。比如 `15` 能同时被 `3` 和 `5` 整除，两项都要输出。`0` 对这三个数取余都是 `0`，所以要输出 `3 5 7`。

每组输入都从空字符串 `s` 开始。追加除数时，`s` 里已有内容才先补一个空格。三个判断都结束后，如果 `s` 还是空的，就把它设为 `n`。原代码在这种情况下会输出空行。

**完整代码**

```cpp
#include <iostream>
#include <string>

int main() {
    int n;
    while (std::cin >> n) {
        std::string s;

        if (n % 3 == 0) {
            s = "3";
        }

        if (n % 5 == 0) {
            if (!s.empty()) {
                s += ' ';
            }
            s += '5';
        }

        if (n % 7 == 0) {
            if (!s.empty()) {
                s += ' ';
            }
            s += '7';
        }

        if (s.empty()) {
            s = "n";
        }
        std::cout << s << '\n';
    }
}
```

## 忽略大小写的字符串比较

输入两行字符串，每行长度小于 `80`。忽略字母大小写，按字典序比较两行。第一行更小输出 `<`，更大输出 `>`，相等输出 `=`。[OpenJudge 题面转载](https://blog.51cto.com/u_15067236/3796863)

**样例输入**

```text
Hello
hello
```

**样例输出**

```text
=
```

### ASCII 中 `'a'` 比 `'A'` 大 32

**口诀** 大写在前，小写在后。小写转大写，减去 `'a' - 'A'`。

`'A'` 的 ASCII 值是 `65`，`'a'` 是 `97`，相差 `32`。比较前，把两边的小写字母都转成大写。因此 `Hello` 和 `hello` 比较时，两个首字母都按 `H` 处理。

转换范围是 `'a' <= c && c <= 'z'`。原代码只判断下界 `c >= 'a'`，会把 `{` 等 ASCII 值更大的符号也改掉。

### `cin >> s >> t` 怎么读

`cin` 是输入流。`cin >> s` 跳过前导空白，读到下一个空白为止。`getline` 从输入流读到换行为止，保留行内的空格。例如输入 `Hello World`，`cin >> s` 读到 `Hello`，按行读取则得到 `Hello World`。[字符串提取运算符](https://en.cppreference.com/cpp/string/basic_string/operator_ltltgtgt) · [`std::getline` 文档](https://en.cppreference.com/cpp/string/basic_string/getline)

样例每行只有一个词，所以 `cin >> s >> t` 会依次读到 `Hello` 和 `hello`。如果某行含有空格，`s` 和 `t` 可能会读到同一行的两个词。

### 逐字符比较

`left` 和 `right` 同时向后移动。遇到第一对转换后不同的字符，就用 `flag` 记录比较结果并退出循环。

如果比较到其中一个字符串结束时 `flag` 仍为 `0`，说明共同部分相等。原代码此时直接输出 `=`。例如 `Ab` 和 `aBC` 会被判为相等，按题意应再比较长度，输出 `<`。

**原代码**

```cpp
#include <iostream>
#include <string>

using namespace std;

int main() {
    string s, t;
    cin >> s >> t;

    int left = 0;
    int right = 0;
    int flag = 0;

    while (left < s.size() && right < t.size()) {
        char cs = s[left];
        char ct = t[right];

        if (cs >= 'a') cs = cs - ('a' - 'A');
        if (ct >= 'a') ct = ct - ('a' - 'A');

        if (cs > ct) {
            flag = 1;
            break;
        } else if (cs < ct) {
            flag = -1;
            break;
        }
        left++;
        right++;
    }

    if (flag == 0) cout << "=";
    else if (flag == 1) cout << ">";
    else if (flag == -1) cout << "<";
}
```
