# Android算法能力突围系列 | 高级进阶篇：应对复杂场景

> 原文链接：https://mp.weixin.qq.com/s/55qTLK988dyoEzOVP07Sdg
> 公众号：图解Android开发
> 发布时间：2025-12-18

---

当算法学习从基础逻辑迈向复杂场景，我们需要面对更严苛的约束条件（如环形结构、树形依赖）、更高的效率要求（如亚线性时间复杂度），以及更抽象的数据关系（如图的连通性、字符串的模式匹配），这一阶段的核心，是将基础算法思维（动态规划、贪心、遍历）与复杂场景深度融合，同时掌握图、线段树等高级数据结构，以解决工程实践中更具挑战性的问题，无论是软件中的依赖调度、网络中的路径规划，还是数据检索中的高效匹配，都离不开这些进阶知识的支撑。

本文聚焦三大进阶模块，构建从 “复杂场景建模” 到 “高效算法实现” 的完整逻辑链：动态规划进阶突破了线性结构的局限，拓展至环形、树形等复杂结构，通过状态拆分与优化技巧（如贪心+二分）应对更高的效率要求，图论与高级搜索则提供了处理复杂关系的核心工具，DFS/BFS是基础遍历手段，Dijkstra算法、拓扑排序、并查集分别解决最短路径、依赖调度、连通性管理等经典问题，高级数据结构与字符串则聚焦效率优化，KMP算法、线段树等结构将原本低效的操作（如字符串匹配、区间查询）提升至最优时间复杂度，二叉树的序列化与反序列化、BST的LCA优化则深化了对树形结构的灵活运用。

本文精选多道高频进阶题目，每道题均拆解核心思路、提供Kotlin实现及复杂度分析，既注重理论推导，也强调工程实践，无论你是备战面试的求职者，还是希望提升复杂问题解决能力的开发者，都能通过本文系统掌握进阶算法的核心思维，突破技术瓶颈，为应对更复杂的工程问题筑牢基础。

## 知识点汇总：

![图片](assets/28-android-suanfanenglituweixilie-gaojijinjiepian/01-100001170.png)

## 一：动态规划进阶

1、打家劫舍II（环形房屋，首尾相连）

**题目：**环形排列的房屋，每个房屋有金额，不能偷相邻房屋（首尾视为相邻），求最大偷窃金额。

**思路：**环形房屋的核心约束是「首尾不能同时偷」，因此可拆解为两个线性问题：不偷第一间房屋（考虑范围：\[1, n-1\]），不偷最后一间房屋（考虑范围：\[0, n-2\]），对两个范围分别用「打家劫舍I」的动态规划解法（迭代优化，O(1)空间），结果取两者的最大值。

**代码实现：**

```kotlin
fun robII(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    if (nums.size == 1) return nums[0]
    // 计算不偷第一间和不偷最后一间的最大金额
    return maxOf(
        robLinear(nums, 0, nums.lastIndex - 1),
        robLinear(nums, 1, nums.lastIndex)
    )
}
// 辅助函数：计算线性区间[start, end]的最大金额（打家劫舍I逻辑）
private fun robLinear(nums: IntArray, start: Int, end: Int): Int {
    if (start > end) return 0
    if (start == end) return nums[start]
    var prevPrev = nums[start] // dp[i-2]
    var prev = maxOf(nums[start], nums[start + 1]) // dp[i-1]
    for (i in start + 2..end) {
        val current = maxOf(prev, prevPrev + nums[i])
        prevPrev = prev
        prev = current
    }
    return prev
}
// 测试
fun main() {
    println(robII(intArrayOf(2,3,2))) // 3（偷第二间）
    println(robII(intArrayOf(1,2,3,1))) // 4（偷1和3）
}
```

**复杂度：**时间：O(n)（两次线性遍历），空间：O(1)。

2、打家劫舍III（二叉树房屋，不偷父子节点）

**题目：**二叉树结构的房屋，每个节点有金额，不能偷父子节点，求最大偷窃金额。

**思路：**对于每个节点，有两种选择：「偷当前节点」或「不偷当前节点」，需递归计算两种情况的最大金额：偷当前节点：左右孩子不能偷，金额 = 节点值 + 左孩子不偷的金额 + 右孩子不偷的金额，不偷当前节点：左右孩子可偷或不偷（取最大值），金额 = max(左孩子偷, 左孩子不偷) + max(右孩子偷, 右孩子不偷)，用「Pair<Int, Int>」存储每个节点的两种状态（偷/不偷），避免重复计算（记忆化递归）。

**代码实现：**

```kotlin
class TreeNode(val val: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
}
fun robIII(root: TreeNode?): Int {
    // 递归返回Pair：first=偷当前节点的最大金额，second=不偷当前节点的最大金额
    fun dfs(node: TreeNode?): Pair<Int, Int> {
        if (node == null) return 0 to 0
        val left = dfs(node.left)
        val right = dfs(node.right)
        // 偷当前节点：左右孩子必须不偷
        val steal = node.val + left.second + right.second
        // 不偷当前节点：左右孩子取偷或不偷的最大值
        val notSteal = maxOf(left.first, left.second) + maxOf(right.first, right.second)
        return steal to notSteal
    }
    val (stealRoot, notStealRoot) = dfs(root)
    return maxOf(stealRoot, notStealRoot)
}
// 测试
fun main() {
    // 树：3->2,3->null,3,null,1
    val root = TreeNode(3).apply {
        left = TreeNode(2).apply { right = TreeNode(3) }
        right = TreeNode(3).apply { right = TreeNode(1) }
    }
    println(robIII(root)) // 7（偷3和3和1）
}
```

