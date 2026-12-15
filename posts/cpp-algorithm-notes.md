## IP 访问日志统计与排序

**时间限制** 1000 ms　**内存限制** 64 MB

按 IP 统计访问成功和失败的次数，依次比较以下三项。

1. 成功次数降序。
2. 成功次数相同，按失败次数降序。
3. 两项次数都相同，按 IP 的字符串字典序升序。例如 `"10.0.0.1" < "192.168.0.1" < "8.8.8.8"`。

**输入** 第一行是记录数 `n`，随后每行一个点分十进制 IP 和一个标志，用空格分隔。`1` 表示成功，`0` 表示失败。

**输出** 每个 IP 一行，依次输出 IP、成功次数、失败次数，用单个空格分隔。

**样例输入**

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

**样例输出**

```text
10.0.0.1 1 1
192.168.0.1 1 1
8.8.8.8 1 1
8.8.4.4 1 0
```

前三个 IP 都是 1 次成功、1 次失败，按字典序排列。`8.8.4.4` 失败 0 次，排在最后。

**C++17 知识点**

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

首次遇到某个 IP，两个计数都从 `0` 开始。

### 遍历 map

**口诀** `first` 是键，`second` 是值，遍历用 `const auto&` 省复制。

```cpp
std::vector<item> items;
for (const auto& kv : m) {
    items.push_back(kv.second);
}
```

C++17 的结构化绑定 `[k, v]` 中，`k` 是 IP（`kv.first`），`v` 是统计结果（`kv.second`）。

```cpp
std::vector<item> items;
for (const auto& [k, v] : m) {
    items.push_back(v);
}
```

两种写法都适用于 `std::map` 和 `std::unordered_map`。

### 用 lambda 排序

**口诀** 返回 `true`，`a` 排在 `b` 前。`a > b` 降序，`a < b` 升序。相等再比下一项。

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

`[]` 表示空捕获，`const item&` 避免复制，`-> bool` 指定返回类型。各项都相等时返回 `false`。

**完整代码**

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

设有 `k` 个不同的 IP。哈希统计平均耗时 `O(n)`，排序耗时 `O(k log k)`，额外空间为 `O(k)`。

## 能被 3、5、7 整除的数

每读入一个整数，按升序输出 `3`、`5`、`7` 中能整除它的数，用单个空格分隔。都不能整除就输出小写 `n`。每组占一行。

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

`>>` 会跳过空格、换行和制表符。样例写成一行或四行，循环都会执行四次。

### 判断整除与拼接输出

用三个独立的 `if`，因为一个数可能有多个除数。例如 `15` 输出 `3 5`，`0` 输出 `3 5 7`。

每轮清空 `s`。已有内容时才补空格，最后若仍为空就输出 `n`。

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

输入两行长度小于 `80` 的字符串。忽略大小写，按字典序输出两行的大小关系（`<`、`>` 或 `=`）。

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

`'a' - 'A' = 97 - 65 = 32`。把 `h` 转成 `H` 后，`Hello` 和 `hello` 的首字母就相同了。

只转换 `'a' <= c && c <= 'z'` 范围内的字符。原代码漏了上界，会误改 `{` 等符号。

### `cin >> s >> t` 怎么读

