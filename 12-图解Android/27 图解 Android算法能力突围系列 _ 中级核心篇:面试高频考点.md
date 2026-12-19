# Android算法能力突围系列 | 中级核心篇：面试高频考点

> 原文链接：https://mp.weixin.qq.com/s/bvXxyJQChKJ8em4faSkvnQ
> 公众号：图解Android开发
> 发布时间：2025-12-17

---

算法学习从基础数据结构过渡到进阶思维时，二叉树、动态规划、贪心与二分查找是绕不开的核心模块，它们分别代表了「树形结构处理」「重叠子问题优化」「高效决策与查询」三大核心能力，不仅是算法面试的高频考点，更广泛应用于实际开发中的复杂场景（如树形数据解析、资源分配、最优路径规划、高效检索等）。

二叉树作为树形结构的基础，其遍历（递归 / 迭代）是处理嵌套数据的核心逻辑，无论是Android中的视图树遍历，还是JSON嵌套结构解析，都离不开对二叉树遍历、深度/广度计算、对称性判断等操作的理解，动态规划则聚焦于「以空间换时间」，通过记录子问题的最优解，解决斐波那契数列、最大子数组和、零钱兑换等具有重叠子问题和最优子结构的问题，核心是找到清晰的「状态定义」与「转移方程」，贪心与二分查找则追求「高效决策」：贪心通过局部最优累积全局最优，快速解决资源分配、跳跃游戏等问题，二分查找则利用有序特性将查询效率从 O (n) 优化至 O (log n)，适用于各类有序场景的精准查询。

本文精选了多道经典题目，覆盖二叉树的遍历与特性判断、动态规划的基础与应用、贪心与二分查找的核心场景，每道题均提供清晰的解题思路、Kotlin实现及复杂度分析，无论你是希望夯实算法基础的初学者，还是需要梳理核心考点的面试备考者，都能通过本文系统掌握三大模块的解题思维，构建从「问题拆解」到「高效实现」的完整逻辑链，为后续学习更复杂的算法（如回溯、图论）奠定坚实基础。

## 知识点汇总：

![图片](assets/27-android-suanfanenglituweixilie-zhongjihexinpia/01-100001169.png)

## 一、二叉树与树结构

二叉树节点定义

首先定义二叉树节点类，后续题目均基于此类实现：

```kotlin
class TreeNode(val: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
}
```

### 1、二叉树前序遍历（递归+迭代）

题目：前序遍历二叉树（访问顺序：根节点 → 左子树 → 右子树），返回节点值的遍历序列。

递归实现：

思路：直接遵循前序规则，先访问根节点，再递归遍历左子树，最后递归遍历右子树。

```kotlin
// 递归前序遍历
fun preorderTraversalRecursive(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    fun dfs(node: TreeNode?) {
        if (node == null) return
        result.add(node.val) // 访问根
        dfs(node.left) // 左子树
        dfs(node.right) // 右子树
    }
    dfs(root)
    return result
}
```

迭代实现：

思路：用栈模拟递归过程：

1、根节点入栈。

2、弹出栈顶节点，访问其值。

3、先压右子树，再压左子树（栈是LIFO，确保左子树先被访问）。

4、重复步骤2-3，直到栈为空。

```kotlin
// 迭代前序遍历
fun preorderTraversalIterative(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    val stack = ArrayDeque<TreeNode>()
    root?.let { stack.push(it) } // 根节点入栈
    while (stack.isNotEmpty()) {
        val node = stack.pop()
        result.add(node.val) // 访问根
        // 右子树先入栈（后访问），左子树后入栈（先访问）
        node.right?.let { stack.push(it) }
        node.left?.let { stack.push(it) }
    }
    return result
}
```

测试：对于树1->null->2->3（1的右子树是2，2的左子树是3）：遍历结果为 \[1,2,3\]。

复杂度：

时间：O(n)（每个节点访问一次）。

空间：O(n)（递归栈或迭代栈最坏情况为n）。

### 2、二叉树中序遍历（递归+迭代）

题目：中序遍历二叉树（访问顺序：左子树 → 根节点 → 右子树）。

递归实现：

思路：先递归左子树，再访问根节点，最后递归右子树。

```kotlin
// 递归中序遍历
fun inorderTraversalRecursive(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    fun dfs(node: TreeNode?) {
        if (node == null) return
        dfs(node.left) // 左子树
        result.add(node.val) // 访问根
        dfs(node.right) // 右子树
    }
    dfs(root)
    return result
}
```

迭代实现：

思路：用栈记录未访问的节点，先遍历到最左节点，再回溯访问根和右子树：

1、从根节点开始，将所有左子树节点入栈。

2、弹出栈顶节点，访问其值。

3、以该节点的右子树为起点，重复步骤1（继续入栈左子树）。

4、直到栈为空且当前节点为null。

```kotlin
// 迭代中序遍历
fun inorderTraversalIterative(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    val stack = ArrayDeque<TreeNode>()
    var current = root
    while (current != null || stack.isNotEmpty()) {
        // 遍历到最左节点，全部入栈
        while (current != null) {
            stack.push(current)
            current = current.left
        }
        // 弹出最左节点（无左子树），访问根
        current = stack.pop()
        result.add(current.val)
        // 处理右子树
        current = current.right
    }
    return result
}
```

测试：对于树 1->null->2->3，遍历结果为 \[1,3,2\]。

复杂度：

时间：O(n)，空间：O(n)（同前序）。

### 3、二叉树后序遍历（递归+迭代）

题目：后序遍历二叉树（访问顺序：左子树 → 右子树 → 根节点）。

递归实现：

思路：先递归左子树，再递归右子树，最后访问根节点。

```kotlin
// 递归后序遍历
fun postorderTraversalRecursive(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    fun dfs(node: TreeNode?) {
        if (node == null) return
        dfs(node.left) // 左子树
        dfs(node.right) // 右子树
        result.add(node.val) // 访问根
    }
    dfs(root)
    return result
}
```

迭代实现：

思路：后序遍历可通过“前序遍历反转”实现（前序：根→左→右 → 调整为根→右→左 → 反转结果即为左→右→根）：

1、类似前序遍历，但先压左子树，再压右子树（确保右子树先被访问）。

2、收集结果后反转，得到后序序列。

