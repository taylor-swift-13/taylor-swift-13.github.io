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

C++17 也可以用结构化绑定 `[k, v]`。`k` 对应 `kv.first`，是 IP 地址。`v` 对应 `kv.second`，是该 IP 的统计结果。

```cpp
std::vector<item> items;
for (const auto& [k, v] : m) {
    items.push_back(v);
}
```

`std::map` 和 `std::unordered_map` 都支持这两种写法。本题把每个 IP 对应的统计结果复制到 `vector` 里排序。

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

## 堆与优先队列：合并开销最小

有 `n` 堆物品，每次任选两堆合并，开销等于两堆的重量之和。把合并后的新堆放回，直到只剩一堆。怎样让总开销最小？

### 大根堆和小根堆

**口诀** 大根堆，大的先出。小根堆，小的先出。默认取最大，写 `greater<>` 取最小。

二叉堆是一棵完全二叉树。大根堆中，每个父节点都大于等于它的孩子，所以根节点最大。小根堆正好相反，根节点最小。兄弟节点之间没有大小顺序要求。

C++ 的 `priority_queue` 是优先队列。用同一组数 `4 1 7 2` 建堆，连续调用 `top()` 取值、`pop()` 删除，就能看到两种出队顺序。

| 声明 | 堆顶 | 依次出队 |
| --- | --- | --- |
| `priority_queue<int> big;` | 最大值 7 | 7、4、2、1 |
| `priority_queue<int, vector<int>, greater<>> small;` | 最小值 1 | 1、2、4、7 |

三个模板参数依次指定元素类型、底层容器和比较规则。为什么 `greater<>` 取出的反而是最小值？在优先队列里，比较器返回 `true` 表示第一个元素的出队优先级更低。比如 `greater<>{}(7, 1)` 返回 `true`，所以 1 比 7 先出队。

### 每轮取两个最小值

**口诀** 取一个，弹一个。两数相加，既要记账，也要放回。

用 `4 1 7 2` 试一遍。表中为了方便查看，把剩余重量从小到大列出。

| 本轮取出 | 合并后放回 | 剩余重量 | 累计开销 |
| --- | --- | --- | --- |
| 1、2 | 3 | 3、4、7 | 3 |
| 3、4 | 7 | 7、7 | 10 |
| 7、7 | 14 | 14 | 24 |

第一轮合出的 3 比 4 和 7 都小，所以第二轮又要取出它。最后堆顶的 14 是总重量，输出的 24 是三次合并的开销之和。

为什么先合并小的？一个数参与几轮合并，它的重量就会被累计几次。这里 1 和 2 各算了三次，最大的 7 只算了一次。换成大根堆，先合并 7 和 4，三次开销依次是 11、13、14，总计 38。

**示例输入**

```text
4
4 1 7 2
```

**示例输出**

```text
24
```

**完整代码（C++17）**

```cpp
#include <iostream>
#include <queue>
#include <vector>
#include <functional>
using namespace std;

int main() {
    int n;
    cin >> n;
    priority_queue<int, vector<int>, greater<>> items;

    for (int i = 0; i < n; i++) {
        int it;
        cin >> it;
        items.push(it);
    }

    int sum = 0;
    while (items.size() >= 2) {
        int less1 = items.top();
        items.pop();
        int less2 = items.top();
        items.pop();

        sum += less1 + less2;
        items.push(less1 + less2);
    }

    cout << sum;
}
```

`top()` 只查看堆顶，耗时 `O(1)`。第一次取值后要先 `pop()`，否则第二次仍会读到同一个元素。`push()` 和 `pop()` 调整堆的时间都是 `O(log n)`。每轮取出两个、放回一个，`n` 堆共合并 `n - 1` 次，总时间为 `O(n log n)`，额外空间为 `O(n)`。

如果合并后的重量或累计开销可能超过 `int` 范围，堆里的元素、取出的两个数和 `sum` 都要用 `long long`。

## 4127 迷宫问题与 DFS 回溯

