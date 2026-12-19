# Android算法能力突围系列 | 基础进阶篇：深化基础应用

> 原文链接：https://mp.weixin.qq.com/s/aJvqVBFaoz904rtA5zpbLA
> 公众号：图解Android开发
> 发布时间：2025-12-16

---

在掌握数组、字符串、链表、栈与队列的基础操作后，进阶场景更注重「技巧组合」与「复杂约束下的效率优化」，无论是数组中的多元素组合查找、字符串的嵌套解码，还是链表的环检测与局部反转，亦或是栈与队列的场景化模拟，都需要将基础技巧（如双指针、哈希表、虚拟头节点）灵活融合，以应对「去重」「O (1) 空间」「嵌套结构」等复杂需求。

本文聚焦三大核心模块的进阶高频考点：数组与字符串进阶围绕「组合查找」「边界去重」「高效匹配」展开，涵盖三数之和、最长回文子串等经典问题，核心是双指针与排序的协同、中心扩展等技巧，链表进阶聚焦「指针精细化操作」，通过快慢指针、虚拟头节点、局部反转等方法，解决环检测、公共节点查找、区间反转等复杂场景，栈与队列应用则充分发挥其「LIFO/FIFO」特性，处理括号匹配、嵌套解码、表达式求值等问题，辅助结构的运用（如辅助栈、双队列）是核心解题思路。

这些题目不仅是算法面试的高频考点，更贴近Android开发中的实际场景（如文本解析、链式数据处理、表达式计算等），通过本文的思路拆解、代码实现与复杂度分析，读者可系统掌握进阶场景的解题逻辑，提升「从复杂问题中提炼核心模型」的能力，为后续学习动态规划、贪心算法等更高级的算法打下坚实基础。

## 知识点汇总：

![图片](assets/26-android-suanfanenglituweixilie-jichujinjiepian/01-100001167.png)

## 一：数组与字符串进阶

1、三数之和（数组中找所有和为0的三元组，去重）

题目：给定整数数组nums，找出所有和为0的三元组 (a,b,c)，要求不重复（即三元组元素顺序不同但值相同视为重复，如 (1,-1,0) 与 (-1,1,0) 视为同一三元组）。

思路：

排序去重基础：先对数组排序，便于后续去重（相同元素相邻）和双指针操作。

固定+双指针：

固定第一个元素nums\[i\]（i从0开始），若 nums\[i\] > 0，因数组有序，后续元素均为正数，和不可能为0，直接break。

左指针 left = i+1，右指针 right = nums.lastIndex，计算三数和 sum = nums\[i\] + nums\[left\] + nums\[right\]。

若sum == 0：加入结果集，同时移动 left 和 right 并跳过重复元素（避免相同三元组）。

若sum < 0：左指针右移（增大和），若 sum > 0：右指针左移（减小和）。

去重关键：

固定元素i需去重：若i > 0且nums\[i\] == nums\[i-1\]，跳过（避免重复固定同一值）。

左右指针找到目标后，需分别跳过相邻相同元素（如nums\[left\] == nums\[left+1\]则left++）。

代码实现：

```kotlin
fun threeSum(nums: IntArray): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    if (nums.size < 3) return result // 不足3个元素，直接返回
    nums.sort() // 排序

    for (i in nums.indices) {
        if (nums[i] > 0) break // 正数开头，和不可能为0
        // 去重：跳过重复的固定元素
        if (i > 0 && nums[i] == nums[i-1]) continue
        var left = i + 1
        var right = nums.lastIndex
        while (left < right) {
            val sum = nums[i] + nums[left] + nums[right]
            when {
                sum == 0 -> {
                    // 找到三元组，加入结果
                    result.add(listOf(nums[i], nums[left], nums[right]))
                    // 左指针去重
                    while (left < right && nums[left] == nums[left + 1]) left++
                    // 右指针去重
                    while (left < right && nums[right] == nums[right - 1]) right--
                    // 移动指针
                    left++
                    right--
                }
                sum < 0 -> left++ // 和偏小，左指针右移
                else -> right-- // 和偏大，右指针左移
            }
        }
    }
    return result
}
// 测试
fun main() {
    val nums = intArrayOf(-1, 0, 1, 2, -1, -4)
    println(threeSum(nums)) // 输出：[[-1, -1, 2], [-1, 0, 1]]
}
```

复杂度：

时间复杂度：O(n²)（排序O(n log n) + 外层循环O(n) + 内层双指针O(n)）。

空间复杂度：O(1) 或 O(log n)（排序所需栈空间，忽略结果存储）。

2、四数之和（数组中找所有和为目标值的四元组，去重）

题目：给定整数数组nums和目标值target，找出所有和为target的四元组 (a,b,c,d)，要求不重复（元素值相同视为重复）。

思路：在三数之和基础上增加一层循环，核心是「固定两个元素+双指针」：

排序：同三数之和，便于去重和指针操作。

固定双元素：外层循环固定第一个元素 nums\[i\]（i从0开始），内层循环固定第二个元素 nums\[j\]（j从i+1开始），若 i > 0 且 nums\[i\] == nums\[i-1\]，跳过i（去重），若 j > i+1 且 nums\[j\] == nums\[j-1\]，跳过j（去重）。

双指针找剩余两元素： 左指针 left = j+1，右指针right = nums.lastIndex，计算四数和sum = nums\[i\] + nums\[j\] + nums\[left\] + nums\[right\]，若sum == target：加入结果集，移动指针并去重，若sum < target：左指针右移，若sum > target：右指针左移。

代码实现：

```kotlin
fun fourSum(nums: IntArray, target: Int): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    if (nums.size < 4) return result // 不足4个元素
    nums.sort() // 排序
    for (i in nums.indices) {
        // 去重i
        if (i > 0 && nums[i] == nums[i-1]) continue

        for (j in i+1 until nums.size) {
            // 去重j
            if (j > i+1 && nums[j] == nums[j-1]) continue

            var left = j + 1
            var right = nums.lastIndex

            while (left < right) {
                val sum = nums[i].toLong() + nums[j] + nums[left] + nums[right] // 防溢出
                when {
                    sum == target.toLong() -> {
                        result.add(listOf(nums[i], nums[j], nums[left], nums[right]))
                        // 去重left
                        while (left < right && nums[left] == nums[left+1]) left++
                        // 去重right
                        while (left < right && nums[right] == nums[right-1]) right--
                        left++
                        right--
                    }
                    sum < target -> left++
                    else -> right--
                }
            }
        }
    }
    return result
}
// 测试
fun main() {
    val nums = intArrayOf(1, 0, -1, 0, -2, 2)
    println(fourSum(nums, 0)) // 输出：[[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]
}
```