```kotlin
// 迭代后序遍历（前序反转法）
fun postorderTraversalIterative(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    val stack = ArrayDeque<TreeNode>()
    root?.let { stack.push(it) }
    while (stack.isNotEmpty()) {
        val node = stack.pop()
        result.add(node.val) // 根节点先入结果（后续反转）
        // 先压左子树，再压右子树（确保右子树先被访问）
        node.left?.let { stack.push(it) }
        node.right?.let { stack.push(it) }
    }
    return result.reversed() // 反转得到后序
}
```

测试：对于树 1->null->2->3，遍历结果为 \[3,2,1\]。

复杂度：

时间：O(n)，空间：O(n)。

### 4、二叉树层序遍历（BFS，按层输出）

题目：按层遍历二叉树（从上到下，同一层节点从左到右），返回二维列表（每层一个子列表）。

思路：用广度优先搜索（BFS），通过队列控制分层：

1、根节点入队。

2、记录当前队列大小（即当前层的节点数）。

3、遍历当前层的所有节点，收集值，并将它们的左右子树入队。

4、重复步骤2-3，直到队列为空。

```kotlin
fun levelOrder(root: TreeNode?): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    if (root == null) return result
    val queue = ArrayDeque<TreeNode>()
    queue.add(root)
    while (queue.isNotEmpty()) {
        val levelSize = queue.size // 当前层的节点数
        val level = mutableListOf<Int>()
        // 遍历当前层所有节点
        repeat(levelSize) {
            val node = queue.removeFirst()
            level.add(node.val)
            // 左右子树入队（下一层）
            node.left?.let { queue.add(it) }
            node.right?.let { queue.add(it) }
        }
        result.add(level)
    }
    return result
}
```

测试：对于树 3->9,20->null,null,15,7（3的左右是9和20，20的左右是15和7），输出 \[\[3\], \[9,20\], \[15,7\]\]。

复杂度：

时间：O(n)（每个节点入队/出队一次）。

空间：O(n)（队列最多存储一层节点，最坏为n/2）。

### 5、二叉树最大深度（根到叶子的最长路径）

题目：二叉树的深度是根节点到最远叶子节点的最长路径上的节点数，求最大深度。

递归实现：

思路：树的最大深度 = 1 + 左右子树的最大深度（叶子节点深度为1）。

```kotlin
fun maxDepthRecursive(root: TreeNode?): Int {
    if (root == null) return 0 // 空节点深度0
    return 1 + maxOf(maxDepthRecursive(root.left), maxDepthRecursive(root.right))
}
```

迭代实现（层序遍历）：

思路：层序遍历的层数即为最大深度。

```kotlin
fun maxDepthIterative(root: TreeNode?): Int {
    if (root == null) return 0
    var depth = 0
    val queue = ArrayDeque<TreeNode>()
    queue.add(root)
    while (queue.isNotEmpty()) {
        depth++ // 每遍历一层，深度+1
        val levelSize = queue.size
        repeat(levelSize) {
            val node = queue.removeFirst()
            node.left?.let { queue.add(it) }
            node.right?.let { queue.add(it) }
        }
    }
    return depth
}
```

测试：对于树 3->9,20->null,null,15,7，最大深度为3。

复杂度：

时间：O(n)，空间：O(n)（递归栈或队列）。

### 6、二叉树最小深度（根到叶子的最短路径）

题目：最小深度是根节点到最近叶子节点的最短路径上的节点数（叶子节点是左右子树都为空的节点）。

递归实现：

思路：

1、若节点为空，深度0。

2、若左子树为空，最小深度 = 1 + 右子树最小深度。

3、若右子树为空，最小深度 = 1 + 左子树最小深度。

4、否则，1 + min(左子树深度, 右子树深度)。

```kotlin
fun minDepthRecursive(root: TreeNode?): Int {
    if (root == null) return 0
    // 左子树为空，只能走右子树
    if (root.left == null) return 1 + minDepthRecursive(root.right)
    // 右子树为空，只能走左子树
    if (root.right == null) return 1 + minDepthRecursive(root.left)
    // 左右都非空，取较小值
    return 1 + minOf(minDepthRecursive(root.left), minDepthRecursive(root.right))
}
```

迭代实现（层序遍历）：

思路：层序遍历中，第一个遇到的叶子节点所在的层数即为最小深度。

```kotlin
fun minDepthIterative(root: TreeNode?): Int {
    if (root == null) return 0
    var depth = 0
    val queue = ArrayDeque<TreeNode>()
    queue.add(root)
    while (queue.isNotEmpty()) {
        depth++
        val levelSize = queue.size
        repeat(levelSize) {
            val node = queue.removeFirst()
            // 找到第一个叶子节点，直接返回当前深度
            if (node.left == null && node.right == null) {
                return depth
            }
            node.left?.let { queue.add(it) }
            node.right?.let { queue.add(it) }
        }
    }
    return depth
}
```

测试：对于树 3->9,20->null,null,15,7，最小深度为 2（3→9）。

复杂度：时间：O(n)，空间：O(n)。

### 7、判断二叉树是否对称（镜像对称）

题目：判断二叉树是否中心对称（左子树与右子树镜像，即左子树的左=右子树的右，左子树的右=右子树的左）。

递归实现：

思路：定义辅助函数比较两个节点是否对称：

1、若两节点都为空，对称。

2、若一个为空一个非空，不对称。

3、若值不相等，不对称。

4、递归比较：左节点的左 vs 右节点的右，且左节点的右 vs 右节点的左。

```kotlin
fun isSymmetricRecursive(root: TreeNode?): Boolean {
    fun isMirror(a: TreeNode?, b: TreeNode?): Boolean {
        if (a == null && b == null) return true
        if (a == null || b == null) return false
        return a.val == b.val
                && isMirror(a.left, b.right)
                && isMirror(a.right, b.left)
    }
    return isMirror(root?.left, root?.right)
}
```

迭代实现：

思路：用队列成对存储节点，每次取出两个节点比较，再按对称顺序入队：

1、根的左右节点入队。

2、每次取出两个节点（a和b），比较是否对称。

3、将a的左与b的右入队，a的右与b的左入队（保持对称顺序）。

4、重复直到队列为空。