**复杂度：**时间：O(n)（每个节点访问一次），空间：O(h)（h为树高，递归栈深度）。

3、零钱兑换II（求组成amount的硬币组合数）

**题目：**给定硬币面额coins和总金额amount，求组成总金额的不同组合数（硬币可重复使用，组合顺序不同视为同一组合，如1+2与2+1算一种）。

**思路：**动态规划核心是「按硬币顺序递推，避免重复计数」：设dp\[i\]为组成金额i的组合数，初始化：dp\[0\] = 1（金额0只有1种组合：不选任何硬币），遍历每个硬币coin，对金额从coin到amount更新dp\[i\] += dp\[i - coin\]（确保每个组合按硬币面额升序计数，避免重复）。

**代码实现：**

```kotlin
fun change(amount: Int, coins: IntArray): Int {
    val dp = IntArray(amount + 1)
    dp[0] = 1 // 基础 case：金额0有1种组合
    for (coin in coins) {
        // 按硬币顺序遍历，确保组合不重复
        for (i in coin..amount) {
            dp[i] += dp[i - coin]
        }
    }
    return dp[amount]
}
// 测试
fun main() {
    println(change(5, intArrayOf(1,2,5))) // 4（1+1+1+1+1；1+1+1+2；1+2+2；5）
    println(change(3, intArrayOf(2))) // 0（无法组成）
}
```

**复杂度：**时间：O(amount \* k)（k为硬币种类），空间：O(amount)（dp数组）。

4、最长递增子序列（O(n log n)优化）

**题目：**求最长递增子序列（LIS）的长度，要求时间复杂度O(n log n)。

**思路：**核心是用「贪心+二分」维护一个「最小末尾元素列表」：定义tails数组，tails\[i\]表示长度为i+1的LIS的最小末尾元素（如tails = \[3,6,8\]表示长度1的LIS最小末尾是3，长度2是6， etc.），遍历每个数字num：若num > tails.last()，直接加入tails（LIS长度+1），否则，用二分查找找到tails中第一个≥num的位置，替换该位置的元素（保持tails递增，为后续更长序列留空间），最终tails的长度即为LIS的长度。

**代码实现：**

```kotlin
fun lengthOfLISOptimized(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    val tails = mutableListOf<Int>()
    for (num in nums) {
        // 二分查找tails中第一个≥num的索引
        var left = 0
        var right = tails.size
        while (left < right) {
            val mid = left + (right - left) / 2
            if (tails[mid] >= num) {
                right = mid
            } else {
                left = mid + 1
            }
        }
        // 若找到位置，替换；否则添加到末尾
        if (left == tails.size) {
            tails.add(num)
        } else {
            tails[left] = num
        }
    }
    return tails.size
}
// 测试
fun main() {
    println(lengthOfLISOptimized(intArrayOf(10,9,2,5,3,7,101,18))) // 4（如[2,3,7,101]）
}
```

**复杂度：**时间：O(n log n)（n次遍历，每次二分查找O(log k)，k为当前LIS长度，最多n），空间：O(n)（tails数组最坏长度为n）。

5、正则表达式匹配（实现.\*匹配）

**题目：**实现正则表达式的匹配，支持'.'（匹配任意单个字符）和'\*'（匹配前面元素0次或多次），判断字符串s是否匹配模式p。

**思路：**动态规划处理复杂匹配逻辑，定义dp\[i\]\[j\]表示s\[0..i-1\]与p\[0..j-1\]是否匹配：基础case：dp\[0\]\[0\] = true（空串匹配空串），当p\[j-1\] == '\*'（\*需结合前一个字符p\[j-2\]）：若p\[j-2\]与s\[i-1\]匹配（或p\[j-2\] == '.'）：可选择用\*匹配多次：dp\[i\]\[j\] = dp\[i-1\]\[j\]，或用\*匹配0次：dp\[i\]\[j\] = dp\[i\]\[j-2\]，否则，只能匹配0次：dp\[i\]\[j\] = dp\[i\]\[j-2\]，当p\[j-1\] != '\*'：若s\[i-1\]与p\[j-1\]匹配（或p\[j-1\] == '.'），则dp\[i\]\[j\] = dp\[i-1\]\[j-1\]。否则，dp\[i\]\[j\] = false。

**代码实现：**

```kotlin
fun isMatch(s: String, p: String): Boolean {
    val m = s.length
    val n = p.length
    // dp[i][j]：s前i个字符与p前j个字符是否匹配
    val dp = Array(m + 1) { BooleanArray(n + 1) }
    dp[0][0] = true // 空串匹配空串
    // 初始化空s匹配p的情况（处理*）
    for (j in 2..n step 2) {
        if (p[j-1] == '*') {
            dp[0][j] = dp[0][j-2]
        }
    }
    for (i in 1..m) {
        for (j in 1..n) {
            if (p[j-1] == '*') {
                // 处理*的情况（需看p[j-2]）
                if (matches(s, p, i-1, j-2)) {
                    // 匹配上：可选择用*（dp[i-1][j]）或不用（dp[i][j-2]）
                    dp[i][j] = dp[i-1][j] || dp[i][j-2]
                } else {
                    // 匹配不上：只能不用*
                    dp[i][j] = dp[i][j-2]
                }
            } else {
                // 非*：直接匹配单个字符
                if (matches(s, p, i-1, j-1)) {
                    dp[i][j] = dp[i-1][j-1]
                } else {
                    dp[i][j] = false
                }
            }
        }
    }
    return dp[m][n]
}
// 辅助函数：判断s[i]与p[j]是否匹配（p[j]为.或相等）
private fun matches(s: String, p: String, i: Int, j: Int): Boolean {
    if (j < 0) return false // p[j]越界
    return p[j] == '.' || s[i] == p[j]
}
// 测试
fun main() {
    println(isMatch("aa", "a*")) // true（*匹配2个a）
    println(isMatch("ab", ".*")) // true（.匹配a，*匹配b）
    println(isMatch("aab", "c*a*b")) // true（c*匹配0次，a*匹配2个a，b匹配b）
}
```