注意：使用Long计算和，避免整数溢出（如大正数相加超过 Int 范围）。

复杂度：

时间复杂度：O(n³)（排序O(n log n) + 两层循环O(n²) + 双指针O(n)）。

空间复杂度：O(1) 或 O(log n)（排序栈空间）。

3、数组中的第K大元素（排序后查找，如快速排序）

题目：在未排序的数组中找到第K大的元素（如数组 \[3,2,1,5,6,4\]，K=2，结果为5）。

思路：

排序法：对数组排序（升序），第K大元素为索引 nums.size - K 处的值（简单直观）。

快速排序思想：通过「快速选择」算法优化，平均时间复杂度O(n)，但此处按题目要求实现排序后查找。

代码实现：

```kotlin
fun findKthLargest(nums: IntArray, k: Int): Int {
    if (k < 1 || k > nums.size) throw IllegalArgumentException("k is invalid")
    // 排序（升序）
    val sorted = nums.sorted()
    // 第K大元素在 sorted[nums.size - k]
    return sorted[nums.size - k]
}
// 测试
fun main() {
    val nums = intArrayOf(3, 2, 1, 5, 6, 4)
    println(findKthLargest(nums, 2)) // 输出：5
}
```

复杂度：

时间复杂度：O(n log n)（排序耗时）。

空间复杂度：O(n)（sorted() 返回新数组，原地排序可优化为O(1)）。

4、无序数组找所有重复元素（不使用额外空间）

题目：在长度为n的无序数组中，所有元素都在1~n范围内，找出所有出现两次的元素（要求不使用额外空间，时间复杂度O(n)）。

思路：

利用「索引与值的映射关系」原地标记：

数组元素范围为1~n，索引范围为0~n-1，可通过nums\[i\] - 1将值映射到索引。

遍历数组，对每个元素num = abs(nums\[i\])，标记索引num - 1处的元素为负数（表示该值已出现过）。

若再次遇到num时，发现索引num-1处的元素已为负数，说明num是重复元素。

代码实现：

```kotlin
fun findDuplicates(nums: IntArray): List<Int> {
    val result = mutableListOf<Int>()
    for (i in nums.indices) {
        val num = kotlin.math.abs(nums[i])
        val index = num - 1
        if (nums[index] < 0) {
            // 已标记过，说明重复
            result.add(num)
        } else {
            // 首次遇到，标记为负数
            nums[index] = -nums[index]
        }
    }
    return result
}
// 测试
fun main() {
    val nums = intArrayOf(4, 3, 2, 7, 8, 2, 3, 1)
    println(findDuplicates(nums)) // 输出：[2, 3]
}
```

复杂度：

时间复杂度：O(n)（遍历一次数组）。

空间复杂度：O(1)（仅用常数级变量，原地修改数组）。

5、盛最多水的容器（双指针法计算最大容纳区域）

题目：给定整数数组 height，每个元素表示容器壁高度，找出两个壁组成的容器能容纳的最大水量（水量=宽度×高度，高度取两壁中较矮的一个）。

思路：

双指针法（贪心思想）：

左指针left从头部开始，右指针 right 从尾部开始，初始宽度最大（right - left）。

计算当前水量：(right - left) \* min(height\[left\], height\[right\])，更新最大水量。

移动指针：总是移动较矮的壁（因为移动较高的壁，宽度减小，高度不会超过当前较矮的壁，水量必然减少，而移动较矮的壁可能找到更高的壁，从而增加水量）。

重复直到 left >= right。

代码实现：

```kotlin
fun maxArea(height: IntArray): Int {
    var left = 0
    var right = height.lastIndex
    var maxArea = 0

    while (left < right) {
        // 计算当前面积
        val currentWidth = right - left
        val currentHeight = minOf(height[left], height[right])
        val currentArea = currentWidth * currentHeight
        // 更新最大面积
        if (currentArea > maxArea) {
            maxArea = currentArea
        }
        // 移动较矮的指针
        if (height[left] <= height[right]) {
            left++
        } else {
            right--
        }
    }
    return maxArea
}
// 测试
fun main() {
    val height = intArrayOf(1, 8, 6, 2, 5, 4, 8, 3, 7)
    println(maxArea(height)) // 输出：49（由索引1和8的壁组成，宽7，高7）
}
```

复杂度：

时间复杂度：O(n)（双指针遍历一次数组）。

空间复杂度：O(1)（仅用常数级变量）。

6、最长连续递增子数组（返回长度）

题目：给定一个整数数组，找出其中最长的连续递增子数组（子数组元素严格递增，且元素在原数组中连续），返回其长度。

思路：

1、连续递增子数组的核心是「相邻元素严格递增」，可通过一次遍历追踪当前连续长度。

2、初始化 currentLength = 1（至少包含一个元素）和 maxLength = 1。

3、从数组第二个元素开始遍历，若当前元素 > 前一个元素，currentLength++，否则，更新maxLength为currentLength与maxLength的最大值，重置currentLength=1。

4、遍历结束后需再次比较maxLength与currentLength（避免最后一段连续子数组未被统计）。

代码实现：

```kotlin
fun findLengthOfLCIS(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    var currentLength = 1
    var maxLength = 1
    for (i in 1 until nums.size) {
        if (nums[i] > nums[i - 1]) {
            currentLength++
        } else {
            // 中断递增，更新最大长度
            maxLength = maxOf(maxLength, currentLength)
            currentLength = 1
        }
    }
    // 处理最后一段连续子数组
    return maxOf(maxLength, currentLength)
}
// 测试
fun main() {
    println(findLengthOfLCIS(intArrayOf(1, 3, 5, 4, 7))) // 输出：3（子数组[1,3,5]）
    println(findLengthOfLCIS(intArrayOf(2, 2, 2, 2))) // 输出：1（无递增）
}
```

复杂度：

时间复杂度：O(n)（仅遍历一次数组）。

空间复杂度：O(1)（仅用常数级变量）。

7、寻找两个正序数组的中位数（合并后查找）

题目：给定两个正序（非递减）整数数组 nums1 和 nums2，找出并返回这两个数组的中位数（中位数是排序后数组的中间值，若长度为偶数则取中间两个数的平均值）。

思路：合并数组：利用双指针法合并两个有序数组为一个新的有序数组（避免使用 sorted() 等内置排序，保持效率），计算中位数：若合并后数组长度 len 为奇数，中位数为 merged\[len/2\]，若为偶数，中位数为 (merged\[len/2 - 1\] + merged\[len/2\]) / 2.0。

代码实现：