```kotlin
fun isSymmetricIterative(root: TreeNode?): Boolean {
    if (root == null) return true
    val queue = ArrayDeque<TreeNode?>()
    queue.add(root.left)
    queue.add(root.right)
    while (queue.isNotEmpty()) {
        val a = queue.removeFirst()
        val b = queue.removeFirst()
        if (a == null && b == null) continue
        if (a == null || b == null) return false
        if (a.val != b.val) return false
        // 对称入队：a左与b右，a右与b左
        queue.add(a.left)
        queue.add(b.right)
        queue.add(a.right)
        queue.add(b.left)
    }
    return true
}
```

测试：对称树 1->2,2->3,4,4,3 → 返回 true，非对称树 1->2,2->null,3,null,3 → 返回false。

复杂度：

时间：O(n)（每个节点比较一次）。

空间：O(n)（递归栈或队列）。

### 8、判断二叉树是否平衡（左右子树高度差≤1）

题目：平衡二叉树是指每个节点的左右两个子树的高度差的绝对值不超过1。

递归实现（后序遍历优化）：

思路：计算高度的同时检查是否平衡：

1、若子树不平衡，返回-1（标记不平衡）。

2、否则返回子树的实际高度。

3、根节点的左右子树高度差≤1则平衡。

```kotlin
fun isBalanced(root: TreeNode?): Boolean {
    // 辅助函数：返回子树高度，若不平衡返回-1
    fun getHeight(node: TreeNode?): Int {
        if (node == null) return 0
        val leftHeight = getHeight(node.left)
        if (leftHeight == -1) return -1 // 左子树不平衡
        val rightHeight = getHeight(node.right)
        if (rightHeight == -1) return -1 // 右子树不平衡
        // 高度差超过1，标记不平衡
        if (kotlin.math.abs(leftHeight - rightHeight) > 1) return -1
        return 1 + maxOf(leftHeight, rightHeight)
    }
    return getHeight(root) != -1
}
```

测试：平衡树 3->9,20->null,null,15,7 → 返回true，不平衡树 1->2->3->4,null,null,null,4 → 返回false。

复杂度：

时间：O(n)（每个节点访问一次）。

空间：O(n)（递归栈深度）。

### 9、二叉树的最近公共祖先

题目：给定二叉树的两个节点p和q，找到它们的最近公共祖先（LCA，即最深的同时是p和q祖先的节点）。

思路：递归遍历，利用二叉树的特性：

1、若当前节点是p或q，返回当前节点（自身是自己的祖先）。

2、递归左子树，得到左结果left，递归右子树，得到右结果right。

3、若left和right都不为空，当前节点是LCA。

4、若left为空，LCA在右子树（返回right），反之返回left。

```kotlin
fun lowestCommonAncestor(root: TreeNode?, p: TreeNode?, q: TreeNode?): TreeNode? {
    if (root == null || root == p || root == q) return root
    val left = lowestCommonAncestor(root.left, p, q)
    val right = lowestCommonAncestor(root.right, p, q)
    // 左右都找到，当前节点是LCA
    if (left != null && right != null) return root
    // 只在左/右找到，返回对应结果
    return left ?: right
}
```

测试：对于树 3->5,1->6,2,0,8->null,null,7,4，p=5，q=1 → LCA是3，p=5，q=4 → LCA是5。

复杂度：时间：O(n)，空间：O(n)（递归栈深度）。

### 10、将有序数组转为平衡二叉搜索树（BST）

题目：将升序数组转换为高度平衡的二叉搜索树（BST的中序遍历是升序，平衡指左右子树高度差≤1）。

思路：平衡BST的根节点应是数组的中间元素（确保左右子树大小相近）：

1、取数组中间元素作为根节点。

2、左子树由中间元素左侧的子数组构建。

3、右子树由中间元素右侧的子数组构建。

4、递归执行，直到子数组为空。

```kotlin
fun sortedArrayToBST(nums: IntArray): TreeNode? {
    fun build(start: Int, end: Int): TreeNode? {
        if (start > end) return null // 子数组为空
        val mid = (start + end) / 2 // 中间元素作为根
        val node = TreeNode(nums[mid])
        node.left = build(start, mid - 1) // 左子树
        node.right = build(mid + 1, end) // 右子树
        return node
    }
    return build(0, nums.lastIndex)
}
```

测试：对于数组 \[-10,-3,0,5,9\] → 构建的BST根为0，左子树根为-3（左-10），右子树根为9（左5）。

复杂度：

时间：O(n)（每个元素作为节点构建一次）。

空间：O(log n)（递归栈深度，平衡树的高度为log n）。

11、二叉树与树结构总结

二叉树算法的核心是遍历与递归，重点掌握：前/中/后序遍历：递归直观，迭代需用栈模拟（注意节点入栈顺序），层序遍历：BFS+队列控制分层，适合求深度、按层处理，对称性/平衡性判断：通过递归比较左右子树的特性，最近公共祖先：利用递归回溯，根据左右子树的返回结果判断，有序数组转平衡BST：选中间元素为根，递归构建左右子树，确保平衡，这些操作是处理二叉树问题的基础，在Android开发中常用于解析树形结构数据（如JSON嵌套结构、视图树遍历）。

## 二：动态规划基础

### 1、斐波那契数列（迭代优化，避免重复计算）

题目：求斐波那契数列的第n项（F(0)=0，F(1)=1，F(n)=F(n-1)+F(n-2)），要求避免递归的重复计算。

思路：递归解法会重复计算大量子问题（如F(5)需计算F(4)和F(3)，F(4)又需计算F(3)和F(2)，F(3)被重复计算），迭代优化：用变量保存前两项的值，从F(2)开始迭代计算，仅需O(1)空间。

代码实现：

```kotlin
fun fib(n: Int): Int {
    if (n <= 1) return n // 基础 case：F(0)=0，F(1)=1
    var a = 0 // F(0)
    var b = 1 // F(1)
    for (i in 2..n) {
        val c = a + b // F(i) = F(i-1) + F(i-2)
        a = b // 更新 F(i-2) 为 F(i-1)
        b = c // 更新 F(i-1) 为 F(i)
    }
    return b
}
// 测试
fun main() {
    println(fib(5)) // 5（0,1,1,2,3,5）
    println(fib(10)) // 55
}
```

复杂度： 时间复杂度：O(n)（仅遍历一次），空间复杂度：O(1)（仅用3个变量）。

### 2、爬楼梯（一次1/2阶，求爬法数）

题目：楼梯有n阶，每次可以爬1或2阶，求到达楼顶的不同爬法数。

