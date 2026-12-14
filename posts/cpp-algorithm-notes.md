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

## 括号匹配与栈

每行输入一个长度不超过 100 的字符串，只含英文字母和圆括号。先输出原串，再在下一行用 `$` 标出未匹配的左括号，用 `?` 标出未匹配的右括号，其余位置填空格。

**样例输入**

```text
((ABCD(x)
)(rttyy())sss)(
```

**样例输出**

```text
((ABCD(x)
$$
)(rttyy())sss)(
?            ?$
```

### 栈的特点是后进先出

**口诀** 左括号入栈，右括号看栈顶。能配就弹，配不了就留。

看第一组 `((ABCD(x)`。下标从 0 开始，三个左括号依次出现在 0、1、6。读到下标 8 的右括号时，最后入栈的 6 离它最近，正好在栈顶。

| 读到的字符 | 操作 | 栈内下标（栈底 → 栈顶） |
| --- | --- | --- |
| `(`，下标 0 | 入栈 | 0 |
| `(`，下标 1 | 入栈 | 0、1 |
| `(`，下标 6 | 入栈 | 0、1、6 |
| `)`，下标 8 | 弹出 6 | 0、1 |

字母直接跳过。最后栈里剩下 0 和 1，所以第二行开头是 `$$`，后面补 7 个空格。

### C++ 的四个栈操作

**口诀** `push` 放，`top` 看，`pop` 删，`empty` 判空。

`stack<item> its` 里每个元素保存括号 `c` 和原下标 `idx`。遇到右括号时，先用 `!its.empty()` 确认栈里有元素，再用 `its.top().c` 看栈顶。这里的 `&&` 会短路，栈空时就跳过后面的检查。

第二组开头的 `)` 没有左括号可配，代码把它也压入栈中。后面的 `(` 只能和它右边的 `)` 配对，所以开头的 `)` 会一直留在栈底。这也解释了为什么栈非空时还要判断栈顶是不是 `(`。

### 怎样把标记对齐

**口诀** 先取栈顶再弹出，按原下标排好再标记。

`pop()` 只删除栈顶元素。为了保留它的内容，先用 `last.push_back(its.top())` 保存，再调用 `its.pop()`。第二组依次弹出下标 14、13、0，按 `idx` 升序排好后是 0、13、14，对应 `?`、`?`、`$`。

输出时，`i` 扫描原串，`j` 指向下一个待标记的括号。下标相等就写标记并让 `j` 前进，否则写一个空格。

**原代码**

```cpp
#include <vector>
#include <string>
#include <iostream>
#include <stack>
#include <algorithm>

using namespace std;

struct item {
    char c;
    int idx;
};

int main() {
    string s;
    while (cin >> s) {
        stack<item> its;

        for (int i = 0; i < s.size(); i++) {
            char c = s[i];
            item it{c, i};
            if (c == '(') its.push(it);
            else if (c == ')' && !its.empty() && its.top().c == '(') its.pop();
            else if (c == ')') its.push(it);
        }

        vector<item> last;
        while (!its.empty()) {
            last.push_back(its.top());
            its.pop();
        }

        sort(last.begin(), last.end(), [](const item i1, const item i2) {
            return i1.idx < i2.idx;
        });

        int j = 0;
        string out = "";
        for (int i = 0; i < s.size(); i++) {
            if (j < last.size() && last[j].idx == i) {
                if (last[j].c == '(') out += "$";
                else if (last[j].c == ')') out += "?";
                j++;
            } else {
                out += " ";
            }
        }

        cout << s << endl;
        cout << out << endl;
    }
}
```