```kotlin
fun findMedianSortedArrays(nums1: IntArray, nums2: IntArray): Double {
    // 合并两个有序数组
    val merged = mutableListOf<Int>()
    var i = 0 // nums1 指针
    var j = 0 // nums2 指针
    while (i < nums1.size && j < nums2.size) {
        if (nums1[i] <= nums2[j]) {
            merged.add(nums1[i])
            i++
        } else {
            merged.add(nums2[j])
            j++
        }
    }
    // 加入剩余元素
    while (i < nums1.size) {
        merged.add(nums1[i])
        i++
    }
    while (j < nums2.size) {
        merged.add(nums2[j])
        j++
    }
    // 计算中位数
    val len = merged.size
    return if (len % 2 == 1) {
        merged[len / 2].toDouble()
    } else {
        (merged[len / 2 - 1] + merged[len / 2]) / 2.0
    }
}
// 测试
fun main() {
    println(findMedianSortedArrays(intArrayOf(1, 3), intArrayOf(2))) // 输出：2.0
    println(findMedianSortedArrays(intArrayOf(1, 2), intArrayOf(3, 4))) // 输出：2.5
}
```

复杂度：

时间复杂度：O(m + n)（m、n为两数组长度，合并过程遍历所有元素）。

空间复杂度：O(m + n)（存储合并后的数组）。

8、判断s2是否包含s1的排列（如s1="ab"，s2="eidbaooo"返回true）

题目：给定两个字符串s1和s2，判断s2是否包含s1的某个排列（排列指s1的字符重新排列形成的字符串，长度与s1相同）。

思路：排列的核心是「字符种类和数量完全相同」，因此可通过「滑动窗口+字符计数」实现：

1、若s1长度 > s2长度，直接返回 false。

2、用两个长度为26的数组（对应26个小写字母）分别记录 s1 的字符计数和 s2 中长度为 s1.length 的滑动窗口的字符计数。

3、初始时比较两个计数数组，若相同则返回 true。

4、滑动窗口：每次右移一位，移除窗口左侧字符的计数，加入右侧新字符的计数，再次比较计数数组，若相同则返回 true。

5、遍历结束后仍未匹配，返回false。

代码实现：

```kotlin
fun checkInclusion(s1: String, s2: String): Boolean {
    val len1 = s1.length
    val len2 = s2.length
    if (len1 > len2) return false
    // 初始化字符计数数组（26个小写字母）
    val count1 = IntArray(26)
    val count2 = IntArray(26)
    for (i in 0 until len1) {
        count1[s1[i] - 'a']++
        count2[s2[i] - 'a']++
    }
    // 初始窗口比较
    if (count1.contentEquals(count2)) return true
    // 滑动窗口（从len1开始，每次移动一位）
    for (i in len1 until len2) {
        // 移除窗口左侧的字符（i - len1位置）
        count2[s2[i - len1] - 'a']--
        // 加入窗口右侧的新字符（i位置）
        count2[s2[i] - 'a']++
        // 比较计数数组
        if (count1.contentEquals(count2)) return true
    }
    return false
}
// 测试
fun main() {
    println(checkInclusion("ab", "eidbaooo")) // 输出：true（包含"ba"）
    println(checkInclusion("ab", "eidboaoo")) // 输出：false
}
```

复杂度：

时间复杂度：O(n)（n为 s2 长度，初始化计数O(len1) + 滑动窗口O(len2 - len1)，总O(len1 + len2) = O(n)）。

空间复杂度：O(1)（两个固定长度26的数组）。

9、最长回文子串（中心扩展法）

题目：给定一个字符串s，找出其中最长的回文子串（回文是指正反读都相同的字符串，如"babad"的最长回文子串为"bab"或"aba"）。

思路： 回文子串的中心有两种可能：

奇数长度：中心是一个字符（如"aba"的中心是'b'）。

偶数长度：中心是两个字符之间（如"abba"的中心在两个'b'之间）。

中心扩展法：遍历每个可能的中心，向两边扩展，记录最长的回文子串：

1、对每个索引 i，以i为中心扩展（奇数长度）。

2、对每个索引 i，以i和i+1为中心扩展（偶数长度）。

3、比较两种扩展的最长结果，更新全局最长回文子串。

代码实现：

```kotlin
fun longestPalindrome(s: String): String {
    if (s.isEmpty()) return ""
    var start = 0
    var end = 0 // 记录最长回文子串的起止索引
    for (i in s.indices) {
        // 奇数长度回文（中心为i）
        val len1 = expandAroundCenter(s, i, i)
        // 偶数长度回文（中心为i和i+1）
        val len2 = expandAroundCenter(s, i, i + 1)
        // 取较长的长度
        val maxLen = maxOf(len1, len2)
        // 更新起止索引（若当前长度更长）
        if (maxLen > end - start) {
            start = i - (maxLen - 1) / 2
            end = i + maxLen / 2
        }
    }
    return s.substring(start, end + 1)
}
// 辅助函数：从left和right向两边扩展，返回回文长度
private fun expandAroundCenter(s: String, left: Int, right: Int): Int {
    var l = left
    var r = right
    // 边界不越界且字符相等时扩展
    while (l >= 0 && r < s.length && s[l] == s[r]) {
        l--
        r++
    }
    // 回文长度为 (r-1) - (l+1) + 1 = r - l - 1
    return r - l - 1
}
// 测试
fun main() {
    println(longestPalindrome("babad")) // 输出："bab" 或 "aba"
    println(longestPalindrome("cbbd")) // 输出："bb"
}
```

复杂度：

时间复杂度：O(n²)（n为字符串长度，每个中心最多扩展O(n)次，共2n个中心）。

空间复杂度：O(1)（仅用常数级变量）。

10、找未出现的最小正整数（如\[3,4,-1,1\]返回2）

题目：给定一个未排序的整数数组，找出其中没有出现的最小的正整数（要求时间复杂度O(n)，空间复杂度O(1)）。

思路：最小的正整数只能在1~n范围内（n为数组长度）：若数组包含1~n所有正整数，则最小未出现的是 n+1，否则，最小未出现的是 1~n 中缺失的那个数，原地标记法：将每个正整数 x 放到数组索引 x-1 的位置（如 3 放到索引 2），最后遍历数组，第一个nums\[i\] != i+1的位置，i+1即为结果。

代码实现：

```kotlin
fun firstMissingPositive(nums: IntArray): Int {
    val n = nums.size
    for (i in 0 until n) {
        // 若当前元素是1~n的正整数，且未放到正确位置，则交换
        while (nums[i] in 1..n && nums[nums[i] - 1] != nums[i]) {
            // 交换nums[i]和nums[nums[i]-1]
            val temp = nums[i]
            nums[i] = nums[temp - 1]
            nums[temp - 1] = temp
        }
    }
    // 遍历数组，找第一个不匹配的位置
    for (i in 0 until n) {
        if (nums[i] != i + 1) {
            return i + 1
        }
    }
    // 所有1~n都出现，返回n+1
    return n + 1
}
// 测试
fun main() {
    println(firstMissingPositive(intArrayOf(3, 4, -1, 1))) // 输出：2
    println(firstMissingPositive(intArrayOf(1, 2, 0))) // 输出：3
    println(firstMissingPositive(intArrayOf(7, 8, 9, 11, 12))) // 输出：1
}
```