思路：设dp\[i\]为到达第i阶的爬法数，到达第i阶的最后一步只能是：从i-1阶爬1阶，或从i-2阶爬2阶，因此dp\[i\] = dp\[i-1\] + dp\[i-2\]，基础 case：dp\[1\]=1（1阶只有1种），dp\[2\]=2（1+1或2），优化：无需数组，用变量保存前两项（同斐波那契）。

代码实现：

```kotlin
fun climbStairs(n: Int): Int {
    if (n <= 2) return n
    var a = 1 // dp[1]
    var b = 2 // dp[2]
    for (i in 3..n) {
        val c = a + b // dp[i] = dp[i-1] + dp[i-2]
        a = b
        b = c
    }
    return b
}
// 测试
fun main() {
    println(climbStairs(3)) // 3（1+1+1, 1+2, 2+1）
    println(climbStairs(4)) // 5
}
```

复杂度：时间：O(n)，空间：O(1)。

### 3、最大子数组和（Kadane算法）

题目：给定整数数组nums，找到具有最大和的连续子数组（子数组最少包含一个元素），返回其最大和。

思路：Kadane算法核心：遍历数组时，维护「当前子数组的最大和」，若当前和加上当前元素后反而变小，则重置当前和为当前元素（相当于从当前元素重新开始计算子数组），设currentSum为当前子数组的和，maxSum为全局最大和，遍历数组：currentSum = max(nums\[i\], currentSum + nums\[i\])，同时更新maxSum。

代码实现：

```kotlin
fun maxSubArray(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    var currentSum = nums[0]
    var maxSum = nums[0]
    for (i in 1 until nums.size) {
        // 要么将当前元素加入子数组，要么从当前元素重新开始
        currentSum = maxOf(nums[i], currentSum + nums[i])
        // 更新全局最大和
        maxSum = maxOf(maxSum, currentSum)
    }
    return maxSum
}
// 测试
fun main() {
    println(maxSubArray(intArrayOf(-2,1,-3,4,-1,2,1,-5,4))) // 6（子数组[4,-1,2,1]）
    println(maxSubArray(intArrayOf(1))) // 1
}
```

复杂度：时间：O(n)（一次遍历），空间：O(1)。

### 4、打家劫舍（一排房屋，不偷相邻，求最大金额）

题目：一排房屋，每个房屋有一定金额，不能偷相邻的房屋，求能偷到的最大金额。

思路：设dp\[i\]为前i个房屋的最大金额，对于第i个房屋：不偷：dp\[i\] = dp\[i-1\]，偷：dp\[i\] = dp\[i-2\] + nums\[i-1\]（数组索引从0开始，i-1对应第i个房屋），因此dp\[i\] = max(dp\[i-1\], dp\[i-2\] + nums\[i-1\])，基础 case：dp\[0\]=0（0个房屋），dp\[1\]=nums\[0\]（1个房屋），优化：用变量保存dp\[i-1\]和dp\[i-2\]，O(1)空间。

代码实现：

```kotlin
fun rob(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    if (nums.size == 1) return nums[0]
    var prevPrev = nums[0] // dp[1]
    var prev = maxOf(nums[0], nums[1]) // dp[2]
    for (i in 2 until nums.size) {
        val current = maxOf(prev, prevPrev + nums[i]) // dp[i+1]
        prevPrev = prev
        prev = current
    }
    return prev
}
// 测试
fun main() {
    println(rob(intArrayOf(1,2,3,1))) // 4（偷1和3）
    println(rob(intArrayOf(2,7,9,3,1))) // 12（偷2、9、1）
}
```

复杂度：时间：O(n)，空间：O(1)。

### 5、最小路径和（二维网格，左上到右下，只能右/下）

题目：m x n网格，每个格子有非负整数，从左上角到右下角，只能向右或向下移动，求路径上的最小数字和。

思路：设dp\[i\]\[j\]为到达(i,j)的最小路径和，转移方程：dp\[i\]\[j\] = grid\[i\]\[j\] + min(dp\[i-1\]\[j\], dp\[i\]\[j-1\])（从上方或左方来），边界处理： 第一行（i=0）：只能从左方来，dp\[0\]\[j\] = grid\[0\]\[j\] + dp\[0\]\[j-1\]，第一列（j=0）：只能从上方来，dp\[i\]\[0\] = grid\[i\]\[0\] + dp\[i-1\]\[0\]，优化：直接修改原网格（若允许），节省空间。

代码实现：

```kotlin
fun minPathSum(grid: Array<IntArray>): Int {
    val m = grid.size
    val n = grid[0].size
    // 初始化第一行
    for (j in 1 until n) {
        grid[0][j] += grid[0][j-1]
    }
    // 初始化第一列
    for (i in 1 until m) {
        grid[i][0] += grid[i-1][0]
    }
    // 填充其他格子
    for (i in 1 until m) {
        for (j in 1 until n) {
            grid[i][j] += minOf(grid[i-1][j], grid[i][j-1])
        }
    }
    return grid[m-1][n-1]
}
// 测试
fun main() {
    val grid = arrayOf(
        intArrayOf(1,3,1),
        intArrayOf(1,5,1),
        intArrayOf(4,2,1)
    )
    println(minPathSum(grid)) // 7（1→3→1→1→1 或 1→1→4→2→1，和为7）
}
```

复杂度：时间：O(m\*n)（遍历所有格子），空间：O(1)（原地修改网格）。

### 6、最长递增子序列（O(n²)方法）

题目：给定整数数组，求最长递增子序列（子序列元素递增，不一定连续）的长度。

思路：设dp\[i\]为以nums\[i\]结尾的最长递增子序列长度，对于每个i，遍历j < i：若nums\[j\] < nums\[i\]，则dp\[i\] = max(dp\[i\], dp\[j\] + 1)（nums\[i\]可接在nums\[j\]后面），基础 case：dp\[i\] = 1（每个元素自身是长度为1的子序列），结果为dp数组的最大值。

代码实现：

```kotlin
fun lengthOfLIS(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    val dp = IntArray(nums.size) { 1 } // 初始化每个元素自身长度为1
    var maxLen = 1
    for (i in nums.indices) {
        for (j in 0 until i) {
            if (nums[j] < nums[i]) {
                dp[i] = maxOf(dp[i], dp[j] + 1)
            }
        }
        maxLen = maxOf(maxLen, dp[i])
    }
    return maxLen
}
// 测试
fun main() {
    println(lengthOfLIS(intArrayOf(10,9,2,5,3,7,101,18))) // 4（如[2,3,7,101]）
}
```