**复杂度：**时间：O(m\*n)（m、n为s和p的长度，双层循环），空间：O(m\*n)（dp二维数组）。

**6、动态规划进阶总结**

这5道题聚焦动态规划的进阶应用与算法优化：环形打家劫舍：拆解为线性问题，复用基础DP逻辑，二叉树打家劫舍：递归+状态记录（偷/不偷），处理树形依赖，零钱兑换II：按硬币顺序更新DP，避免组合重复计数，LIS优化：贪心+二分维护最小末尾列表，将O(n²)降至O(n log n)，正则匹配：二维DP处理\*和.的复杂匹配，状态转移覆盖所有可能情况，掌握这些思路，能有效解决带约束的线性/树形DP、优化问题及字符串匹配等复杂场景。

二：图论与高级搜索

**图的存储结构：**首先定义图的邻接表存储结构（适用于无向图/有向图），后续题目均基于此。

无向图：若节点u与v相连，则adj\[u\]包含v且adj\[v\]包含u。

有向图：若有边u→v，则adj\[u\]包含v（adj\[v\]不含u）。

```swift
// 邻接表：adj[i] 存储与节点i相邻的节点列表（无向图）
typealias Graph = List<List<Int>>
// 带权图：adj[i] 存储 Pair(相邻节点, 边权)（有向/无向）
typealias WeightedGraph = List<List<Pair<Int, Int>>>
```

1、图的深度优先遍历（DFS，邻接表存储）

**题目：**对给定邻接表表示的图，从指定起点出发，实现深度优先遍历（DFS），返回遍历序列。

**思路：**DFS的核心是“深度优先”，优先探索当前节点的未访问邻接节点，直到无法深入后回溯：用visited数组标记已访问节点，从起点开始，标记为已访问，加入结果序列，递归遍历所有未访问的邻接节点（按邻接表顺序），若图有多个连通分量，需遍历所有未访问节点（此处以单连通分量为例，从指定起点遍历）。

**代码实现：**

```kotlin
fun dfs(graph: Graph, start: Int): List<Int> {
    val visited = BooleanArray(graph.size)
    val result = mutableListOf<Int>()

    fun dfsRecursive(node: Int) {
        if (visited[node]) return
        visited[node] = true // 标记访问
        result.add(node) // 加入结果
        // 递归访问所有未访问的邻接节点
        for (neighbor in graph[node]) {
            dfsRecursive(neighbor)
        }
    }

    dfsRecursive(start)
    return result
}
// 测试（无向图：0-1-2，0-3）
fun main() {
    val graph: Graph = listOf(
        listOf(1, 3),   // 0的邻接节点：1,3
        listOf(0, 2),   // 1的邻接节点：0,2
        listOf(1),      // 2的邻接节点：1
        listOf(0)       // 3的邻接节点：0
    )
    println(dfs(graph, 0)) // 输出：[0,1,2,3]（顺序依赖邻接表顺序）
}
```

**复杂度：**时间：O(V + E)（V为节点数，E为边数，每个节点和边访问一次），空间：O(V)（递归栈深度最坏为V，visited数组）。

2、图的广度优先遍历（BFS，邻接表存储）

**题目：**对给定邻接表表示的图，从指定起点出发，实现广度优先遍历（BFS），返回遍历序列。

**思路：**BFS的核心是“广度优先”，按层次探索节点，使用队列保证顺序：用visited数组标记已访问节点，队列存储待访问节点，起点入队，标记为已访问，循环出队节点，加入结果序列，将所有未访问的邻接节点入队并标记，直到队列为空，完成遍历。

**代码实现：**

```kotlin
fun bfs(graph: Graph, start: Int): List<Int> {
    val visited = BooleanArray(graph.size)
    val queue = ArrayDeque<Int>()
    val result = mutableListOf<Int>()
    queue.add(start)
    visited[start] = true

    while (queue.isNotEmpty()) {
        val node = queue.removeFirst()
        result.add(node) // 加入结果
        // 遍历所有未访问的邻接节点，入队
        for (neighbor in graph[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true
                queue.add(neighbor)
            }
        }
    }

    return result
}
// 测试（同上无向图）
fun main() {
    val graph: Graph = listOf(
        listOf(1, 3),
        listOf(0, 2),
        listOf(1),
        listOf(0)
    )
    println(bfs(graph, 0)) // 输出：[0,1,3,2]（按层次：0→1/3→2）
}
```

**复杂度：**时间：O(V + E)（每个节点和边处理一次），空间：O(V)（队列最多存储V个节点，visited数组）。