输入 `Hello World` 时，`cin >> s >> t` 按空白分词，分别读到 `Hello` 和 `World`。`getline(cin, s)` 保留空格，读到整行 `Hello World`。[字符串提取运算符](https://en.cppreference.com/cpp/string/basic_string/operator_ltltgtgt) · [`std::getline` 文档](https://en.cppreference.com/cpp/string/basic_string/getline)

### 逐字符比较

`left` 和 `right` 同步后移。第一对转大写后仍不同的字符决定大小。

共同部分相等时还要比长度，短的更小。原代码直接输出 `=`，会把 `Ab` 和 `aBC` 误判为相等。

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

每行输入一个只含英文字母和圆括号的字符串，长度不超过 100。先输出原串，下一行用 `$` 标出未配对的 `(`，用 `?` 标出未配对的 `)`，其余填空格。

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

在 `((ABCD(x)` 中，下标 8 的右括号与栈顶下标 6 的左括号最近，正好配成一对。

| 读到的字符 | 操作 | 栈内下标（栈底 → 栈顶） |
| --- | --- | --- |
| `(`，下标 0 | 入栈 | 0 |
| `(`，下标 1 | 入栈 | 0、1 |
| `(`，下标 6 | 入栈 | 0、1、6 |
| `)`，下标 8 | 弹出 6 | 0、1 |

跳过字母，最后剩下下标 0 和 1，输出 `$$` 和 7 个空格。

### C++ 的四个栈操作

**口诀** `push` 放，`top` 看，`pop` 删，`empty` 判空。

栈里存括号 `c` 和下标 `idx`。先判 `!its.empty()`，栈空时 `&&` 会跳过 `its.top()`。

第二组开头的 `)` 一直留在栈底。所以即使栈非空，也要确认栈顶是 `(` 才能配对。

### 怎样把标记对齐

**口诀** 先取栈顶再弹出，按原下标排好再标记。

`pop()` 没有返回值，先用 `top()` 保存元素。第二组弹出的下标是 14、13、0，排序后在 0、13、14 处依次标上 `?`、`?`、`$`。

`i` 扫原串，`j` 指向待标记的括号。下标相等就写标记并递增 `j`，否则写空格。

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

## 堆与优先队列求最小合并开销

将 `n` 堆物品合成一堆，每次合并两堆，开销为两堆的重量之和。求最小总开销。

### 大根堆和小根堆

**口诀** 默认大根堆，最大先出。用 `greater<>` 建小根堆，最小先出。

二叉堆是完全二叉树。大根堆的父节点不小于孩子，小根堆的父节点不大于孩子。兄弟节点之间没有顺序要求。

把 `4 1 7 2` 放入优先队列，依次取出堆顶。

| 声明 | 堆顶 | 依次出队 |
| --- | --- | --- |
| `priority_queue<int> big;` | 最大值 7 | 7、4、2、1 |
| `priority_queue<int, vector<int>, greater<>> small;` | 最小值 1 | 1、2、4、7 |

三个模板参数依次是元素类型、底层容器和比较规则。`greater<>{}(7, 1)` 返回 `true`，表示 7 的优先级更低，所以 1 先出队。

### 每轮取两个最小值

**口诀** 取一个，弹一个。两数相加，既要记账，也要放回。

表中剩余重量按升序列出。

| 本轮取出 | 合并后放回 | 剩余重量 | 累计开销 |
| --- | --- | --- | --- |
| 1、2 | 3 | 3、4、7 | 3 |
| 3、4 | 7 | 7、7 | 10 |
| 7、7 | 14 | 14 | 24 |

最后堆顶是总重量 14，累计开销是 `3 + 7 + 14 = 24`。

越早合并的重量可能被反复累加。这里 1 和 2 各算三次，7 只算一次。若先合并最大的两堆，开销为 `11 + 13 + 14 = 38`。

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

`top()` 耗时 `O(1)`，取完要 `pop()` 才能看到下一个元素。`push()` 和 `pop()` 调整堆各需 `O(log n)`。合并 `n - 1` 次，总时间 `O(n log n)`，额外空间 `O(n)`。

若重量或总开销可能超出 `int` 范围，堆元素、两个取出值和 `sum` 都用 `long long`。

## 迷宫问题与 DFS 回溯

输入一个 `5 × 5` 的迷宫，`1` 是墙，`0` 是路。每步只能上、下、左、右移动一格。输出从左上角 `(0, 0)` 到右下角 `(4, 4)` 的最短路径，每行一个坐标。题目保证最短路径唯一。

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

`visit` 标记当前路径上的格子，防止绕圈。退回时清零，其他分支才能再走这里。

在 `(2, 2)`，下方是墙。按下、上、右、左的搜索顺序，DFS 先向上绕行，再向右走。

| 从 (2, 2) 出发 | 接下来走过的格子 | 从起点算起 |
| --- | --- | --- |
| 先向上 | (1, 2) → (0, 2) → (0, 3) → (0, 4) → (1, 4) → (2, 4) → (3, 4) → (4, 4) | 12 步 |
| 再向右 | (2, 3) → (2, 4) → (3, 4) → (4, 4) | 8 步 |

- **到终点**，保存路径后立即返回。若忘了清零，第二条路会被挡在 `(4, 4)`。
- **试完四个方向**，逐层退回时清零。若漏掉这一步，第二条路会被挡在 `(2, 4)`。

### 为什么这版代码里的 `path` 要按值传？

**口诀** 按值传，各走各的路。按引用传，进来 `push_back`，出去 `pop_back`。

从 `(2, 0)` 向下走到 `(4, 2)` 是死路。退回来再向右走时，路径应只剩 `(0, 0) → (1, 0) → (2, 0)`。

按值传递时，每层递归修改自己的副本，返回后死路的坐标自然消失。

改成 `vector<item>& path` 后，各层共用同一个向量。两处清零都要配上 `path.pop_back()`。在终点先用 `paths.push_back(path)` 保存副本，再弹出坐标。

越界、撞墙或重复访问时还没执行 `push_back`，直接返回即可。

样例中，只改引用会输出 17 个坐标。补上两处回退后，结果与按值传递一致，都是 9 个坐标。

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

DFS 把所有不重复经过格子的路径存入 `paths`，按长度升序排序。`paths[0]` 有 9 个坐标，共 8 步。

## 迷宫问题与 BFS 最短路

每步代价相同，BFS 用先进先出的队列按距离逐层搜索。第一次发现终点就找到了最短路。

### 用 `parent` 记住从哪里来

**口诀** 队列存坐标，每格记前驱。

`parent[4][4] = {3, 4}` 表示从 `(3, 4)` 走到终点。每格只记一个前驱，找到终点再还原路径。

随队保存整条路径会反复复制公共部分。若保留到达同一格的所有走法，路径数还可能指数增长。

### 为什么在入队时标记？

**口诀** 入队判重记前驱，出队直接找邻居。

```cpp
if (visit[nx][ny] == 1 || m[nx][ny] == 1) continue;
visit[nx][ny] = 1;
parent[nx][ny] = {x, y};
q.push({nx, ny});
```

**等到出队才标记，同一格可能重复入队。** 假设左上角四格都能走，`(1, 0)` 和 `(0, 1)` 都能到达 `(1, 1)`。在它出队前，两边都可能把它加入队列，后写的 `parent` 还会覆盖前一个。

DFS 回溯时清零，BFS 出队后保留标记。这里若出队时再用 `if (visit[x][y]) continue;`，连起点都会被跳过。

### 从终点倒推，别漏掉起点

**口诀** 沿前驱倒推，补起点，逆序输出。

`px != 0 || py != 0` 在 `(1, 0)` 仍成立，到 `(0, 0)` 才退出。循环没存起点，最后要补 `path.push_back({0, 0})`。

先用 `cx`、`cy` 保存旧坐标，避免更新 `px` 后查错 `py`。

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

## 用 DFS 统计因数分解方案数

把整数 `a > 1` 写成一个或多个大于 1 的整数的乘积。只改变因数顺序算同一种，`a` 本身也算一种。

例如 `12` 的 4 种分法是 `2 × 2 × 3`、`2 × 6`、`3 × 4` 和 `12`。

### 为什么不用单独写“不选”的分支？

**口诀** 选 `i` 就递归，不选 `i` 就让循环继续。

`dfs(start, a)` 统计剩余乘积为 `a`、下一个因数至少为 `start` 的方案数。以 `dfs(2, 12)` 为例，选 2 就进入 `dfs(2, 6)`。返回后，循环自然会试 3，这一支就跳过了 2。再写一次 `dfs(i + 1, a)` 会重复计数。

### 为什么递归传 `i`，不传 `i + 1`？

**口诀** 因数从小到大选，允许相等，不能回头。

选了 2，下一层从 2 开始，才能得到 `2 × 2 × 3`。选了 3，下一层从 3 开始，就不会把 `3 × 2 × 2` 再算一次。递归到 `a == 1`，说明刚好分完，返回 1。

**示例输入**

```text
3
12
16
7
```

**示例输出**

```text
4
5
1
```

**完整代码（C++17）**

```cpp
#include <iostream>
using namespace std;

int dfs(int start, int a) {
    if (a == 1) return 1;

    int ways = 0;
    for (int i = start; i <= a; i++) {
        // 不选 i 时，循环会继续试下一个因数
        if (a % i == 0) {
            // 同一个因数可以重复选，下一层仍从 i 开始
            ways += dfs(i, a / i);
        }
    }
    return ways;
}

int main() {
    int n;
    cin >> n;
    int a;
    while (cin >> a) {
        cout << dfs(2, a) << endl;
    }
}
```