复杂度：

时间复杂度：O(n)（每个元素最多交换一次，总交换次数O(n)）。

空间复杂度：O(1)（原地修改数组，无额外空间）。

### 11、数组与字符串进阶总结

数组进阶高频考点，核心技巧包括：三数/四数之和：排序+双指针+多层去重，重点处理重复元素和边界条件，第K大元素：排序后直接查找（简单场景），进阶可学习快速选择算法，找重复元素：利用值与索引的映射关系原地标记，实现O(1)空间复杂度，盛最多水的容器：双指针+贪心策略，通过移动较矮壁优化搜索效率，掌握这些思路，能有效解决数组中涉及「组合查找」「优化搜索」的复杂问题。

数组与字符串的进阶场景，核心技巧包括：最长连续递增子数组：一次遍历追踪当前长度，贪心更新最大值，两个有序数组的中位数：双指针合并数组后直接计算，直观高效，字符串排列判断：滑动窗口+字符计数，利用固定长度窗口匹配字符分布，最长回文子串：中心扩展法覆盖奇偶长度，遍历所有可能中心，最小未出现正整数：原地标记法利用值与索引的映射，实现O(1)空间复杂度，掌握这些思路，能有效解决「连续序列」「有序合并」「字符匹配」「回文查找」等高频问题。

二：链表进阶

1、单链表中环的检测（快慢指针法）

题目：判断单链表是否存在环（即尾节点的next指向链表中的某个节点，形成循环）。

思路：核心原理：若链表有环，快慢指针终将相遇，若无环，快指针会先到达null。

**快慢指针法：**慢指针（slow）每次移动1步，快指针（fast）每次移动2步，若链表有环，快指针会在环内追上慢指针（slow == fast），若快指针到达null或fast.next == null，则无环。

**代码实现：**

```kotlin
// 节点类（复用之前的ListNode）
class ListNode(val value: Int) {
    var next: ListNode? = null
}
fun hasCycle(head: ListNode?): Boolean {
    if (head?.next == null) return false // 空链表或单节点无环

    var slow = head
    var fast = head.next // 初始快指针领先一步，避免初始相等

    while (slow != fast) {
        // 快指针到达尾部，无环
        if (fast?.next == null) return false
        // 移动指针：慢1步，快2步
        slow = slow?.next
        fast = fast.next?.next
    }
    return true // 相遇，有环
}
// 测试（构造有环/无环链表）
fun main() {
    // 有环链表：1->2->3->2
    val head1 = ListNode(1)
    val node2 = ListNode(2)
    val node3 = ListNode(3)
    head1.next = node2
    node2.next = node3
    node3.next = node2
    println(hasCycle(head1)) // 输出：true
    // 无环链表：1->2->3->null
    val head2 = ListNode(1)
    head2.next = ListNode(2)
    head2.next?.next = ListNode(3)
    println(hasCycle(head2)) // 输出：false
}
```

**复杂度：**

时间复杂度：O(n)（n为链表长度，有环时快慢指针相遇前最多移动n步）。

空间复杂度：O(1)（仅用两个指针）。

2、单链表的中间节点（快慢指针法）

**题目：**找到单链表的中间节点（若长度为偶数，返回第二个中间节点，如1->2->3->4返回3）。

**思路：**快慢指针同步出发：慢指针（slow）每次移动1步，快指针（fast）每次移动2步，当快指针到达尾部（fast?.next == null），慢指针恰好指向中间节点。

**代码实现：**

```kotlin
fun middleNode(head: ListNode?): ListNode? {
    var slow = head
    var fast = head
    // 快指针未到尾部时继续移动
    while (fast?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
    }
    return slow
}
// 测试
fun main() {
    // 链表：1->2->3->4->5（中间为3）
    val head1 = createLinkedList(intArrayOf(1,2,3,4,5))
    println(middleNode(head1)?.value) // 输出：3
    // 链表：1->2->3->4（中间为3）
    val head2 = createLinkedList(intArrayOf(1,2,3,4))
    println(middleNode(head2)?.value) // 输出：3
}
// 复用之前的链表创建函数
fun createLinkedList(values: IntArray): ListNode? {
    if (values.isEmpty()) return null
    val head = ListNode(values[0])
    var current = head
    for (i in 1 until values.size) {
        current.next = ListNode(values[i])
        current = current.next!!
    }
    return head
}
```

**复杂度：**

时间复杂度：O(n)（遍历半个链表）。

空间复杂度：O(1)。

3、两数相加（逆序链表求和）

**题目：**两个逆序单链表分别表示两个非负整数（如2->4->3表示342，5->6->4表示465），求它们的和并以逆序链表返回（342+465=807 → 7->0->8）。

**思路：**逆序链表的特性：节点顺序与数字的个位、十位、百位...一致，可直接从表头开始逐位相加，遍历两个链表，记录进位（carry），当前位的和为 (l1.val + l2.val + carry) % 10，进位为 (l1.val + l2.val + carry) / 10，若链表长度不同，短链表剩余位视为0，遍历结束后若仍有进位，需新增节点。

**代码实现：**

```kotlin
fun addTwoNumbers(l1: ListNode?, l2: ListNode?): ListNode? {
    val dummy = ListNode(0) // 虚拟头节点
    var current = dummy
    var carry = 0 // 进位
    var p = l1
    var q = l2
    while (p != null || q != null || carry != 0) {
        // 取当前节点值（为空则视为0）
        val val1 = p?.value ?: 0
        val val2 = q?.value ?: 0
        // 计算当前位和与新进位
        val sum = val1 + val2 + carry
        carry = sum / 10
        // 新增当前位节点
        current.next = ListNode(sum % 10)
        current = current.next!!
        // 移动指针
        p = p?.next
        q = q?.next
    }
    return dummy.next
}
// 测试
fun main() {
    val l1 = createLinkedList(intArrayOf(2,4,3)) // 342
    val l2 = createLinkedList(intArrayOf(5,6,4)) // 465
    val result = addTwoNumbers(l1, l2) // 807 → 7->0->8
    traverseLinkedList(result) // 输出：7 -> 0 -> 8 -> null
}
// 复用之前的遍历函数
fun traverseLinkedList(head: ListNode?) {
    var current = head
    val sb = StringBuilder()
    while (current != null) {
        sb.append("${current.value} -> ")
        current = current.next
    }
    sb.append("null")
    println(sb)
}
```