输入一个 `5 × 5` 的迷宫，`1` 是墙，`0` 是路。每步只能上、下、左、右移动一格。输出从左上角 `(0, 0)` 到右下角 `(4, 4)` 的最短路径，每行一个坐标。题目保证最短路径唯一。[OpenJudge 4127 原题](http://bailian.openjudge.cn/practice/4127/)

**样例输入**

```text
0 1 0 0 0
0 1 0 1 0
0 0 0 0 0
0 1 1 1 0
0 0 0 1 0
```

**样例输出**

```text
(0, 0)
(1, 0)
(2, 0)
(2, 1)
(2, 2)
(2, 3)
(2, 4)
(3, 4)
(4, 4)
```

### 为什么有两处 `visit[x][y] = 0`？

**口诀** 进格标 1，离格清 0。到终点要清，四个方向试完也要清。

`visit[x][y] == 1` 表示当前路径已经经过这个格子。沿这条路继续走时，再踏进同一个格子就会绕圈。退回上一层时，其他分支还可以走这里。

按代码里下、上、右、左的顺序，走到 `(2, 2)` 时，下方是墙，程序会先向上绕行，再回来向右走。

| 从 (2, 2) 出发 | 接下来走过的格子 | 从起点算起 |
| --- | --- | --- |
| 先向上 | (1, 2) → (0, 2) → (0, 3) → (0, 4) → (1, 4) → (2, 4) → (3, 4) → (4, 4) | 12 步 |
| 再向右 | (2, 3) → (2, 4) → (3, 4) → (4, 4) | 8 步 |

两条路都经过 `(2, 4)`、`(3, 4)` 和终点。第一条路走完后，怎样让第二条路也能通过？

- **终点处清零。** 保存路径后马上 `return`，执行不到函数末尾的清零语句。漏掉这一处，第二条路走到 `(4, 4)` 时就会被拦住。
- **四次递归后清零。** 从第一条路逐层退回时，`(3, 4)`、`(2, 4)` 等格子也要解除标记。漏掉这一处，第二条路走到 `(2, 4)` 就会被拦住。

这两行对应两个返回位置。每次把格子标为 `1` 后，离开这一层时只会执行其中一行。

### 为什么这版代码里的 `path` 要按值传？

**口诀** 按值传，各走各的路。按引用传，进来 `push_back`，出去 `pop_back`。

看样例中的另一个岔路口 `(2, 0)`。先向下走到 `(4, 2)` 是死路。退回 `(2, 0)` 再向右走时，路径里应该只剩 `(0, 0) → (1, 0) → (2, 0)`。

`vector<item> path` 按值传递，每层递归拿到一份副本。向下走时追加的坐标只存在于子调用的副本里，返回后上一层的路径仍停在岔路口。

如果只把参数改成 `vector<item>& path`，所有递归就会共用同一个向量。清空访问标记不会删除向量里的坐标，死路也会混进下一条路径。要用引用，就得在上面两处清零时分别补上 `path.pop_back()`，终点处先保存路径再弹出坐标。

判断是否需要弹出，只看这一层有没有执行过 `path.push_back(it)`。越界、撞墙或重复访问时，函数在入栈前就返回，不能弹出上一层的坐标。`paths.push_back(path)` 会复制当前路径，所以到达终点后可以放心回退。

用上面的迷宫实测，只改成引用会输出 17 个坐标。两处都补上 `pop_back()` 后，输出的 9 个坐标与按值传递时完全一致。

**完整代码（C++17）**

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
using namespace std;

struct item {
    int x;
    int y;
};

vector<vector<item>> paths;

void dfs(const vector<vector<int>>& m, vector<vector<int>>& visit,
         vector<item> path, int x, int y) {
    if (x < 0 || y < 0 || x >= 5 || y >= 5) return;
    if (visit[x][y] || m[x][y]) return;

    item it{x, y};
    path.push_back(it);
    visit[x][y] = 1;

    if (x == 4 && y == 4) {
        paths.push_back(path);
        visit[x][y] = 0;  // 终点提前返回
        return;
    }

    dfs(m, visit, path, x + 1, y);
    dfs(m, visit, path, x - 1, y);
    dfs(m, visit, path, x, y + 1);
    dfs(m, visit, path, x, y - 1);

    visit[x][y] = 0;  // 四个方向都试完了
}

int main() {
    vector<vector<int>> m(5, vector<int>(5));
    vector<vector<int>> visit(5, vector<int>(5));
    for (int i = 0; i < 5; i++) {
        for (int j = 0; j < 5; j++) {
            cin >> m[i][j];
        }
    }

    vector<item> path;
    dfs(m, visit, path, 0, 0);
    sort(paths.begin(), paths.end(), [](vector<item> v1, vector<item> v2) {
        return v1.size() < v2.size();
    });

    for (int i = 0; i < paths[0].size(); i++) {
        cout << "(" << paths[0][i].x << ", " << paths[0][i].y << ")" << endl;
    }
}
```

DFS 第一次到达终点时走了 12 步。代码把所有不重复经过格子的可行路径存入 `paths`，按坐标个数升序排序后取 `paths[0]`。样例中最短路径有 9 个坐标，走了 8 步。

## 同一道迷宫题，用 BFS 找最短路

每走一格都花一步。队列先进先出，先处理离起点 1 步的格子，再处理 2 步、3 步的格子。第一次发现终点时，已经找到了最短路。上面的样例只需走 8 步。

### 用 `parent` 记住从哪里来

**口诀** 队列存坐标，每格记前驱。找到终点，再拼整条路。

从 `(x, y)` 第一次走到 `(nx, ny)`，就记录 `parent[nx][ny] = {x, y}`。例如 `parent[4][4] = {3, 4}`，表示到达终点的上一步在 `(3, 4)`。

如果每个格子只入队一次，随队保存完整路径会反复复制公共前缀。若把到达同一格的不同走法也全部保留，路径数还可能指数增长。这道题只要一条最短路，每格保存一个前驱就够了。

### 为什么在入队时标记？

**口诀** 先判重，再标记，记下前驱才入队。

```cpp
if (visit[nx][ny] == 1 || m[nx][ny] == 1) continue;
visit[nx][ny] = 1;
parent[nx][ny] = {x, y};
q.push({nx, ny});
```

假设左上角四格都能走。从 `(0, 0)` 出发，按代码的方向顺序，`(1, 0)` 和 `(0, 1)` 先后入队。它们都能走到 `(1, 1)`。

- 处理 `(1, 0)` 时，发现 `(1, 1)`，把它的前驱记为 `(1, 0)`，并标记入队。
- 处理 `(0, 1)` 时，`(1, 1)` 还没出队。若等到出队才标记，它会再次入队，第一次写下的前驱也会被覆盖。

这个例子中两条路一样短，但重复入队多做了工作。若想等到出队时才判重，队列还要携带候选前驱，首次出队时才能确定并保存它。这版队列只存坐标，在入队时一次记好最简单。

前面的 DFS 用 `visit` 表示当前路径经过的格子，递归返回时要清零。这里的 BFS 用它表示已经发现的格子，出队后仍保留标记。

### 从终点倒推，别漏掉起点

**口诀** 沿着前驱往回走，补上起点，倒序输出。

样例中从 `(4, 4)` 依次退到 `(3, 4)`、`(2, 4)`，最后从 `(1, 0)` 退到 `(0, 0)`。只要有一个坐标还没归零，`px != 0 || py != 0` 就成立。到达起点时循环刚好结束，必须再执行一次 `path.push_back({0, 0})`。

代码先用 `cx`、`cy` 保存当前坐标，保证更新 `px` 和 `py` 时查的是同一个格子的前驱。

**完整代码（C++17）**

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

struct item {
    int x;
    int y;
};

int main() {
    vector<vector<int>> m(5, vector<int>(5));
    vector<vector<int>> visit(5, vector<int>(5));
    vector<vector<item>> parent(5, vector<item>(5, {-1, -1}));
    for (int i = 0; i < 5; i++) {
        for (int j = 0; j < 5; j++) {
            cin >> m[i][j];
        }
    }

    queue<item> q;
    int dx[4] = {1, 0, -1, 0};
    int dy[4] = {0, 1, 0, -1};
    if (m[0][0] == 0) {
        q.push({0, 0});
        visit[0][0] = 1;
    }
    int found = 0;

    while (!q.empty()) {
        item cur = q.front();
        q.pop();
        int x = cur.x;
        int y = cur.y;

        for (int i = 0; i < 4; i++) {
            int nx = x + dx[i];
            int ny = y + dy[i];
            if (nx < 0 || ny < 0 || nx >= 5 || ny >= 5) continue;
            if (visit[nx][ny] == 1 || m[nx][ny] == 1) continue;

            visit[nx][ny] = 1;
            parent[nx][ny] = {x, y};
            q.push({nx, ny});
            if (nx == 4 && ny == 4) {
                found = 1;
                break;
            }
        }
        if (found == 1) break;
    }

    vector<item> path;
    if (found == 1) {
        int px = 4;
        int py = 4;
        while (px != 0 || py != 0) {
            int cx = px;
            int cy = py;
            path.push_back({cx, cy});
            px = parent[cx][cy].x;
            py = parent[cx][cy].y;
        }
        path.push_back({0, 0});

        for (int i = path.size() - 1; i >= 0; i--) {
            cout << "(" << path[i].x << ", " << path[i].y << ")" << endl;
        }
    }
}
```
