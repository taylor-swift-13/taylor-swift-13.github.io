## 按名称统计成功和失败次数

第一行读入记录数 `n`，接下来每行读入一个名称和一个整数标记。原代码把非零标记计为成功，把 `0` 计为失败。每个名称输出一行，依次写出名称、成功次数和失败次数。

先用 `std::unordered_map` 把同名记录合并，再把统计结果放进 `std::vector`。排序时先按成功次数降序，成功次数相同再按失败次数降序，两项都相同就按名称的字典序升序。

## 用花括号初始化结构体

```cpp
struct item {
    std::string s;
    int succ;
    int fail;
};

item it{s, 0, 0};
```

这里的 `item` 是聚合类型。C++11 的聚合初始化按声明顺序初始化成员，所以 `s`、`succ`、`fail` 分别得到名称、`0`、`0`。写成 `item it{};` 时，字符串为空，两个计数也都为 `0`。在函数内只写 `item it;` 时，两个 `int` 成员的值未初始化。

对 `std::unordered_map<std::string, item>` 而言，`m.count(s)` 的返回值只有 `0` 和 `1`。首次读到某个名称时，用 `m[s] = item{s, 0, 0};` 建立统计项。随后取出 `m[s]` 的引用，直接更新表里的计数。

## 遍历 map 取出统计结果

```cpp
std::vector<item> items;
for (const auto& kv : m) {
    items.push_back(kv.second);
}
```

`std::map` 和题目里的 `std::unordered_map` 都可以用 C++11 的范围 `for` 遍历。每个元素是一个键值对，`kv.first` 是键，也就是名称，`kv.second` 是该名称对应的 `item`。`const auto&` 让 `kv` 成为只读引用，遍历时省去复制键值对。`push_back` 会把 `item` 复制到待排序的 `vector` 里。

`std::map` 默认按键递增遍历，`std::unordered_map` 的遍历顺序由哈希表内部组织决定。这里所需的顺序取决于统计值，先收集到 `vector`，再用 `std::sort` 排出结果。

## 用 lambda 写三层排序规则

```cpp
std::sort(items.begin(), items.end(), [](const item& a, const item& b) -> bool {
    if (a.succ != b.succ) {
        return a.succ > b.succ;
    }
    if (a.fail != b.fail) {
        return a.fail > b.fail;
    }
    return a.s < b.s;
});
```

比较器返回 `true` 表示 `a` 应排在 `b` 前面。只有当前比较项相等，才看下一项。失败次数一样时，`a.s < b.s` 负责决定名称的先后。`std::sort` 要求严格弱序，所以上面用 `>` 和 `<` 做严格比较，三个字段都相等时返回 `false`。

`[]` 表示空捕获，比较器只需要两个参数。参数用 `const item&`，每次比较都可以直接读原来的元素，省去复制结构体和字符串。多分支的 lambda 显式写出 `-> bool`，按 C++11 的语法指定返回类型。

## 完整代码

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <unordered_map>
#include <vector>

struct item {
    std::string s;
    int succ;
    int fail;
};

int main() {
    int n;
    std::cin >> n;

    std::unordered_map<std::string, item> m;
    for (int i = 0; i < n; ++i) {
        std::string s;
        int succ;
        std::cin >> s >> succ;

        if (m.count(s) == 0) {
            m[s] = item{s, 0, 0};
        }

        item& entry = m[s];
        if (succ) {
            ++entry.succ;
        } else {
            ++entry.fail;
        }
    }

    std::vector<item> items;
    for (const auto& kv : m) {
        items.push_back(kv.second);
    }

    std::sort(items.begin(), items.end(), [](const item& a, const item& b) -> bool {
        if (a.succ != b.succ) {
            return a.succ > b.succ;
        }
        if (a.fail != b.fail) {
            return a.fail > b.fail;
        }
        return a.s < b.s;
    });

    for (const auto& entry : items) {
        std::cout << entry.s << ' ' << entry.succ << ' ' << entry.fail << '\n';
    }
}
```

## 样例

**输入**

```text
11
carol 0
bob 1
alice 1
dave 1
carol 1
bob 0
alice 0
carol 0
dave 1
erin 0
erin 0
```

**输出**

```text
dave 2 0
carol 1 2
alice 1 1
bob 1 1
erin 0 2
```

`dave` 成功次数最多，排第一。`carol`、`alice` 和 `bob` 都成功了 `1` 次，`carol` 因失败次数更多排在前面。`alice` 和 `bob` 两项计数都相同，`alice` 按字典序排在 `bob` 前面。

设有 `k` 个不同的名称。把名称哈希、复制和比较的开销视作常数时，哈希统计的平均时间为 `O(n)`，排序时间为 `O(k log k)`，哈希表和结果数组占用 `O(k)` 额外空间。