**复杂度：**

时间复杂度：O(max(m, n))（m、n为两链表长度，遍历较长的链表）。

空间复杂度：O(max(m, n))（结果链表长度最多为max(m, n)+1）。

4、删除单链表的倒数第N个节点（一次遍历）

**题目：**删除单链表的倒数第N个节点（如1->2->3->4->5，N=2 → 结果为1->2->3->5），要求仅遍历一次。

**思路：**双指针法（一次遍历）：

1、用虚拟头节点（dummy）简化头节点删除的情况。

2、第一个指针（first）先移动N步。

3、两个指针（first和second）同步移动，直到first到达尾部（first.next == null）。

4、此时second.next即为倒数第N个节点，删除它（second.next = second.next.next）。

**代码实现：**

```kotlin
fun removeNthFromEnd(head: ListNode?, n: Int): ListNode? {
    val dummy = ListNode(0)
    dummy.next = head
    var first: ListNode? = dummy
    var second: ListNode? = dummy
    // 第一个指针先移动n步
    repeat(n) {
        first = first?.next
    }
    // 两指针同步移动，直到first到达尾部
    while (first?.next != null) {
        first = first?.next
        second = second?.next
    }
    // 删除倒数第n个节点
    second?.next = second?.next?.next
    return dummy.next
}
// 测试
fun main() {
    val head = createLinkedList(intArrayOf(1,2,3,4,5))
    val result = removeNthFromEnd(head, 2)
    traverseLinkedList(result) // 输出：1 -> 2 -> 3 -> 5 -> null
}
```

**复杂度：**

时间复杂度：O(n)（一次遍历链表）。

空间复杂度：O(1)。

5、找两个单链表的第一个公共节点

**题目：**找到两个单链表相交的第一个公共节点（若不相交，返回null）。

**思路：**双指针法（无需计算长度）：

1、指针p从链表headA出发，指针q从链表headB出发

2、当p到达尾部时，切换到headB，当q到达尾部时，切换到headA

3、若两链表相交，p和q会在公共节点相遇，若不相交，最终都为null。

**代码实现：**

```kotlin
fun getIntersectionNode(headA: ListNode?, headB: ListNode?): ListNode? {
    var p = headA
    var q = headB
    while (p != q) {
        // 指针p到达尾部则切换到headB，否则移动一步
        p = if (p == null) headB else p.next
        // 指针q到达尾部则切换到headA，否则移动一步
        q = if (q == null) headA else q.next
    }
    return p // 若相交则为公共节点，否则为null
}
// 测试（构造相交链表）
fun main() {
    // 公共节点：3->4
    val common = createLinkedList(intArrayOf(3,4))
    // 链表A：1->2->3->4
    val headA = ListNode(1).apply {
        next = ListNode(2).apply { next = common }
    }
    // 链表B：5->3->4
    val headB = ListNode(5).apply { next = common }
    val intersection = getIntersectionNode(headA, headB)
    println(intersection?.value) // 输出：3（第一个公共节点是3）
}
```

**复杂度：**

时间复杂度：O(m + n)（m、n为两链表长度，最多遍历m + n步）。

空间复杂度：O(1)。

6、反转链表指定区间（如1->2->3->4->5反转2-4为1->4->3->2->5）

**题目：**反转单链表中从第left个节点到第right个节点的区间（节点位置从1开始计数）。

**思路：**

定位前驱节点：找到第left-1个节点（prev），它是反转区间的前一个节点。

反转区间：从第left个节点开始，反转right - left + 1个节点（类似整体反转，但范围有限）。

连接链表：将prev的next指向反转后的头节点，反转后的尾节点指向原区间的后一个节点（succ）。

**代码实现：**

```kotlin
fun reverseBetween(head: ListNode?, left: Int, right: Int): ListNode? {
    if (head == null) return null
    val dummy = ListNode(0).apply { next = head }
    var prev: ListNode? = dummy
    // 找到left-1位置的节点（prev）
    repeat(left - 1) {
        prev = prev?.next
    }
    // 待反转的第一个节点（反转前的头）
    val curr = prev?.next
    // 反转区间：共反转right - left次
    repeat(right - left) {
        val next = curr?.next // 保存curr的下一个节点
        curr?.next = next?.next // curr跳过next
        next?.next = prev?.next // next放到反转区间的头部
        prev?.next = next // prev指向新的头部
    }
    return dummy.next
}
// 测试
fun main() {
    val head = createLinkedList(intArrayOf(1,2,3,4,5))
    val result = reverseBetween(head, 2, 4)
    traverseLinkedList(result) // 输出：1 -> 4 -> 3 -> 2 -> 5 -> null
}
```

**示例解析：**

初始：prev指向1（left-1=1），curr指向2。

第一次反转（right-left=2次）：将3放到2前面 → 1->3->2->4->5。

第二次反转：将4放到3前面 → 1->4->3->2->5。

**复杂度：**

时间复杂度：O(n)（遍历到left-1，再反转right-left个节点）。

空间复杂度：O(1)。

7、循环链表的创建与遍历（避免死循环）

**题目：**创建循环链表（尾节点的next指向头节点），并实现遍历（需避免死循环）。

**思路：**

创建：按顺序创建节点，最后一个节点的next指向头节点

遍历：从head开始，记录头节点，每次移动指针，当指针回到head时停止。

**代码实现：**

```kotlin
// 创建循环链表（返回头节点）
fun createCircularLinkedList(values: IntArray): ListNode? {
    if (values.isEmpty()) return null
    val head = ListNode(values[0])
    var current = head
    for (i in 1 until values.size) {
        current.next = ListNode(values[i])
        current = current.next!!
    }
    current.next = head // 尾节点指向头节点，形成循环
    return head
}
// 遍历循环链表（打印所有节点值）
fun traverseCircularLinkedList(head: ListNode?) {
    if (head == null) return
    val sb = StringBuilder()
    var current: ListNode? = head
    do {
        sb.append("${current?.value} -> ")
        current = current?.next
    } while (current != head) // 回到头节点时停止
    sb.append("(head: ${head.value})") // 标记循环
    println(sb)
}
// 测试
fun main() {
    val head = createCircularLinkedList(intArrayOf(1,2,3,4))
    traverseCircularLinkedList(head) // 输出：1 -> 2 -> 3 -> 4 -> (head: 1)
}
```

**复杂度：**

创建：O(n)，遍历：O(n)（访问所有节点一次）。

空间复杂度：O(n)（存储节点）。

8、单链表奇偶排序（奇数位置节点在前，偶数在后）