复杂度：时间：O(n²)（双层循环），空间：O(n)（dp数组）。

### 7、最长公共子序列（如"abcde"和"ace"返回3）

题目：给定两个字符串text1和text2，求最长公共子序列（子序列可非连续，但顺序一致）的长度。

思路：设dp\[i\]\[j\]为text1\[0..i-1\]和text2\[0..j-1\]的最长公共子序列长度，转移方程：若text1\[i-1\] == text2\[j-1\]（当前字符相同）：dp\[i\]\[j\] = dp\[i-1\]\[j-1\] + 1，否则：dp\[i\]\[j\] = max(dp\[i-1\]\[j\], dp\[i\]\[j-1\])（取去掉text1最后一个或text2最后一个的最大值），基础 case：dp\[0\]\[j\] = 0，dp\[i\]\[0\] = 0（空字符串与任何字符串的公共子序列长度为0）。

代码实现：

```kotlin
fun longestCommonSubsequence(text1: String, text2: String): Int {
    val m = text1.length
    val n = text2.length
    // dp[i][j] 表示text1前i个和text2前j个的LCS长度
    val dp = Array(m + 1) { IntArray(n + 1) }
    for (i in 1..m) {
        for (j in 1..n) {
            if (text1[i-1] == text2[j-1]) {
                dp[i][j] = dp[i-1][j-1] + 1
            } else {
                dp[i][j] = maxOf(dp[i-1][j], dp[i][j-1])
            }
        }
    }
    return dp[m][n]
}
// 测试
fun main() {
    println(longestCommonSubsequence("abcde", "ace")) // 3（"ace"）
    println(longestCommonSubsequence("abc", "def")) // 0
}
```

复杂度：时间：O(m\*n)（双层循环），空间：O(m\*n)（dp二维数组，可优化为O(min(m,n))）。

### 8、零钱兑换（最少硬币数，如coins=\[1,2,5\], amount=11返回3）

题目：给定硬币面额coins和总金额amount，求组成总金额的最少硬币数（硬币可重复使用，若无法组成返回-1）。

思路：设dp\[i\]为组成金额i的最少硬币数，初始化：dp\[0\] = 0（0金额需0硬币），其他dp\[i\] = 无穷大（初始不可达），转移方程：对于每个金额i和硬币c，若c <= i，则dp\[i\] = min(dp\[i\], dp\[i - c\] + 1)，结果：若dp\[amount\]仍为无穷大，返回-1，否则返回dp\[amount\]。

代码实现：

```kotlin
fun coinChange(coins: IntArray, amount: Int): Int {
    if (amount == 0) return 0
    val max = amount + 1 // 用amount+1表示无穷大（最多需要amount个1元硬币）
    val dp = IntArray(amount + 1) { max }
    dp[0] = 0 // 基础 case
    for (i in 1..amount) {
        for (c in coins) {
            if (c <= i) { // 硬币面额不超过当前金额
                dp[i] = minOf(dp[i], dp[i - c] + 1)
            }
        }
    }
    return if (dp[amount] == max) -1 else dp[amount]
}
// 测试
fun main() {
    println(coinChange(intArrayOf(1,2,5), 11)) // 3（5+5+1 或 5+2*3）
    println(coinChange(intArrayOf(2), 3)) // -1（无法组成）
}
```

复杂度：时间：O(amount \* k)（k为硬币种类数），空间：O(amount)（dp数组）。

### 9、不同路径（二维网格，只能右/下，求路径数）

题目：m x n网格，从左上角到右下角，只能向右或向下移动，求不同路径的总数。

思路：设dp\[i\]\[j\]为到达(i,j)的路径数，转移方程：dp\[i\]\[j\] = dp\[i-1\]\[j\] + dp\[i\]\[j-1\]（从上方或左方来），边界处理：第一行（i=0）：只能从左方来，dp\[0\]\[j\] = 1，第一列（j=0）：只能从上方来，dp\[i\]\[0\] = 1，优化：用一维数组dp\[j\]，每次更新时dp\[j\] += dp\[j-1\]（复用空间）。

代码实现：

```kotlin
fun uniquePaths(m: Int, n: Int): Int {
    // 一维DP优化：dp[j] 表示当前行第j列的路径数
    val dp = IntArray(n) { 1 } // 第一行全为1
    for (i in 1 until m) { // 从第二行开始
        for (j in 1 until n) { // 从第二列开始
            dp[j] += dp[j-1] // 当前路径数 = 上方（dp[j]未更新前） + 左方（dp[j-1]）
        }
    }
    return dp[n-1]
}
// 测试
fun main() {
    println(uniquePaths(3, 7)) // 28
    println(uniquePaths(3, 2)) // 3
}
```

复杂度：时间：O(m\*n)，空间：O(n)（一维数组优化后）。

### 10、分割等和子集（判断数组能否分两部分和相等）

题目：给定非空数组，判断能否将其分割成两个子集，使两部分的和相等。

思路：转化为「子集和问题」：总sum必须为偶数（否则不可能），目标是判断是否存在子集和为sum/2，设dp\[i\]为布尔值，表示能否组成和为i的子集，初始化：dp\[0\] = true（0和可组成），遍历数组，对每个数字num，从target（sum/2）倒序更新dp：若dp\[i - num\]为true，则dp\[i\] = true（避免重复使用当前数字）。

代码实现：

```kotlin
fun canPartition(nums: IntArray): Boolean {
    val sum = nums.sum()
    if (sum % 2 != 0) return false // 总和为奇数，不可能分割
    val target = sum / 2
    val dp = BooleanArray(target + 1)
    dp[0] = true // 基础 case：和为0可组成
    for (num in nums) {
        // 倒序更新，避免重复使用当前num
        for (i in target downTo num) {
            dp[i] = dp[i] || dp[i - num]
        }
    }
    return dp[target]
}
// 测试
fun main() {
    println(canPartition(intArrayOf(1,5,11,5))) // true（[1,5,5]和[11]，和均为11）
    println(canPartition(intArrayOf(1,2,3,5))) // false（总和11，无法分割）
}
```

复杂度：时间：O(n \* target)（n为数组长度，target为sum/2），空间：O(target)（dp数组）。

### 11、动态规划基础总结