3、最短路径（Dijkstra算法，单源，边权非负）

**题目：**对带非负权值的有向图，求从起点到所有其他节点的最短路径长度（单源最短路径）。

**思路：**Dijkstra算法利用“贪心”思想，每次选择当前距离起点最近的未确定节点，松弛其邻接节点的距离：初始化dist数组（起点距离为0，其余为无穷大），visited数组标记已确定节点，用优先队列（最小堆）存储(当前距离, 节点)，起点入队，循环出队距离最小的节点u，若已确定则跳过，否则标记为确定，遍历其邻接节点v：若dist\[v\] > dist\[u\] + 边权(u→v)，更新dist\[v\]并入队，直到队列为空，dist数组即为最短路径。

**代码实现：**

```kotlin
fun dijkstra(graph: WeightedGraph, start: Int): IntArray {
    val n = graph.size
    val INF = Int.MAX_VALUE / 2 // 避免溢出
    val dist = IntArray(n) { INF } // 起点到各节点的距离
    dist[start] = 0

    // 优先队列：(距离, 节点)，按距离升序
    val pq = PriorityQueue<Pair<Int, Int>>(compareBy { it.first })
    pq.add(0 to start)

    val visited = BooleanArray(n) // 标记已确定最短路径的节点

    while (pq.isNotEmpty()) {
        val (d, u) = pq.poll()
        if (visited[u]) continue // 已确定，跳过
        visited[u] = true

        // 松弛邻接节点
        for ((v, weight) in graph[u]) {
            if (dist[v] > d + weight) {
                dist[v] = d + weight
                pq.add(dist[v] to v)
            }
        }
    }

    return dist
}
// 测试（有向带权图：0→1(2), 0→3(6); 1→2(3), 1→3(8), 1→4(5); 2→4(7); 3→4(9)）
fun main() {
    val graph: WeightedGraph = listOf(
        listOf(1 to 2, 3 to 6),    // 0的邻接：1(2), 3(6)
        listOf(2 to 3, 3 to 8, 4 to 5), // 1的邻接：2(3), 3(8), 4(5)
        listOf(4 to 7),            // 2的邻接：4(7)
        listOf(4 to 9),            // 3的邻接：4(9)
        emptyList()                 // 4无邻接
    )
    println(dijkstra(graph, 0).contentToString()) // [0,2,5,6,7]（0到4最短为0→1→4：2+5=7）
}
```

**复杂度：**时间：O((V + E) log V)（优先队列操作：每个边最多入队一次，每次出队/入队O(log V)），空间：O(V + E)（dist数组、队列存储）。

4、拓扑排序（Kahn算法，处理课程安排等依赖）

**题目：**对有向无环图（DAG），用Kahn算法实现拓扑排序（若有环则返回空列表）。

**思路：**拓扑排序是对DAG节点的线性排序，满足所有边u→v中u在v之前，Kahn算法基于“入度”（节点的前驱节点数）：计算所有节点的入度inDegree，入度为0的节点入队（无前置依赖，可优先排序），循环出队节点u，加入结果序列，减少其所有邻接节点v的入度：

若v的入度变为0，入队，若结果序列长度等于节点数，返回序列（拓扑排序）。否则图有环，返回空。

**代码实现：**

```kotlin
fun topologicalSort(graph: Graph): List<Int> {
    val n = graph.size
    val inDegree = IntArray(n) // 入度数组
    // 计算入度：对每个边u→v，v的入度+1
    for (u in graph.indices) {
        for (v in graph[u]) {
            inDegree[v]++
        }
    }

    val queue = ArrayDeque<Int>()
    // 入度为0的节点入队
    for (i in 0 until n) {
        if (inDegree[i] == 0) {
            queue.add(i)
        }
    }

    val result = mutableListOf<Int>()
    while (queue.isNotEmpty()) {
        val u = queue.removeFirst()
        result.add(u)
        // 减少邻接节点的入度
        for (v in graph[u]) {
            inDegree[v]--
            if (inDegree[v] == 0) {
                queue.add(v)
            }
        }
    }

    // 若结果长度不等于节点数，说明有环
    return if (result.size == n) result else emptyList()
}
// 测试（课程依赖：0→1, 0→2; 1→3; 2→3 → 拓扑排序如[0,1,2,3]）
fun main() {
    val graph: Graph = listOf(
        listOf(1, 2),   // 0→1, 0→2
        listOf(3),      // 1→3
        listOf(3),      // 2→3
        emptyList()     // 3无出边
    )
    println(topologicalSort(graph)) // [0,1,2,3]（或其他合法顺序如[0,2,1,3]）

    // 带环图（0→1, 1→2, 2→0）
    val cyclicGraph: Graph = listOf(
        listOf(1),
        listOf(2),
        listOf(0)
    )
    println(topologicalSort(cyclicGraph)) // []（有环，无拓扑排序）
}
```

**复杂度：**时间：O(V + E)（计算入度、处理所有节点和边），空间：O(V)（入度数组、队列、结果列表）。

5、并查集（初始化+查找+合并，路径压缩优化）

**题目：**实现并查集（Union-Find）数据结构，支持初始化、查找（find）、合并（union）操作，并通过路径压缩和按秩合并优化。