**题目：**将单链表按节点位置（1-based）奇偶分离，奇数位置节点在前，偶数位置节点在后（如1->2->3->4->5 → 1->3->5->2->4）。

**思路：**双指针分别处理奇偶节点：

1、odd指针指向奇数位置节点（初始head），even指针指向偶数位置节点（初始head.next）。

2、保存偶数链表的头节点（evenHead），用于最后连接。

3、奇数节点连接下一个奇数节点（odd.next = even.next），偶数节点连接下一个偶数节点（even.next = odd.next?.next）。

4、遍历结束后，奇数链表的尾节点（odd）连接偶数链表的头（evenHead）。

**代码实现：**

```kotlin
fun oddEvenList(head: ListNode?): ListNode? {
    if (head == null) return null
    val evenHead = head.next // 偶数链表的头节点
    var odd = head
    var even = evenHead
    while (even != null && even.next != null) {
        // 奇数节点连接下一个奇数节点
        odd?.next = even.next
        odd = odd?.next
        // 偶数节点连接下一个偶数节点
        even.next = odd?.next
        even = even.next
    }
    // 奇数链表尾部连接偶数链表头部
    odd?.next = evenHead
    return head
}
// 测试
fun main() {
    val head = createLinkedList(intArrayOf(1,2,3,4,5))
    val result = oddEvenList(head)
    traverseLinkedList(result) // 输出：1 -> 3 -> 5 -> 2 -> 4 -> null
}
```

**复杂度：**

时间复杂度：O(n)（遍历一次链表）。

空间复杂度：O(1)。

**9、链表进阶总结**

聚焦单链表的进阶操作，核心技巧包括：快慢指针：环检测、中间节点查找（利用速度差优化效率），虚拟头节点：简化头节点删除/插入的边界处理，双指针协同：删除倒数第N个节点（距离差）、公共节点查找（交叉遍历），局部反转：指定区间反转（定位前驱+局部指针调整），奇偶分离：双指针分别构建奇偶链表，最后拼接，掌握这些指针操作逻辑，能高效解决链表的复杂场景问题，也是Android开发中处理链式数据（如消息队列、自定义链表）的基础。

三：栈与队列应用

1、有效的括号（判断(){}\[\]是否匹配）

**题目：**给定一个只包含'('、')'、'{'、'}'、'\['、'\]'的字符串，判断括号是否有效（需满足：左括号必须用相同类型右括号闭合，左括号必须以正确顺序闭合）。

**思路：**栈是处理括号匹配的经典工具，核心逻辑：