动态规划的核心是「状态定义」与「转移方程」，以上题目覆盖了DP的经典场景：基础DP（斐波那契、爬楼梯）：用变量优化空间，避免重复计算，线性DP（最大子数组和、打家劫舍）：一维状态，依赖前序结果，二维DP（最小路径和、最长公共子序列）：二维状态，处理双变量依赖，背包问题（零钱兑换、分割等和子集）：通过倒序更新避免重复选择，优化空间，掌握这些问题的思路，能有效解决各类DP问题，核心在于找到子问题的依赖关系，并用状态表记录中间结果。

## 三：贪心与二分查找

### 1、标准二分查找（有序无重复数组找目标值）

题目：在升序无重复元素的数组中，查找目标值的索引，若不存在返回-1。

思路：二分查找的核心是「缩小区间」：初始化左指针left=0，右指针right=nums.lastIndex，计算中间索引mid = (left + right) / 2，比较nums\[mid\]与目标值：若nums\[mid\] == target，返回mid，若nums\[mid\] < target，目标在右半区间，left = mid + 1，若nums\[mid\] > target，目标在左半区间，right = mid - 1，若left > right仍未找到，返回-1。

代码实现：

```kotlin
fun search(nums: IntArray, target: Int): Int {
    var left = 0
    var right = nums.lastIndex
    while (left <= right) {
        val mid = left + (right - left) / 2 // 避免(left+right)溢出
        when {
            nums[mid] == target -> return mid
            nums[mid] < target -> left = mid + 1
            else -> right = mid - 1
        }
    }
    return -1
}
// 测试
fun main() {
    println(search(intArrayOf(-1,0,3,5,9,12), 9)) // 4
    println(search(intArrayOf(-1,0,3,5,9,12), 2)) // -1
}
```

复杂度：时间：O(log n)（每次缩小区间一半），空间：O(1)。

### 2、二分查找：找第一个≥目标值的元素索引

题目：在升序数组中，找到第一个大于或等于目标值的元素索引（若所有元素都小于目标，返回数组长度）。

思路：核心是「找到最小的满足nums\[i\] ≥ target的i」：

1、初始化left=0，right=nums.size（注意右边界为数组长度，应对所有元素小于目标的情况）。

2、计算mid，若nums\[mid\] ≥ target，说明目标可能在左半区间（包括mid），收缩右边界right=mid。

3、若nums\[mid\] < target，目标在右半区间，left=mid + 1。

4、循环结束后，left即为第一个≥目标值的索引。

代码实现：

```kotlin
fun findFirstGe(nums: IntArray, target: Int): Int {
    var left = 0
    var right = nums.size // 右边界为数组长度
    while (left < right) {
        val mid = left + (right - left) / 2
        if (nums[mid] >= target) {
            right = mid // 可能是候选，继续向左找更小的索引
        } else {
            left = mid + 1 // 太小，向右找
        }
    }
    return left
}
// 测试
fun main() {
    println(findFirstGe(intArrayOf(1,3,5,6), 5)) // 2（第一个≥5的是索引2）
    println(findFirstGe(intArrayOf(1,3,5,6), 2)) // 1（第一个≥2的是3，索引1）
    println(findFirstGe(intArrayOf(1,3,5,6), 7)) // 4（所有元素都小于7）
}
```

复杂度：时间：O(log n)，空间：O(1)。

### 3、二分查找：找最后一个≤目标值的元素索引

题目：在升序数组中，找到最后一个小于或等于目标值的元素索引（若所有元素都大于目标，返回-1）。

思路：核心是「找到最大的满足nums\[i\] ≤ target的i」：

1、初始化left=0，right=nums.lastIndex。

2、计算mid，若nums\[mid\] ≤ target，说明目标可能在右半区间（包括mid），收缩左边界left=mid。

3、若nums\[mid\] > target，目标在左半区间，right=mid - 1。

4、循环条件为left < right，且mid计算时向上取整（left + (right - left + 1)/2），避免死循环。

5、循环结束后，若nums\[left\] ≤ target返回left，否则返回-1。

代码实现：

```kotlin
fun findLastLe(nums: IntArray, target: Int): Int {
    var left = 0
    var right = nums.lastIndex
    while (left < right) {
        val mid = left + (right - left + 1) / 2 // 向上取整，避免死循环
        if (nums[mid] <= target) {
            left = mid // 可能是候选，继续向右找更大的索引
        } else {
            right = mid - 1 // 太大，向左找
        }
    }
    return if (nums[left] <= target) left else -1
}
// 测试
fun main() {
    println(findLastLe(intArrayOf(1,3,5,6), 5)) // 2（最后一个≤5的是5，索引2）
    println(findLastLe(intArrayOf(1,3,5,6), 4)) // 1（最后一个≤4的是3，索引1）
    println(findLastLe(intArrayOf(1,3,5,6), 0)) // -1（所有元素都大于0）
}
```

复杂度：时间：O(log n)，空间：O(1)。

### 4、分发饼干（饼干尺寸≥孩子需求，求最多满足数）

题目：每个孩子有一个需求值g\[i\]，每个饼干有一个尺寸s\[j\]，若s\[j\] ≥ g\[i\]，则饼干可满足孩子。求最多能满足的孩子数量。

思路：贪心策略：用最小的能满足孩子的饼干去满足该孩子，最大化剩余饼干的利用率：

1、排序孩子需求数组g和饼干尺寸数组s。

2、双指针i（孩子）和j（饼干），初始均为0。

3、若s\[j\] ≥ g\[i\]，则满足该孩子（count++），双指针均后移。

4、否则，饼干太小，仅移动饼干指针j。

5、遍历结束后，count即为结果。

代码实现：

```kotlin
fun findContentChildren(g: IntArray, s: IntArray): Int {
    g.sort()
    s.sort()
    var i = 0 // 孩子指针
    var j = 0 // 饼干指针
    var count = 0
    while (i < g.size && j < s.size) {
        if (s[j] >= g[i]) {
            // 满足当前孩子
            count++
            i++
            j++
        } else {
            // 饼干太小，换更大的
            j++
        }
    }
    return count
}
// 测试
fun main() {
    println(findContentChildren(intArrayOf(1,2,3), intArrayOf(1,1))) // 1（仅满足第一个孩子）
    println(findContentChildren(intArrayOf(1,2), intArrayOf(1,2,3))) // 2（满足两个孩子）
}
```

复杂度：时间：O(m log m + n log n)（排序耗时，m、n为数组长度），空间：O(1)（忽略排序的栈空间）。