**思路：**并查集用于管理元素的分组（连通分量），核心操作：初始化：每个元素 parent 指向自身，秩（rank）为1，查找（find）：找元素的根节点，路径压缩（让沿途节点直接指向根，加速后续查找），合并（union）：按秩合并（将秩小的树合并到秩大的树，减少树深），若根不同则合并，返回是否成功。

**代码实现：**

```kotlin
class UnionFind(n: Int) {
    private val parent: IntArray // parent[i]：i的父节点
    private val rank: IntArray   // rank[i]：以i为根的树的秩（近似深度）
    init {
        parent = IntArray(n) { it } // 初始化：parent[i] = i
        rank = IntArray(n) { 1 }    // 初始化：秩为1
    }
    // 查找x的根节点，路径压缩
    fun find(x: Int): Int {
        if (parent[x] != x) {
            parent[x] = find(parent[x]) // 递归压缩路径
        }
        return parent[x]
    }
    // 合并x和y所在的集合，按秩合并
    fun union(x: Int, y: Int): Boolean {
        var rootX = find(x)
        var rootY = find(y)
        if (rootX == rootY) return false // 已在同一集合
        // 秩小的树合并到秩大的树
        if (rank[rootX] < rank[rootY]) {
            parent[rootX] = rootY
        } else if (rank[rootX] > rank[rootY]) {
            parent[rootY] = rootX
        } else {
            // 秩相等，合并后根的秩+1
            parent[rootY] = rootX
            rank[rootX]++
        }
        return true
    }
    // 判断x和y是否在同一集合
    fun isConnected(x: Int, y: Int): Boolean {
        return find(x) == find(y)
    }
}
// 测试（连接0-1, 1-2, 3-4，判断连通性）
fun main() {
    val uf = UnionFind(5)
    uf.union(0, 1)
    uf.union(1, 2)
    uf.union(3, 4)
    println(uf.isConnected(0, 2)) // true（0-1-2连通）
    println(uf.isConnected(0, 3)) // false（0和3分属不同集合）
    uf.union(2, 3)
    println(uf.isConnected(0, 4)) // true（0-1-2-3-4连通）
}
```

**复杂度：**初始化：O(n)，查找/合并（优化后）：几乎O(1)（严格为反阿克曼函数α(n)，增长极慢），空间：O(n)（parent和rank数组）。

**6、图论与高级搜索总结**

图论与并查集是处理复杂关系的核心工具：DFS/BFS：基础图遍历，DFS适合路径搜索、连通性判断，BFS适合层次遍历、最短路径（无权图），Dijkstra算法：解决带非负权的单源最短路径，依赖优先队列贪心选择，拓扑排序（Kahn算法）：处理依赖关系（如课程安排），通过入度管理节点顺序，可检测环，并查集：高效管理连通分量，路径压缩和按秩合并使其接近常数时间操作，适用于动态连通性、分组等场景，这些算法在网络路由、依赖调度、社交网络分析等领域有广泛应用，掌握其核心逻辑对处理复杂关系问题至关重要。

三：高级数据结构与字符串

1、KMP算法（字符串模式匹配，优化匹配效率）

**题目：**实现KMP算法，在主串text中查找模式串pattern的首次出现位置（若不存在返回-1），要求避免主串指针回溯，优化匹配效率。

**核心思想：**KMP算法的关键是部分匹配表（LPS数组），通过预处理模式串得到LPS，记录模式串中每个前缀的最长前缀-后缀匹配长度，从而在匹配失败时，模式串指针可根据LPS回退到合适位置，主串指针不回溯。

**步骤解析：**

**构建LPS数组：**lps\[i\]表示模式串pattern\[0..i\]中，最长的“既是前缀又是后缀”的子串长度（前缀≠整个子串），初始化len=0（当前最长匹配长度），lps\[0\]=0，遍历i从1到pattern.length-1：若pattern\[i\] == pattern\[len\]，len++，lps\[i\] = len，否则，若len>0，len = lps\[len-1\]（回退到上一个可能的匹配长度），重复比较，若len=0，lps\[i\] = 0。

**模式匹配：**初始化主串指针i=0，模式串指针j=0，遍历主串：若text\[i\] == pattern\[j\]，i++，j++，若j == pattern.length，匹配成功，返回i-j（起始位置），若匹配失败（text\[i\] != pattern\[j\]）：若j>0，j = lps\[j-1\]（根据LPS回退模式串指针），否则，i++（主串指针后移）。

**代码实现：**

```kotlin
fun kmpSearch(text: String, pattern: String): Int {
    val m = pattern.length
    val n = text.length
    if (m == 0) return 0 // 空模式串匹配起始位置0
    if (n < m) return -1
    // 1. 构建LPS数组
    val lps = IntArray(m)
    var len = 0 // 当前最长前缀后缀长度
    var i = 1
    while (i < m) {
        if (pattern[i] == pattern[len]) {
            len++
            lps[i] = len
            i++
        } else {
            if (len > 0) {
                len = lps[len - 1] // 回退
            } else {
                lps[i] = 0
                i++
            }
        }
    }
    // 2. 模式匹配
    i = 0 // 主串指针
    var j = 0 // 模式串指针
    while (i < n) {
        if (pattern[j] == text[i]) {
            i++
            j++
            if (j == m) {
                return i - j // 找到匹配，返回起始位置
            }
        } else {
            if (j > 0) {
                j = lps[j - 1] // 模式串回退
            } else {
                i++ // 主串后移
            }
        }
    }
    return -1 // 未找到
}
// 测试
fun main() {
    println(kmpSearch("ABABDABACDABABCABAB", "ABABCABAB")) // 10（从索引10开始匹配）
    println(kmpSearch("AAAAABAAABA", "AAAA")) // 0（首次匹配在索引0）
    println(kmpSearch("ABCABCD", "XYZ")) // -1（无匹配）
}
```

