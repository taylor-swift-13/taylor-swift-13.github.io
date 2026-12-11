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

### 用结构化绑定遍历 map

**口诀** 键在前，值在后。`[ip, entry]` 依次绑定键值对的 `first` 和 `second`。

```cpp
std::vector<item> items;
for (const auto& [ip, entry] : m) {
    items.push_back(entry);
}
```

`std::map` 和 `std::unordered_map` 都能用这项 C++17 语法。`const auto&` 直接引用键值对，`push_back` 再把统计结果复制到 `vector` 里排序。

### 用 lambda 排序

**口诀** 返回 `true`，`a` 就排在 `b` 前。大值在前用 `a > b`，是降序。小值在前用 `a < b`，是升序。当前项打平，再比下一项。

```cpp
std::sort(items.begin(), items.end(), [](const item& a, const item& b) {
    if (a.success != b.success) {
        return a.success > b.success;
    }
    if (a.fail != b.fail) {
        return a.fail > b.fail;
    }
    return a.ip < b.ip;
});
```

`[]` 是空捕获，`const item&` 让比较器直接读取元素。三个 `return` 都是布尔表达式，编译器会推导出返回类型 `bool`。所有字段相等时返回 `false`。

## 完整代码

编译时使用 `-std=c++17`。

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
    for (const auto& [ip, entry] : m) {
        items.push_back(entry);
    }

    std::sort(items.begin(), items.end(), [](const item& a, const item& b) {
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