### 5、买卖股票的最佳时机（只能买卖一次，求最大利润）

题目：给定股票价格数组prices，只能买入一次再卖出一次，求最大利润（若利润为负则不交易，返回0）。

思路： 核心是「找到最低买入价和之后的最高卖出价」：

1、记录遍历过程中的「最低价格」minPrice（初始为第一个元素）。

2、计算当前价格prices\[i\]与minPrice的利润，更新「最大利润」maxProfit。

3、若当前价格低于minPrice，更新minPrice。

4、遍历结束后，maxProfit即为结果（若为负则返回0）。

代码实现：

```kotlin
fun maxProfit(prices: IntArray): Int {
    if (prices.size < 2) return 0
    var minPrice = prices[0]
    var maxProfit = 0
    for (i in 1 until prices.size) {
        // 计算当前利润
        val profit = prices[i] - minPrice
        if (profit > maxProfit) {
            maxProfit = profit
        }
        // 更新最低价格
        if (prices[i] < minPrice) {
            minPrice = prices[i]
        }
    }
    return maxProfit
}
// 测试
fun main() {
    println(maxProfit(intArrayOf(7,1,5,3,6,4))) // 5（1买入，6卖出）
    println(maxProfit(intArrayOf(7,6,4,3,1))) // 0（无利润）
}
```

复杂度：时间：O(n)（一次遍历），空间：O(1)。

### 6、买卖股票的最佳时机II（可买卖多次，求最大利润）

题目：可多次买卖股票（多次买入卖出，但需先卖出再买入），求最大利润。

思路：贪心策略：只要后一天价格高于前一天，就前一天买入、后一天卖出，累加所有正利润：

1、遍历价格数组，计算当天与前一天的差价。

2、若差价为正，加入总利润。

3、遍历结束后，总利润即为结果。

代码实现：

```kotlin
fun maxProfitII(prices: IntArray): Int {
    if (prices.size < 2) return 0
    var totalProfit = 0
    for (i in 1 until prices.size) {
        // 累加正差价
        val diff = prices[i] - prices[i-1]
        if (diff > 0) {
            totalProfit += diff
        }
    }
    return totalProfit
}
// 测试
fun main() {
    println(maxProfitII(intArrayOf(7,1,5,3,6,4))) // 7（1→5赚4，3→6赚3，共7）
    println(maxProfitII(intArrayOf(1,2,3,4,5))) // 4（1→2→3→4→5，累计4）
}
```

复杂度：时间：O(n)，空间：O(1)。

### 7、跳跃游戏（判断能否到达最后一个位置）

题目：数组nums中，nums\[i\]表示从位置i能跳的最大长度，判断能否从位置0到达最后一个位置。

思路：贪心策略：记录「最远可达位置」，若遍历过程中能覆盖最后一个位置则返回true：

1、初始化maxReach = 0（当前能到达的最远位置）。

2、遍历每个位置i：若i > maxReach，说明当前位置不可达，返回false，更新maxReach = max(maxReach, i + nums\[i\])，若maxReach >= nums.lastIndex，返回true。

3、遍历结束后，返回maxReach >= nums.lastIndex。

代码实现：

```kotlin
fun canJump(nums: IntArray): Boolean {
    var maxReach = 0
    for (i in nums.indices) {
        if (i > maxReach) return false // 当前位置不可达
        maxReach = maxOf(maxReach, i + nums[i])
        if (maxReach >= nums.lastIndex) return true // 已覆盖终点
    }
    return maxReach >= nums.lastIndex
}
// 测试
fun main() {
    println(canJump(intArrayOf(2,3,1,1,4))) // true（0→1→4）
    println(canJump(intArrayOf(3,2,1,0,4))) // false（最远到3，无法到4）
}
```

复杂度：时间：O(n)，空间：O(1)。

### 8、跳跃游戏II（最少跳跃次数到终点）

题目：同上题，求到达最后一个位置的最少跳跃次数（假设一定能到达）。

思路：贪心策略：记录「当前跳跃的最大范围」和「下一次跳跃的最大范围」，每次到达当前范围终点时跳跃次数加1：

1、初始化currentEnd = 0（当前跳跃能到达的终点）、nextEnd = 0（下一次跳跃能到达的终点）、steps = 0。

2、遍历每个位置i（不包括最后一个位置，因为到达最后一个位置无需再跳）：更新nextEnd = max(nextEnd, i + nums\[i\])，若i == currentEnd（到达当前跳跃的终点）：跳跃次数加1（steps++），更新currentEnd = nextEnd（进入下一次跳跃范围）。

3、遍历结束后，steps即为最少次数。

代码实现：

```kotlin
fun jump(nums: IntArray): Int {
    if (nums.size <= 1) return 0
    var currentEnd = 0 // 当前跳跃的终点
    var nextEnd = 0 // 下一次跳跃的终点
    var steps = 0
    for (i in 0 until nums.lastIndex) { // 最后一个位置无需跳跃
        nextEnd = maxOf(nextEnd, i + nums[i])
        if (i == currentEnd) { // 到达当前跳跃终点，必须跳一次
            steps++
            currentEnd = nextEnd
            if (currentEnd >= nums.lastIndex) break // 已能到达终点
        }
    }
    return steps
}
// 测试
fun main() {
    println(jump(intArrayOf(2,3,1,1,4))) // 2（0→1→4）
    println(jump(intArrayOf(1,1,1,1))) // 3（0→1→2→3）
}
```

复杂度：时间：O(n)，空间：O(1)。

### 9、区间合并（合并重叠区间，如\[\[1,3\],\[2,6\]\]→\[\[1,6\]\]）

题目：给定区间数组intervals，合并所有重叠的区间，返回合并后的区间数组。

思路：

1、按区间的起始位置start排序（确保重叠区间相邻）。

2、初始化结果列表，加入第一个区间。

3、遍历后续区间，与结果列表的最后一个区间比较：若当前区间的start ≤ 最后区间的end，说明重叠，合并为\[min(start), max(end)\]，否则，直接加入结果列表。

4、遍历结束后，结果列表即为合并后的区间。

代码实现：