**复杂度：**时间：预处理LPS为O(m)，匹配为O(n)，总O(m + n)（m为模式串长度，n为主串长度），空间：O(m)（存储LPS数组）。

2、线段树（基础构建+区间查询+单点更新）

**题目：**实现线段树数据结构，支持基于数组的构建、区间和查询、单点更新操作。

**核心思想：**线段树是一种二叉树，每个节点代表数组的一个区间，用于高效处理区间查询（如求和、最值）和单点更新，其结构特点：叶子节点对应数组单个元素，非叶子节点对应区间\[l, r\]，值为左子树\[l, mid\]与右子树\[mid+1, r\]的合并结果（如和）。

**步骤解析：**

**构建线段树：**递归划分区间，若l == r（叶子节点），值为数组元素，否则，计算mid = (l + r) / 2，构建左子树\[l, mid\]和右子树\[mid+1, r\]，当前节点值为左右子树值之和。

**区间查询：**若查询区间\[ql, qr\]完全覆盖当前节点区间\[l, r\]，返回当前节点值，若查询区间与当前节点区间无交集，返回0，否则，递归查询左、右子树，返回结果之和。

**单点更新：**若当前节点是叶子节点（l == r == index），更新值，否则，根据index在左/右子树，递归更新对应子树，再更新当前节点值（左右子树之和）。

**代码实现：**

```kotlin
class SegmentTree(private val data: IntArray) {
    private val n = data.size
    private val tree: IntArray // 线段树数组，大小通常为4*n
    init {
        tree = IntArray(4 * n)
        build(0, 0, n - 1)
    }
    // 构建线段树：node为当前节点索引，l/r为当前节点覆盖的区间
    private fun build(node: Int, l: Int, r: Int) {
        if (l == r) {
            tree[node] = data[l] // 叶子节点
            return
        }
        val mid = (l + r) / 2
        val leftNode = 2 * node + 1 // 左子节点索引
        val rightNode = 2 * node + 2 // 右子节点索引
        build(leftNode, l, mid)
        build(rightNode, mid + 1, r)
        tree[node] = tree[leftNode] + tree[rightNode] // 父节点值为左右和
    }
    // 区间查询：查询[ql, qr]的和
    fun query(ql: Int, qr: Int): Int {
        return query(0, 0, n - 1, ql, qr)
    }
    private fun query(node: Int, l: Int, r: Int, ql: Int, qr: Int): Int {
        if (qr < l || ql > r) return 0 // 无交集
        if (ql <= l && r <= qr) return tree[node] // 完全覆盖
        val mid = (l + r) / 2
        val leftSum = query(2 * node + 1, l, mid, ql, qr)
        val rightSum = query(2 * node + 2, mid + 1, r, ql, qr)
        return leftSum + rightSum
    }
    // 单点更新：将index位置的值更新为value
    fun update(index: Int, value: Int) {
        update(0, 0, n - 1, index, value)
    }
    private fun update(node: Int, l: Int, r: Int, index: Int, value: Int) {
        if (l == r) {
            tree[node] = value // 更新叶子节点
            return
        }
        val mid = (l + r) / 2
        if (index <= mid) {
            update(2 * node + 1, l, mid, index, value) // 更新左子树
        } else {
            update(2 * node + 2, mid + 1, r, index, value) // 更新右子树
        }
        tree[node] = tree[2 * node + 1] + tree[2 * node + 2] // 更新当前节点
    }
}
// 测试
fun main() {
    val data = intArrayOf(1, 3, 5, 7, 9, 11)
    val st = SegmentTree(data)
    println(st.query(1, 3)) // 3+5+7=15
    st.update(2, 10) // 将索引2（原5）更新为10
    println(st.query(1, 3)) // 3+10+7=20
}
```

**复杂度：**构建：O(n)（每个节点构建一次），查询/更新：O(log n)（树高为log n，递归深度为log n），空间：O(n)（线段树数组大小为4n）。

3、二叉搜索树的最近公共祖先（利用BST特性优化）

**题目：**给定二叉搜索树（BST）的两个节点p和q，找到它们的最近公共祖先（LCA）。BST特性：左子树所有节点值 < 根节点值，右子树所有节点值 > 根节点值。

**核心思想：**利用BST的有序性，无需递归遍历所有节点，可通过节点值与当前根节点值的比较直接定位LCA：若p和q的值均小于当前根节点值 → LCA在左子树，若p和q的值均大于当前根节点值 → LCA在右子树，否则（一个小于等于、一个大于等于） → 当前根节点即为LCA。

**代码实现：**