1、遍历字符串，遇到左括号（(/{/\[）则入栈。

2、遇到右括号时，若栈为空（无匹配的左括号）或栈顶左括号与当前右括号不匹配，则无效。

3、若匹配，则弹出栈顶左括号（表示已匹配）。

4、遍历结束后，栈必须为空（所有左括号都有匹配的右括号）。

**代码实现：**

```kotlin
fun isValid(s: String): Boolean {
    val stack = ArrayDeque<Char>() // 用ArrayDeque实现栈
    val map = mapOf(')' to '(', '}' to '{', ']' to '[') // 右括号->左括号的映射
    for (c in s) {
        if (c in map.values) { // 左括号入栈
            stack.push(c)
        } else { // 右括号
            // 栈空或不匹配，返回false
            if (stack.isEmpty() || stack.pop() != map[c]) {
                return false
            }
        }
    }
    // 所有左括号必须匹配完
    return stack.isEmpty()
}
// 测试
fun main() {
    println(isValid("()")) // true
    println(isValid("()[]{}")) // true
    println(isValid("(]")) // false
    println(isValid("([)]")) // false
    println(isValid("{[]}")) // true
}
```

**复杂度：**

时间复杂度：O(n)（遍历字符串一次，每个字符入栈/出栈一次）。

空间复杂度：O(n)（最坏情况所有字符都是左括号，栈大小为n）。

2、用两个栈实现队列（push/pop/peek/empty）

**题目：**用两个栈实现队列的基本操作：push(x)（尾部插入）、pop()（头部删除并返回）、peek()（返回头部元素）、empty()（判断是否为空）。

**思路：**队列是“先进先出（FIFO）”，栈是“后进先出（LIFO）”，用两个栈模拟队列：

输入栈（inStack）：负责接收push的元素

输出栈（outStack）：负责pop和peek操作。

核心逻辑：push(x)：直接压入inStack，pop()/peek()：若outStack为空，将inStack所有元素弹出并压入outStack（此时outStack的顶部为队列头部），再执行操作，empty()：两栈都为空则队列空。

**代码实现：**

```kotlin
class MyQueue {
    private val inStack = ArrayDeque<Int>() // 输入栈
    private val outStack = ArrayDeque<Int>() // 输出栈
    // 尾部插入元素
    fun push(x: Int) {
        inStack.push(x)
    }
    // 头部删除并返回
    fun pop(): Int {
        if (outStack.isEmpty()) {
            // 输入栈元素转移到输出栈
            while (inStack.isNotEmpty()) {
                outStack.push(inStack.pop())
            }
        }
        return outStack.pop()
    }
    // 返回头部元素
    fun peek(): Int {
        if (outStack.isEmpty()) {
            while (inStack.isNotEmpty()) {
                outStack.push(inStack.pop())
            }
        }
        return outStack.peek()
    }
    // 判断是否为空
    fun empty(): Boolean {
        return inStack.isEmpty() && outStack.isEmpty()
    }
}
// 测试
fun main() {
    val queue = MyQueue()
    queue.push(1)
    queue.push(2)
    println(queue.peek()) // 1（头部元素）
    println(queue.pop()) // 1（删除头部）
    println(queue.empty()) // false
}
```

**复杂度：**

push：O(1)。

pop/peek： amortized O(1)（每个元素最多转移一次，整体平均O(1)）。

空间复杂度：O(n)（存储n个元素）。

3、用两个队列实现栈（push/pop/top/empty）

**题目：**用两个队列实现栈的基本操作：push(x)（顶部插入）、pop()（顶部删除并返回）、top()（返回顶部元素）、empty()（判断是否为空）。

**思路：**栈是“后进先出（LIFO）”，队列是“先进先出（FIFO）”，用两个队列模拟栈：

主队列（queue1）：存储大部分元素。

辅助队列（queue2）：临时存储元素。

核心逻辑：push(x)：直接加入queue1，pop()：将queue1中除最后一个元素外的所有元素移到queue2，弹出queue1的最后一个元素（栈顶），再交换queue1和queue2的引用，top()：同pop()，但不移除最后一个元素，而是返回它，empty()：queue1为空则栈空。

**代码实现：**

```kotlin
class MyStack {
    private val queue1 = ArrayDeque<Int>() // 主队列
    private val queue2 = ArrayDeque<Int>() // 辅助队列
    // 顶部插入元素
    fun push(x: Int) {
        queue1.add(x)
    }
    // 顶部删除并返回
    fun pop(): Int {
        // 将queue1除最后一个元素外的所有元素移到queue2
        while (queue1.size > 1) {
            queue2.add(queue1.removeFirst())
        }
        // 弹出queue1的最后一个元素（栈顶）
        val top = queue1.removeFirst()
        // 交换队列引用（queue2变为主队列）
        val temp = queue1
        queue1 = queue2
        queue2 = temp
        return top
    }
    // 返回顶部元素
    fun top(): Int {
        // 复用pop()逻辑，但保留最后一个元素
        while (queue1.size > 1) {
            queue2.add(queue1.removeFirst())
        }
        val top = queue1.first()
        // 将最后一个元素也移到queue2（保持结构）
        queue2.add(queue1.removeFirst())
        // 交换队列引用
        val temp = queue1
        queue1 = queue2
        queue2 = temp
        return top
    }
    // 判断是否为空
    fun empty(): Boolean {
        return queue1.isEmpty()
    }
}
// 测试
fun main() {
    val stack = MyStack()
    stack.push(1)
    stack.push(2)
    println(stack.top()) // 2（栈顶）
    println(stack.pop()) // 2（删除栈顶）
    println(stack.empty()) // false
}
```

**复杂度：**

push：O(1)。

pop/top：O(n)（需移动n-1个元素）。

空间复杂度：O(n)（存储n个元素）。

4、设计O(1)获取最小元素的栈（辅助栈）

**题目：**设计一个栈，支持push、pop、top操作，并能在O(1)时间内检索到最小元素。

**思路：**用主栈存储所有元素，辅助栈存储当前最小值：

push(x)：主栈压入x，若辅助栈为空或x≤辅助栈顶（当前最小值），则辅助栈也压入x（确保辅助栈顶始终是当前最小值）。

pop()：主栈弹出元素，若弹出的元素等于辅助栈顶，则辅助栈也弹出（更新最小值）。

getMin()：直接返回辅助栈顶元素。

**代码实现：**

```kotlin
class MinStack {
    private val mainStack = ArrayDeque<Int>() // 主栈
    private val minStack = ArrayDeque<Int>() // 辅助栈（存储最小值）
    fun push(val: Int) {
        mainStack.push(val)
        // 辅助栈为空或当前值≤栈顶（当前最小值），则入栈
        if (minStack.isEmpty() || val <= minStack.peek()) {
            minStack.push(val)
        }
    }
    fun pop() {
        val top = mainStack.pop()
        // 若弹出的是当前最小值，辅助栈同步弹出
        if (top == minStack.peek()) {
            minStack.pop()
        }
    }
    fun top(): Int {
        return mainStack.peek()
    }
    fun getMin(): Int {
        return minStack.peek()
    }
}
// 测试
fun main() {
    val minStack = MinStack()
    minStack.push(-2)
    minStack.push(0)
    minStack.push(-3)
    println(minStack.getMin()) // -3
    minStack.pop()
    println(minStack.top()) // 0
    println(minStack.getMin()) // -2
}
```

**复杂度：**

所有操作（push/pop/top/getMin）：O(1)。

空间复杂度：O(n)（辅助栈最坏情况存储n个元素）。

5、滑动窗口最大值（固定窗口，遍历找最大值）

**题目：**给定整数数组nums和整数k，找出所有长度为k的连续子数组（滑动窗口）中的最大值（如nums = \[1,3,-1,-3,5,3,6,7\], k = 3，结果为\[3,3,5,5,6,7\]）。

**思路：**暴力法（符合“遍历找最大值”要求）：

1、窗口从索引0开始，每次向右移动1位，共移动n - k + 1次（n为数组长度）

2、对每个窗口（\[i, i+k-1\]），遍历其中k个元素，找出最大值并加入结果。

**代码实现：**

```kotlin
fun maxSlidingWindow(nums: IntArray, k: Int): IntArray {
    val n = nums.size
    if (n == 0 || k == 0) return intArrayOf()
    val result = IntArray(n - k + 1) // 结果长度为n - k + 1
    for (i in 0..n - k) {
        var max = nums[i]
        // 遍历当前窗口[i, i+k-1]找最大值
        for (j in i until i + k) {
            if (nums[j] > max) {
                max = nums[j]
            }
        }
        result[i] = max
    }
    return result
}
// 测试
fun main() {
    val nums = intArrayOf(1,3,-1,-3,5,3,6,7)
    println(maxSlidingWindow(nums, 3).contentToString()) // [3, 3, 5, 5, 6, 7]
}
```

**复杂度：**

时间复杂度：O(n\*k)（n-k+1个窗口，每个窗口遍历k个元素）。

空间复杂度：O(n)（存储结果，长度为n-k+1）。

6、逆波兰表达式求值（如\["2","1","+","3","\*"\]返回9）

**题目：**根据逆波兰表达式（后缀表达式）计算结果（运算符仅包含+、-、\*、/，且除数不为0）。

**思路：**逆波兰表达式的特点：运算符在操作数之后，适合用栈计算：

1、遍历表达式，遇到数字则入栈。

2、遇到运算符则弹出栈顶两个元素（b和a，注意顺序：a op b）。

3、计算a op b的结果，入栈。

4、遍历结束后，栈中仅剩一个元素，即为结果。

**代码实现：**

```kotlin
fun evalRPN(tokens: Array<String>): Int {
    val stack = ArrayDeque<Int>()
    for (token in tokens) {
        when (token) {
            "+" -> {
                val b = stack.pop()
                val a = stack.pop()
                stack.push(a + b)
            }
            "-" -> {
                val b = stack.pop()
                val a = stack.pop()
                stack.push(a - b)
            }
            "*" -> {
                val b = stack.pop()
                val a = stack.pop()
                stack.push(a * b)
            }
            "/" -> {
                val b = stack.pop()
                val a = stack.pop()
                stack.push(a / b) // 题目保证除数不为0，且结果为整数
            }
            else -> {
                // 数字入栈
                stack.push(token.toInt())
            }
        }
    }
    return stack.pop()
}
// 测试
fun main() {
    println(evalRPN(arrayOf("2","1","+","3","*"))) // 9（(2+1)*3）
    println(evalRPN(arrayOf("4","13","5","/","+"))) // 6（4 + (13/5)）
}
```

**复杂度：**

时间复杂度：O(n)（遍历表达式一次，每个元素入栈/出栈一次）

空间复杂度：O(n)（栈最多存储n/2个数字）。

7、字符串解码（如"3\[a2\[bc\]\]"解码为"abcbcabcbcabcbc"）

**题目：**给定编码的字符串（如k\[encoded\_string\]，k为正整数，encoded\_string为可包含字母和嵌套编码），返回解码后的字符串（k表示将encoded\_string重复k次）。

**思路：**栈用于处理嵌套结构（内层编码需先解码），需两个栈：

数字栈：存储当前编码的重复次数k

字符串栈：存储当前层级的前缀字符串。

核心逻辑：

1、遍历字符串，遇到\*\*数字\*\*时累计（可能是多位数，如10\[a\]）

2、遇到'\['时：将当前累计的数字和前缀字符串入栈，重置数字和当前字符串

3、遇到'\]'时：弹出数字栈的k和字符串栈的前缀，当前字符串 = 前缀 + 当前字符串重复k次

4、遇到字母时：直接拼接到当前字符串。

**代码实现：**

```kotlin
fun decodeString(s: String): String {
    val numStack = ArrayDeque<Int>() // 存储重复次数
    val strStack = ArrayDeque<String>() // 存储前缀字符串
    var currentNum = 0 // 当前累计的数字
    var currentStr = "" // 当前构建的字符串
    for (c in s) {
        when {
            c.isDigit() -> {
                // 累计多位数（如"123" → 123）
                currentNum = currentNum * 10 + (c - '0')
            }
            c == '[' -> {
                // 入栈并重置
                numStack.push(currentNum)
                strStack.push(currentStr)
                currentNum = 0
                currentStr = ""
            }
            c == ']' -> {
                // 出栈并拼接
                val k = numStack.pop()
                val prevStr = strStack.pop()
                currentStr = prevStr + currentStr.repeat(k)
            }
            else -> {
                // 字母直接拼接
                currentStr += c
            }
        }
    }
    return currentStr
}
// 测试
fun main() {
    println(decodeString("3[a2[bc]]")) // "abcbcabcbcabcbc"
    println(decodeString("2[abc]3[cd]ef")) // "abcabccdcdcdef"
    println(decodeString("10[a]")) // "aaaaaaaaaa"
}
```

**复杂度：**

时间复杂度：O(n)（遍历字符串一次，重复拼接的总次数与解码后长度线性相关）

空间复杂度：O(n)（栈存储的数字和字符串总长度不超过n）。

**8、栈与队列应用总结**

栈与队列的核心是利用其“LIFO”和“FIFO”特性解决特定问题：括号匹配：栈的“后进先出”完美匹配左右括号的嵌套关系，栈与队列互转：通过辅助结构弥补两种数据结构的特性差异，最小栈：辅助栈同步记录最小值，实现O(1)查询，滑动窗口最大值：暴力法通过遍历窗口内元素找最大值（适合基础场景），逆波兰表达式：栈的顺序处理契合后缀表达式的运算逻辑，字符串解码：栈处理嵌套编码，先解内层再拼外层，逐层扩展，这些场景在Android开发中也有体现（如括号校验、表达式计算、嵌套数据解析等），掌握栈与队列的操作逻辑能有效提升复杂场景的处理能力。

## 四：Android算法基础进阶总结

本文通过数组与字符串进阶、链表进阶、栈与队列应用三大模块的多道经典题目，系统梳理了数据结构进阶场景的核心解题思维与技巧，核心要点可总结如下。

#### **一、核心技巧与模块特性沉淀**

**数组与字符串进阶：**

多元素组合（三数之和 / 四数之和）：排序 + 双指针是核心框架，「多层去重」是关键约束（固定元素去重、指针去重），既保证结果唯一性，又将时间复杂度从 O (n³) 优化至 O (n²)。

高效查找与匹配：盛最多水的容器用「双指针 + 贪心」（移动较矮壁）实现 O (n) 遍历，最长回文子串用「中心扩展法」覆盖奇偶长度，避免暴力枚举，字符串排列判断用「滑动窗口 + 字符计数」，通过固定窗口匹配字符分布，实现 O (n) 效率。

空间优化：找重复元素、最小未出现正整数均利用「值与索引的映射关系」实现原地标记，满足 O (1) 空间约束。

**链表进阶：**

指针协同技巧：快慢指针解决环检测、中间节点查找（利用速度差简化逻辑），双指针（距离差、交叉遍历）解决删除倒数第N个节点、公共节点查找（一次遍历完成需求）。

边界与局部操作：虚拟头节点始终是简化头节点删除 / 插入的「万能工具」，区间反转通过「定位前驱节点 + 局部指针调整」，实现链表局部结构的重构，奇偶分离则通过双指针分别构建子链表，最后拼接，保证 O (n) 时间与 O (1) 空间。

**栈与队列应用：**

特性适配场景：栈的「LIFO」特性完美匹配括号匹配、嵌套解码、逆波兰表达式求值（处理嵌套 / 顺序依赖），队列的「FIFO」特性通过双队列模拟栈、双栈模拟队列，实现数据结构特性的灵活转换。

辅助结构优化：最小栈用「主栈 + 辅助栈」同步记录最小值，实现 O (1) 查询，滑动窗口最大值（暴力法）通过窗口遍历满足基础需求，进阶可结合单调队列优化至 O (n)，核心是「维护窗口内的最大值序列」。

#### **二、共性解题思维**

「组合技巧优先」：进阶问题很少依赖单一技巧，更多是「排序 + 双指针」「虚拟头节点 + 局部反转」「辅助栈 + 主栈」的组合，核心是根据问题约束（如去重、O (1) 空间）选择适配的技巧组合。

「边界处理先行」：复杂场景的边界条件（如数组为空、链表头节点操作、嵌套结构终止）是易错点，优先处理边界（如空值判断、虚拟头节点占位）能简化后续逻辑。

「空间换时间 / 时间换空间」：根据题目约束灵活选择，如用辅助栈换取 O (1) 查询效率（最小栈），用排序换取去重便利性（三数之和），或用原地标记避免额外空间（找重复元素）。

#### **三、学习价值与后续拓展**

这些进阶题目本质是「基础技巧的复杂场景迁移」，掌握它们不仅能应对面试中的中高难度算法题，更能在实际开发中高效处理复杂数据（如嵌套文本解析、链式消息队列、表达式计算等），后续可基于本文内容拓展学习：数组的滑动窗口进阶（单调队列优化）、字符串的 KMP模式匹配算法、链表的深拷贝（含随机指针）、栈与队列的单调结构应用（如单调栈解决Next Greater Element问题）等，算法学习的核心是「模型化思维」：将复杂问题转化为熟悉的核心模型（如双指针、栈模拟），再通过技巧组合解决约束条件，建议结合本文题目反复练习，固化解题思维，逐步构建完整的算法知识体系。