```kotlin
fun merge(intervals: Array<IntArray>): Array<IntArray> {
    if (intervals.isEmpty()) return emptyArray()
    // 按区间start排序
    intervals.sortBy { it[0] }
    val result = mutableListOf<IntArray>()
    result.add(intervals[0])
    for (i in 1 until intervals.size) {
        val last = result.last()
        val current = intervals[i]
        if (current[0] <= last[1]) {
            // 重叠，合并区间
            last[1] = maxOf(last[1], current[1])
        } else {
            // 不重叠，加入结果
            result.add(current)
        }
    }
    return result.toTypedArray()
}
// 测试
fun main() {
    val intervals = arrayOf(
        intArrayOf(1,3),
        intArrayOf(2,6),
        intArrayOf(8,10),
        intArrayOf(15,18)
    )
    merge(intervals).forEach { println(it.contentToString()) }
    // 输出：[1,6], [8,10], [15,18]
}
```

复杂度：时间：O(n log n)（排序耗时），空间：O(n)（存储结果，忽略排序的栈空间）。

### 10、H指数（求研究人员的最大h指数）

题目：研究人员的h指数是指其发表的论文中，有h篇论文至少被引用h次，且其余论文被引用次数不超过h次。给定引用次数数组citations，求h指数。

思路：排序引用数组（升序），从后往前遍历，寻找最大的h使得「至少有h篇论文的引用次数≥h」：设当前遍历到索引i（0-based），则有n - i篇论文（从i到n-1），若citations\[i\] ≥ n - i，则h至少为n - i，继续向左寻找更大的h，否则，停止遍历，当前h即为结果。

代码实现：

```kotlin
fun hIndex(citations: IntArray): Int {
    citations.sort()
    val n = citations.size
    for (i in citations.indices) {
        val h = n - i // 从i到n-1共有h篇论文
        if (citations[i] >= h) {
            return h
        }
    }
    return 0
}
// 测试
fun main() {
    println(hIndex(intArrayOf(3,0,6,1,5))) // 3（有3篇≥3次引用：3,6,5）
    println(hIndex(intArrayOf(1,3,1))) // 1（最多1篇≥1次）
}
```

复杂度：时间：O(n log n)（排序耗时），空间：O(1)（忽略排序的栈空间）。

### 11、贪心与二分查找总结

这10道题覆盖了二分查找的变种、贪心算法的经典应用及区间处理：二分查找：核心是缩小区间，根据目标条件调整左右指针（如找第一个≥、最后一个≤），贪心算法：分发饼干（小饼干满足小需求）、买卖股票（累加正利润）、跳跃游戏（追踪最远可达）均通过局部最优达到全局最优，区间合并：先排序再遍历合并，依赖排序确保重叠区间相邻，H指数：通过排序后从后往前查找，利用索引计算满足条件的论文数量。掌握这些思路，能有效解决有序数组查询、资源分配、区间处理等场景问题。

## 四：Android算法中级核心总结

本文通过二叉树、动态规划、贪心与二分查找三大模块的经典题目，系统梳理了算法进阶阶段的核心思维与实践技巧，核心要点可总结如下。

#### 一、各模块核心逻辑与技巧沉淀

二叉树：遍历为纲，递归与迭代并重

核心思维：二叉树的所有操作都围绕「遍历」展开，递归实现直观简洁，迭代则需用栈（深度优先）或队列（广度优先）模拟递归过程。

高频技巧：前 / 中 / 后序遍历的迭代实现需注意节点入栈顺序（如前序先压右子树）；层序遍历通过队列控制分层，是求深度、按层处理的最优方案；对称性、平衡性判断依赖递归比较左右子树的特性；最近公共祖先利用递归回溯，根据左右子树的返回结果定位；有序数组转平衡 BST 的核心是选中间元素为根，确保左右子树高度均衡。

应用场景：树形数据解析、嵌套结构处理、路径规划等。

动态规划：状态定义为核，优化空间为翼

核心思维：将复杂问题拆解为重叠子问题，通过「dp 数组 / 变量」记录子问题的最优解，避免重复计算，核心是明确「状态是什么」和「状态如何转移」。

高频技巧：基础 DP（斐波那契、爬楼梯）可通过变量优化空间；线性 DP（最大子数组和、打家劫舍）依赖一维状态转移；二维 DP（最小路径和、最长公共子序列）处理双变量依赖；背包问题（零钱兑换、分割等和子集）需注意倒序更新避免重复选择；路径类问题（不同路径）可通过一维数组复用空间。

应用场景：最优路径计算、资源分配、序列匹配、组合计数等。

贪心与二分查找：高效决策，精准查询

贪心核心：通过局部最优策略累积全局最优，无需回溯，适用于具有「贪心选择性质」的问题（如分发饼干、买卖股票 II、跳跃游戏），关键是找到能导向全局最优的局部决策规则。

二分查找核心：利用有序特性缩小区间，根据目标条件调整左右指针，变种问题（找第一个≥、最后一个≤）的关键是明确区间收缩规则，避免死循环。

高频场景：有序数组查询、资源分配优化、区间合并、高效决策（如跳跃游戏的最远可达判断）。

#### 二、共性解题思维与避坑指南

「问题拆解」是核心：无论是二叉树的子树处理、动态规划的子问题划分，还是贪心的局部决策，都需要将复杂问题拆解为可解决的小问题，再逐步整合结果。

「边界处理」不可少：空节点、空数组、临界索引（如二分查找的右边界）、特殊输入（如动态规划的 0 金额）是容易出错的点，优先处理边界条件能简化后续逻辑。

「效率与空间的平衡」：动态规划可通过变量、一维数组优化空间；二分查找用 O (1) 空间换 O (log n) 时间；贪心则在时间和空间上均追求最优，需根据题目约束灵活选择。

#### 三、学习价值与后续拓展

这三大模块是算法体系的基石，掌握它们不仅能应对面试中的中高频题目，更能在实际开发中提升代码效率，比如用动态规划优化复杂计算逻辑，用二分查找提升数据检索速度，用二叉树遍历处理嵌套数据，后续可基于本文内容拓展学习：二叉树的进阶应用（如二叉搜索树的增删改查、红黑树）、动态规划的进阶场景（如打家劫舍 III、编辑距离）、贪心与二分查找的结合（如分割数组的最大值）、回溯算法（与动态规划互补，处理排列组合类问题）、图论（如最短路径、拓扑排序）等。算法学习的核心是「理解思维 + 大量实践」，建议结合本文题目反复练习，固化解题逻辑，逐步构建完整的算法知识体系，最终实现从「会做」到「做好」「做快」的提升。