```kotlin
class TreeNode(val val: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
}
fun lowestCommonAncestorBST(root: TreeNode?, p: TreeNode?, q: TreeNode?): TreeNode? {
    var current = root
    while (current != null) {
        current.val.let { rootVal ->
            when {
                p!!.val < rootVal && q!!.val < rootVal ->
                    current = current.left // 均小于当前根，去左子树找
                p.val > rootVal && q.val > rootVal ->
                    current = current.right // 均大于当前根，去右子树找
                else ->
                    return current // 分属左右或其中一个是当前根，当前根即为LCA
            }
        }
    }
    return null
}
// 测试（BST：6->2,8->0,4,null,null->3,5）
fun main() {
    val root = TreeNode(6).apply {
        left = TreeNode(2).apply {
            left = TreeNode(0)
            right = TreeNode(4).apply {
                left = TreeNode(3)
                right = TreeNode(5)
            }
        }
        right = TreeNode(8)
    }
    val p = root.left // 2
    val q = root.right // 8
    println(lowestCommonAncestorBST(root, p, q)?.val) // 6（LCA是根）
    val p2 = root.left // 2
    val q2 = root.left?.right //4
    println(lowestCommonAncestorBST(root, p2, q2)?.val) // 2（LCA是2）
}
```

**复杂度：**时间：O(h)（h为BST高度，平均O(log n)，最坏O(n)），空间：O(1)（迭代实现，无递归栈）。

4、二叉树的序列化与反序列化（字符串与二叉树互转）

**题目：**设计算法将二叉树序列化为字符串，再将字符串反序列化为原二叉树（空节点需标记，确保结构唯一）。

**核心思想：**采用前序遍历进行序列化，空节点用特殊符号（如"null"）表示，节点间用分隔符（如,）分隔。反序列化时，按前序遍历顺序递归解析字符串，遇到"null"返回空节点。

**步骤解析：**

**序列化：**递归前序遍历：根节点 → 左子树 → 右子树，空节点添加"null"，非空节点添加值，用,拼接所有元素。

**反序列化：**将字符串按,分割为列表，用指针记录当前解析位置，递归解析：若当前元素为"null"，指针后移，返回null，否则，创建节点，指针后移，递归解析左子树和右子树。

**代码实现：**

```kotlin
class TreeNode(val val: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
}
// 序列化：二叉树 → 字符串
fun serialize(root: TreeNode?): String {
    val sb = StringBuilder()
    fun dfs(node: TreeNode?) {
        if (node == null) {
            sb.append("null,")
            return
        }
        sb.append("${node.val},")
        dfs(node.left)
        dfs(node.right)
    }
    dfs(root)
    return sb.toString().removeSuffix(",") // 移除最后一个逗号
}
// 反序列化：字符串 → 二叉树
fun deserialize(data: String): TreeNode? {
    val list = data.split(",").toMutableList()
    fun dfs(): TreeNode? {
        val first = list.removeFirst()
        if (first == "null") return null
        val node = TreeNode(first.toInt())
        node.left = dfs()
        node.right = dfs()
        return node
    }
    return if (data.isEmpty()) null else dfs()
}
// 测试
fun main() {
    // 树：1->2,3->null,null,4,5
    val root = TreeNode(1).apply {
        left = TreeNode(2)
        right = TreeNode(3).apply {
            left = TreeNode(4)
            right = TreeNode(5)
        }
    }
    val serialized = serialize(root)
    println(serialized) // "1,2,null,null,3,4,null,null,5,null,null"
    val deserialized = deserialize(serialized)
    println(serialize(deserialized)) // 与原序列化结果一致，验证反序列化正确
}
```

**复杂度：**序列化/反序列化：O(n)（n为节点数，每个节点处理一次），空间：O(n)（递归栈深度或存储列表）。

5、最长回文子序列（动态规划实现）

**题目：**给定字符串s，找到其中最长的回文子序列（子序列可不连续，如"bbbab"的最长回文子序列为"bbbb"，长度4）。

**核心思想：**动态规划（DP）定义dp\[i\]\[j\]为字符串s\[i..j\]（从索引i到j）的最长回文子序列长度。

**状态转移：**若s\[i\] == s\[j\]：dp\[i\]\[j\] = dp\[i+1\]\[j-1\] + 2（两端字符可构成回文，加上中间子序列长度），否则：dp\[i\]\[j\] = max(dp\[i+1\]\[j\], dp\[i\]\[j-1\])（取去掉左端点或右端点后的最长子序列）。

**基础case：**当i == j（单个字符）：dp\[i\]\[j\] = 1，当i > j（空串）：dp\[i\]\[j\] = 0。

**代码实现：**

```kotlin
fun longestPalindromeSubseq(s: String): Int {
    val n = s.length
    if (n == 0) return 0
    // dp[i][j]：s[i..j]的最长回文子序列长度
    val dp = Array(n) { IntArray(n) }
    // 填充长度为1的子串（i == j）
    for (i in 0 until n) {
        dp[i][i] = 1
    }
    // 按子串长度从2到n遍历（l为长度-1）
    for (l in 1 until n) {
        for (i in 0 until n - l) {
            val j = i + l // 子串终点索引
            if (s[i] == s[j]) {
                // 两端字符相同，加上中间子序列长度
                dp[i][j] = if (l == 1) 2 else dp[i + 1][j - 1] + 2
            } else {
                // 取去掉左或右后的最大值
                dp[i][j] = maxOf(dp[i + 1][j], dp[i][j - 1])
            }
        }
    }
    return dp[0][n - 1]
}
// 测试
fun main() {
    println(longestPalindromeSubseq("bbbab")) // 4（"bbbb"）
    println(longestPalindromeSubseq("cbbd")) // 2（"bb"）
    println(longestPalindromeSubseq("a")) // 1
}
```

**复杂度：**时间：O(n²)（双层循环遍历所有子串），空间：O(n²)（DP二维数组）。

**6、高级数据结构与字符串总结**

这5道题覆盖了高效字符串匹配、数据结构设计、树操作优化及动态规划的复杂应用：KMP算法：通过LPS数组避免主串回溯，将模式匹配时间从O(mn)降至O(m+n)，线段树：适用于频繁区间查询和单点更新场景，操作效率为O(log n)，BST的LCA：利用BST有序性，通过值比较直接定位LCA，优化遍历成本，二叉树序列化：前序遍历+特殊标记空节点，确保结构唯一可复现，最长回文子序列：DP通过子问题分解，求解不连续回文子序列的最大长度，掌握这些算法能有效提升处理字符串、树结构及区间问题的效率，是进阶算法能力的重要组成部分。

## 四：Android算法高级进阶总结

本文通过动态规划进阶、图论与高级搜索、高级数据结构与字符串三大模块的经典题目，系统梳理了算法进阶阶段的核心思维与实践技巧，核心要点可总结如下。

#### **一、各模块核心逻辑与技巧沉淀**

动态规划进阶：从线性到复杂结构，优化无处不在

核心思维：突破基础DP的线性约束，通过 “问题拆解” 将复杂场景转化为已知模型（如环形房屋拆分为两个线性问题），同时通过 “状态精细化”（如树形DP记录 “偷 / 不偷” 两种状态）处理依赖关系。

关键技巧：零钱兑换II通过 “按硬币顺序更新” 避免组合重复，最长递增子序列用 “贪心+二分” 将时间复杂度从 O (n²) 优化至 O (n log n)，正则表达式匹配通过二维DP覆盖.\*的复杂匹配逻辑，状态转移需全面考虑 “匹配 / 不匹配”“0 次 / 多次” 等所有情况。

应用场景：带约束的资源分配（环形、树形房屋偷窃）、序列匹配与转换（正则匹配、最长递增子序列）、组合计数（零钱兑换II）。

图论与高级搜索：处理复杂关系的核心工具集

核心思维：图是复杂关系的抽象表达，DFS/BFS是遍历图的基础手段，在此之上衍生出针对特定问题的优化算法，贪心思想赋能 Dijkstra 算法解决带权最短路径，入度管理支撑拓扑排序处理依赖调度，路径压缩与按秩合并让并查集成为高效管理连通性的 “利器”。

关键技巧：DFS/BFS 需注意 “访问标记” 避免重复，Dijkstra 算法依赖优先队列实现贪心选择，需处理边权非负的约束，拓扑排序（Kahn 算法）通过入度判断节点优先级，可同步检测图中是否有环，并查集的核心是 “路径压缩” 和 “按秩合并”，两者结合使其操作接近常数时间。

应用场景：网络路径规划（Dijkstra）、任务调度（拓扑排序）、社交网络分析（并查集）、连通性判断（DFS/BFS）。

高级数据结构与字符串：效率优化的关键载体

核心思维：高级数据结构的设计目标是优化特定操作的效率，字符串算法的核心是避免冗余计算。例如线段树将区间查询和单点更新从 O (n) 优化至 O (log n)，KMP 算法通过 LPS 数组避免主串回溯，将模式匹配从 O (mn) 降至 O (m+n)。

关键技巧：KMP算法的核心是LPS数组，需理解 “最长前缀 - 后缀匹配” 的逻辑，线段树的构建、查询、更新均依赖递归划分区间，需注意节点索引与区间的对应关系，BST的LCA问题无需遍历，利用 “左小右大” 的特性通过值比较直接定位，二叉树序列化需通过特殊标记（如 “null”）保留空节点，确保结构唯一可复现。

应用场景：数据检索（区间查询、字符串匹配）、结构转换（二叉树序列化）、高效更新（单点更新）、依赖定位（BST的LCA）。

#### **二、共性解题思维与避坑指南**

「问题转化」是核心：面对复杂问题（如环形房屋、正则匹配），先将其转化为已知的基础模型（线性DP、二维DP），再通过约束条件调整状态设计与转移逻辑。

「利用数据结构特性」提效：BST的有序性、图的邻接表存储、线段树的区间划分，这些特性是设计高效算法的关键，避免 “暴力遍历” 导致的低效。

「边界与细节」定成败：动态规划的初始状态（如DP\[0\]的定义）、图论中的访问标记与入度计算、字符串算法中的空节点 / 空串处理，这些细节直接决定算法的正确性，需重点关注。

「效率与空间的平衡」：动态规划可通过变量、一维数组优化空间，线段树、KMP 算法以少量空间开销换取时间效率，需根据题目约束（时间 / 空间复杂度要求）灵活选择。

#### **三、学习价值与后续拓展**

这三大模块是算法体系的 “进阶支柱”，掌握它们不仅能应对面试中的高难度题目，更能直接赋能工程实践，比如用拓扑排序处理项目依赖调度，用KMP算法实现高效的日志匹配，用线段树优化数据监控中的区间统计，用并查集管理分布式系统中的节点连通性。

后续可基于本文内容拓展学习：动态规划的终极优化（如状态压缩、斜率优化）、图论进阶（如 Floyd-Warshall 算法、最小生成树）、更复杂的高级数据结构（如红黑树、字典树）、回溯算法与动态规划的结合（如子集背包的进阶场景）。算法学习的本质是 “思维建模” 与 “持续实践”，建议结合本文题目反复打磨思路，同时尝试将这些算法应用到实际场景中，实现从 “会做” 到 “活用” 的跨越。
