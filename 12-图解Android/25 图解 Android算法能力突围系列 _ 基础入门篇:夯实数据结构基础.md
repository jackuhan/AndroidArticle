# Android算法能力突围系列 | 基础入门篇：夯实数据结构基础

> 原文链接：https://mp.weixin.qq.com/s/1hC7FzIWwzpjOtrc5dWK5g
> 公众号：图解Android开发
> 发布时间：2025-12-15

---

数据结构与算法是计算机科学的核心基石，而数组、字符串、链表作为最基础且高频使用的数据结构，贯穿了从编程入门到工程实践的全流程，无论是Android开发中的文本解析、数据展示，还是后端系统的逻辑处理，都离不开对这些基础结构的灵活运用，对于初学者而言，掌握它们的核心操作与解题思路，不仅能快速提升代码效率（如优化时间/空间复杂度），更能建立起 “用合适的数据结构解决问题” 的思维模式。

本文聚焦数组、字符串、链表三大基础模块，精选了20+道经典入门题目，涵盖 “增删改查” 核心操作与场景化问题（如两数之和、回文判断、链表反转等），每道题均提供清晰的解题思路、Kotlin实现代码及复杂度分析，兼顾理论与实践，同时注重技巧提炼，如数组的 “双指针法”、字符串的 “不可变特性处理”、链表的 “虚拟头节点技巧” 等，帮助读者举一反三，无论你是编程入门者，还是希望夯实基础的开发者，都能通过本文系统掌握核心知识点，为后续学习滑动窗口、动态规划等复杂算法筑牢根基。

## 知识点汇总：

![图片](assets/25-android-suanfanenglituweixilie-jichurumenpian/01-100001160.png)

## 一、数组基础

### 1、两数之和（数组中找和为目标值的两个索引）

**题目：**给定一个整数数组nums和一个目标值target，请找出数组中两个数，使它们的和等于目标值，返回这两个数的索引（假设数组中存在唯一解，且不使用同一个元素）。

**思路：**暴力解法需双重循环（O(n²)），效率低。

**优化方案：**用哈希表（HashMap）存储遍历过的元素值与索引，遍历过程中计算「目标值 - 当前元素」的差值，若差值在哈希表中存在，则直接返回两个索引。

**代码实现：**

```kotlin
fun twoSum(nums: IntArray, target: Int): IntArray {
    val map = hashMapOf<Int, Int>() // 存储「元素值 -> 索引」
    for ((index, num) in nums.withIndex()) {
        val complement = target - num
        if (map.containsKey(complement)) {
            // 找到差值，返回两个索引
            return intArrayOf(map[complement]!!, index)
        }
        map[num] = index // 未找到则存入当前元素
    }
    throw IllegalArgumentException("No solution") // 题目保证有解，此处仅为兜底
}
```

**复杂度：**

时间复杂度：O(n)（仅遍历一次数组）。

空间复杂度：O(n)（哈希表最多存储n个元素）。

2、数组原地反转（不使用额外数组）

**题目：**将数组中的元素原地反转（即不借助额外数组，直接修改原数组）。

**思路：**双指针法：左指针从数组头部开始，右指针从尾部开始，交换两指针指向的元素，然后左指针右移、右指针左移，直到两指针相遇。

**代码实现：**

```kotlin
fun reverseArray(nums: IntArray) {
    var left = 0
    var right = nums.lastIndex
    while (left < right) {
        // 交换left和right位置的元素
        val temp = nums[left]
        nums[left] = nums[right]
        nums[right] = temp
        left++
        right--
    }
}
```

**复杂度：**

时间复杂度：O(n)（需遍历半个数组）。

空间复杂度：O(1)（仅用常数级额外空间）。

3、一次遍历找数组的最大值与最小值

**题目：**仅遍历一次数组，找出其中的最大值和最小值。

**思路：**初始化max和min为数组第一个元素，从第二个元素开始遍历，每次比较当前元素与max、min，更新二者的值，遍历结束后直接返回max和min（相比两次遍历，效率提升一倍）。

**代码实现：**

```kotlin
fun findMaxAndMin(nums: IntArray): Pair<Int, Int> {
    if (nums.isEmpty()) throw IllegalArgumentException("Array is empty")
    var max = nums[0]
    var min = nums[0]
    for (i in 1 until nums.size) {
        if (nums[i] > max) max = nums[i]
        if (nums[i] < min) min = nums[i]
    }
    return Pair(max, min)
}
```

**复杂度：**

时间复杂度：O(n)（仅一次遍历）。

空间复杂度：O(1)（仅用常数级变量）。

### 4、有序数组原地删除重复元素（返回新长度）

**题目：**给定一个非严格递增的有序数组，原地删除重复元素，使每个元素只出现一次，返回删除后数组的新长度（不考虑超出新长度的元素）。

**思路：**因数组有序，重复元素必然相邻，可用双指针法：慢指针slow：指向当前不重复元素的最后一个位置，快指针fast：遍历数组，寻找与slow指向元素不同的元素，当nums\[fast\] != nums\[slow\]时，将fast元素赋值给slow+1位置，slow右移，最终slow+1即为新长度。

**代码实现：**

```kotlin
fun removeDuplicates(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    var slow = 0
    for (fast in 1 until nums.size) {
        if (nums[fast] != nums[slow]) {
            slow++
            nums[slow] = nums[fast] // 覆盖重复元素
        }
    }
    return slow + 1 // 新长度为慢指针索引+1
}
```

**复杂度：**

时间复杂度：O(n)（仅遍历一次数组）。

空间复杂度：O(1)（原地修改，无额外空间）。

5、合并两个有序数组（生成新的有序数组）

**题目：**给定两个非严格递增的有序数组nums1和nums2，合并为一个新的有序数组（新数组同样递增）。

**思路：**双指针法：指针i指向nums1头部，指针j指向nums2头部，比较nums1\[i\]和nums2\[j\]，将较小的元素加入结果数组，同时移动对应指针，当一个数组遍历结束后，将另一个数组剩余元素直接加入结果。

**代码实现：**

```kotlin
fun mergeSortedArrays(nums1: IntArray, nums2: IntArray): IntArray {
    val result = IntArray(nums1.size + nums2.size)
    var i = 0 // nums1 指针
    var j = 0 // nums2 指针
    var k = 0 // 结果数组指针
    while (i < nums1.size && j < nums2.size) {
        if (nums1[i] <= nums2[j]) {
            result[k] = nums1[i]
            i++
        } else {
            result[k] = nums2[j]
            j++
        }
        k++
    }
    // 处理剩余元素
    while (i < nums1.size) {
        result[k] = nums1[i]
        i++
        k++
    }
    while (j < nums2.size) {
        result[k] = nums2[j]
        j++
        k++
    }
    return result
}
```

**复杂度：**

时间复杂度：O(m + n)（m、n为两数组长度，需遍历所有元素）。

空间复杂度：O(m + n)（结果数组长度为两数组之和）。

6、找数组中出现次数超过一半的数字（简单统计法）

**题目：**找出数组中出现次数超过数组长度一半的数字（假设数组非空，且一定存在这样的数字）。

**思路：**摩尔投票法（简单统计的最优解）：遍历数组，维护一个「候选数字」和「计数」：若计数为0，将当前数字设为候选，若当前数字与候选相同，计数+1，否则，计数-1，因目标数字出现次数超过一半，最终候选数字必为目标（抵消后仍会剩余）。

**代码实现：**

```kotlin
fun findMajorityElement(nums: IntArray): Int {
    var candidate = nums[0]
    var count = 1
    for (i in 1 until nums.size) {
        if (count == 0) {
            candidate = nums[i] // 计数为0时更新候选
        }
        count += if (nums[i] == candidate) 1 else -1
    }
    return candidate
}
```

**复杂度：**

时间复杂度：O(n)（仅遍历一次数组）。

空间复杂度：O(1)（仅用常数级变量）。

7、数组向右旋转k步（如\[1,2,3\]旋转1步为\[3,1,2\]）

**题目：**将数组向右旋转k步（旋转后，末尾k个元素移到数组头部）。

**思路：**优化方案（反转法，避免使用额外数组）：

1、处理k可能大于数组长度的情况（k=k%nums.size，旋转n步与旋转0步等价）。

2、反转整个数组。

3、反转前k个元素。

4、反转剩余n-k个元素。

示例：\[1,2,3,4,5\] 旋转2步：

反转整个数组 → \[5,4,3,2,1\]。

反转前2个 → \[4,5,3,2,1\]。

反转剩余3个 → \[4,5,1,2,3\]（结果）。

**代码实现：**

```kotlin
fun rotateArray(nums: IntArray, k: Int) {
    if (nums.isEmpty()) return
    val n = nums.size
    val steps = k % n // 处理k >= n的情况
    if (steps == 0) return // 旋转0步无需操作

    // 反转整个数组
    reverse(nums, 0, n - 1)
    // 反转前steps个元素
    reverse(nums, 0, steps - 1)
    // 反转剩余元素
    reverse(nums, steps, n - 1)
}
// 辅助函数：反转数组从start到end的元素
private fun reverse(nums: IntArray, start: Int, end: Int) {
    var left = start
    var right = end
    while (left < right) {
        val temp = nums[left]
        nums[left] = nums[right]
        nums[right] = temp
        left++
        right--
    }
}
```

**复杂度：**

时间复杂度：O(n)（三次反转共遍历n个元素）。

空间复杂度：O(1)（原地修改，无额外空间）。

8、找0~n-1范围内缺失的数字（数组长度为n-1）

**题目：**一个长度为n-1的整数数组，元素为0~n-1中的n-1个不同数字，找出缺失的那个数字。

**思路：**数学公式法：0~n-1的总和为 n\*(n-1)/2，用总和减去数组元素的和，差值即为缺失的数字。

**代码实现：**

```kotlin
fun findMissingNumber(nums: IntArray): Int {
    val n = nums.size + 1 // 因数组长度为n-1，原范围是0~n-1
    val total = n * (n - 1) / 2 // 0~n-1的总和
    val sum = nums.sum() // 数组元素的和
    return total - sum
}
```

**复杂度：**

时间复杂度：O(n)（计算数组和需遍历一次）。

空间复杂度：O(1)（仅用常数级变量）。

**9、数组基础总结**

以上8题均为数组基础算法，核心思路围绕「双指针」「哈希表」「数学公式」等基础技巧，重点考察对时间/空间复杂度的优化能力，掌握这些题目，能为后续复杂算法（如滑动窗口、动态规划）打下坚实基础。

二：字符串基础

1、字符串原地反转（基于char数组操作）

**题目：**将字符串原地反转（不借助额外字符串，基于char数组操作实现）。

**思路：**

1、字符串在Kotlin中是不可变的（每次修改都会创建新对象），因此需先转为CharArray（可变）。

2、双指针法：左指针从数组头部开始，右指针从尾部开始，交换两指针指向的字符，直到两指针相遇。

3、最后将char数组转回字符串。

**代码实现：**

```kotlin
fun reverseString(s: String): String {
    if (s.isEmpty()) return s
    val chars = s.toCharArray() // 转为可变char数组
    var left = 0
    var right = chars.lastIndex
    while (left < right) {
        // 交换左右指针的字符
        val temp = chars[left]
        chars[left] = chars[right]
        chars[right] = temp
        left++
        right--
    }
    return chars.concatToString() // 转回字符串
}
```

**复杂度：**

时间复杂度：O(n)（n为字符串长度，需遍历半个数组）。

空间复杂度：O(n)（char数组占用n个空间，因字符串不可变，无法真正做到O(1)原地修改）。

2、判断字符串是否为回文串（忽略大小写和非字母数字）

**题目：**判断一个字符串是否为回文串（正读和反读一致），需忽略大小写（如'A'与'a'视为相同）和非字母数字字符（如空格、标点）。

**思路：**

预处理：过滤字符串中的非字母数字字符，并统一转为小写（或大写）。

双指针验证：左指针从头部、右指针从尾部向中间移动，逐个比较字符是否相等，若有不相等则不是回文串。

**代码实现：**

```kotlin
fun isPalindrome(s: String): Boolean {
    if (s.isEmpty()) return true
    val filtered = s.filter { it.isLetterOrDigit() }.lowercase() // 过滤非字母数字并转小写
    var left = 0
    var right = filtered.lastIndex
    while (left < right) {
        if (filtered[left] != filtered[right]) {
            return false
        }
        left++
        right--
    }
    return true
}
```

**示例：**输入"A man, a plan, a canal: Panama"→过滤后为"amanaplanacanalpanama"→是回文串（返回true），输入"race a car"→过滤后为 "raceacar"→不是回文串（返回false）。

**复杂度：**

时间复杂度：O(n)（过滤和双指针遍历均为O(n)）。

空间复杂度：O(n)（过滤后的字符串占用O(n)空间）。

3、统计字符串中各字符的出现次数（哈希表/数组实现）

**题目：**统计字符串中每个字符（含字母、数字、符号等）出现的次数，返回统计结果。

**思路：**

若字符为ASCII字符（范围0-127），可用IntArray(128)存储次数（更高效）。

若字符可能包含Unicode（如中文、特殊符号），需用HashMap<Char, Int>。

遍历字符串，对每个字符递增对应计数。

**代码实现（哈希表版，通用场景）：**

```kotlin
fun countCharacters(s: String): Map<Char, Int> {
    val countMap = hashMapOf<Char, Int>()
    for (c in s) {
        // 若存在则+1，否则初始化为1
        countMap[c] = countMap.getOrDefault(c, 0) + 1
    }
    return countMap
}
```

**代码实现（数组版，ASCII字符专用）：**

```kotlin
fun countAsciiCharacters(s: String): IntArray {
    val counts = IntArray(128) // ASCII字符范围0-127
    for (c in s) {
        counts[c.code]++ // 字符转ASCII码作为数组索引
    }
    return counts
}
```

**示例：**输入 "abacb" → 哈希表结果为 {'a':2, 'b':2, 'c':1}。

**复杂度：**

时间复杂度：O(n)（遍历一次字符串）。

空间复杂度：O(1)（数组版，固定128长度）或O(k)（哈希表版，k为不同字符数量，最多n）。

4、找多个字符串的最长公共前缀

**题目：**给定一个字符串数组，找出所有字符串的最长公共前缀（若不存在则返回空字符串）。

**思路：**

1、以数组中第一个字符串为基准，逐个比较其他字符串的对应位置字符。

2、遍历基准字符串的每个字符，检查其他字符串在相同索引是否有相同字符：若所有字符串均匹配，则继续下一个字符，若有不匹配或某个字符串已结束，则当前索引前的子串即为最长公共前缀。

**代码实现：**

```kotlin
fun longestCommonPrefix(strs: Array<String>): String {
    if (strs.isEmpty()) return ""
    val first = strs[0]
    // 遍历第一个字符串的每个字符
    for (i in first.indices) {
        val c = first[i]
        // 检查其他字符串的第i个字符
        for (j in 1 until strs.size) {
            // 若超出其他字符串长度或字符不匹配，返回前缀
            if (i >= strs[j].length || strs[j][i] != c) {
                return first.substring(0, i)
            }
        }
    }
    // 第一个字符串本身就是公共前缀
    return first
}
```

**示例：**

输入 \["flower","flow","flight"\] → 最长公共前缀为 "fl"。

输入 \["dog","racecar","car"\] → 无公共前缀，返回 ""。

**复杂度：**

时间复杂度：O(m\*n)（m为第一个字符串长度，n为数组长度）。

空间复杂度：O(1)（仅用常数级变量）。

5、字符串指定字符替换（如将所有'a'替换为'b'）

**题目：**将字符串中所有目标字符（如'a'）替换为指定字符（如'b'），返回新字符串。

**思路：**字符串不可变，需转为CharArray遍历修改，遍历数组，若字符与目标字符相同则替换为指定字符，最后转回字符串。

**代码实现：**

```kotlin
fun replaceChar(s: String, target: Char, replacement: Char): String {
    if (s.isEmpty()) return s
    val chars = s.toCharArray()
    for (i in chars.indices) {
        if (chars[i] == target) {
            chars[i] = replacement
        }
    }
    return chars.concatToString()
}
```

**示例：** 输入 s = "apple", target = 'p', replacement = 'x' → 输出 "axxle"。

**复杂度：**

时间复杂度：O(n)（遍历一次字符串）。

空间复杂度：O(n)（char数组占用n个空间）。

6、按分隔符分割字符串（如按逗号分割）

**题目：**将字符串按指定分隔符（如逗号','）分割为子串列表，连续分隔符视为单个分隔符（如"a,,b"分割后为\["a", "b"\]）。

**思路：**

1、遍历字符串，记录每个子串的起始索引（start）。

2、遇到分隔符时，若start小于当前索引（说明存在非空内容），则截取\[start, 当前索引)作为子串，添加到列表，同时更新start为当前索引+1。

3、遍历结束后，需处理最后一个子串（若start小于字符串长度）。

**代码实现：**

```kotlin
fun splitString(s: String, delimiter: Char): List<String> {
    val result = mutableListOf<String>()
    var start = 0
    for (i in s.indices) {
        if (s[i] == delimiter) {
            if (start < i) { // 避免连续分隔符导致的空串
                result.add(s.substring(start, i))
            }
            start = i + 1 // 移动起始位置到分隔符后
        }
    }
    // 处理最后一个子串
    if (start < s.length) {
        result.add(s.substring(start))
    }
    return result
}
```

**示例：**输入s = "hello,world,,kotlin", delimiter = ',' → 输出 \["hello", "world", "kotlin"\]。

**复杂度：**

时间复杂度：O(n)（遍历一次字符串，子串截取总耗时O(n)）。

空间复杂度：O(k)（k为分割后子串总数，最多n）。

7、对比String、StringBuilder、StringBuffer的拼接效率

**题目：**分析并对比String、StringBuilder、StringBuffer在字符串拼接场景下的效率差异。

**核心原理：**

String：不可变对象，每次拼接（+或plus()）都会创建新的String对象，复制原有内容并添加新内容，效率低。

StringBuilder：可变对象，内部用char数组存储，拼接时直接在数组中追加（数组满时扩容），非线程安全，效率高。

StringBuffer：功能与StringBuilder一致，但方法加了synchronized修饰，线程安全，效率略低于StringBuilder。

**测试代码：**

```kotlin
fun compareConcatEfficiency() {
    val count = 10_000 // 拼接次数
    val content = "a" // 每次拼接的内容
    // 测试String拼接
    var str = ""
    val strStart = System.currentTimeMillis()
    repeat(count) {
        str += content
    }
    val strTime = System.currentTimeMillis() - strStart
    // 测试StringBuilder拼接
    val sb = StringBuilder()
    val sbStart = System.currentTimeMillis()
    repeat(count) {
        sb.append(content)
    }
    val sbTime = System.currentTimeMillis() - sbStart
    // 测试StringBuffer拼接
    val sbf = StringBuffer()
    val sbfStart = System.currentTimeMillis()
    repeat(count) {
        sbf.append(content)
    }
    val sbfTime = System.currentTimeMillis() - sbfStart
    println("String拼接耗时：$strTime ms")
    println("StringBuilder拼接耗时：$sbTime ms")
    println("StringBuffer拼接耗时：$sbfTime ms")
}
```

**测试结果（示例）：**

String拼接耗时：1200 ms

StringBuilder拼接耗时：1 ms

StringBuffer拼接耗时：3 ms

**结论：**少量拼接（如几次）：三者差异可忽略，大量拼接（如循环中）：优先用StringBuilder（非线程安全场景）或StringBuffer（线程安全场景），避免用String。

**8、字符串基础总结**

字符串算法的核心是利用其「不可变特性」与「字符序列特性」：涉及修改操作（反转、替换）时，需转为CharArray处理，涉及查找/统计（回文、计数）时，双指针和哈希表是常用工具，拼接操作需根据场景选择String（少量）、StringBuilder（大量非线程安全）或StringBuffer（大量线程安全），掌握这些基础操作，能有效解决Android开发中字符串处理场景（如文本解析、格式转换等）。

三：链表基础

1、单链表的创建与遍历（实现节点类+遍历逻辑）

**题目：**实现单链表的节点类，并完成链表的创建（从数据序列构建）与遍历（打印所有节点值）。

**核心概念：**单链表由「节点」组成，每个节点包含「数据域」（存储值）和「指针域」（指向后继节点，null表示尾节点）。

**思路：**

1\. 定义节点类ListNode，包含value（数据）和next（后继指针）。

2\. 创建链表：从数据序列（如数组）依次构建节点，前一个节点的next指向后一个节点。

3\. 遍历链表：从表头节点开始，依次访问每个节点的value，直到next为null。

**代码实现：**

```kotlin
// 定义单链表节点类
class ListNode(val value: Int) {
    var next: ListNode? = null // 后继节点，默认null
}
// 从数组创建单链表（返回表头节点）
fun createLinkedList(values: IntArray): ListNode? {
    if (values.isEmpty()) return null
    val head = ListNode(values[0]) // 表头节点
    var current = head
    for (i in 1 until values.size) {
        current.next = ListNode(values[i]) // 新建节点并链接
        current = current.next!! // 移动到下一个节点
    }
    return head
}
// 遍历链表并打印所有节点值
fun traverseLinkedList(head: ListNode?) {
    var current = head
    val result = StringBuilder()
    while (current != null) {
        result.append("${current.value} -> ")
        current = current.next // 移动到下一个节点
    }
    result.append("null")
    println(result.toString())
}
// 测试
fun main() {
    val values = intArrayOf(1, 2, 3, 4, 5)
    val head = createLinkedList(values)
    traverseLinkedList(head) // 输出：1 -> 2 -> 3 -> 4 -> 5 -> null
}
```

**复杂度：**

创建链表：时间复杂度 O(n)（n为数据长度，需逐个创建节点），空间复杂度 O(n)（存储n个节点）。

遍历链表：时间复杂度 O(n)（访问所有节点），空间复杂度 O(1)（仅用常数级变量）。

2、单链表迭代反转（不使用递归）

**题目：**不使用递归，通过迭代方式反转单链表（如1->2->3->null反转后为3->2->1->null）。

**思路：** 核心是「指针反转」：通过3个指针（prev、current、next）记录当前节点及前后关系，逐个反转节点的指向。

1、初始化prev = null（反转后原表头变为尾节点，后继为null），current = head（当前待处理节点）。

2、遍历链表：保存current的后继节点（next = current.next），避免反转后丢失，反转current的指向（current.next = prev），移动prev和current到下一个位置（prev = current，current = next）。

3、遍历结束后，prev即为新的表头（原尾节点）。

**代码实现：**

```kotlin
// 迭代反转单链表（返回新表头）
fun reverseLinkedList(head: ListNode?): ListNode? {
    var prev: ListNode? = null
    var current = head
    while (current != null) {
        val next = current.next // 保存后继节点
        current.next = prev // 反转当前节点的指向
        prev = current // 移动prev到当前节点
        current = next // 移动current到下一个节点
    }
    return prev // prev成为新表头
}
// 测试
fun main() {
    val head = createLinkedList(intArrayOf(1, 2, 3, 4))
    println("反转前：")
    traverseLinkedList(head) // 1 -> 2 -> 3 -> 4 -> null

    val reversedHead = reverseLinkedList(head)
    println("反转后：")
    traverseLinkedList(reversedHead) // 4 -> 3 -> 2 -> 1 -> null
}
```

**复杂度：**

时间复杂度 O(n)（遍历一次链表）。

空间复杂度 O(1)（仅用3个指针变量）。

3、单链表删除所有指定值的节点

**题目：**删除单链表中所有值为 target 的节点（如链表 1->2->6->3->6->null，target=6，删除后为 1->2->3->null）。

**思路：** 需处理「头节点可能是目标值」的特殊情况，推荐用「虚拟头节点（dummy node）」简化逻辑如下。

1、创建dummy节点，其next指向原表头（dummy.next = head）。

2、用current指针从dummy开始遍历，通过current.next检查下一个节点是否为目标值：若current.next.value == target，则删除该节点（current.next = current.next.next），否则，移动current到下一个节点（current = current.next）。

3、遍历结束后，dummy.next即为删除后的新表头。

**代码实现：**

```kotlin
// 删除所有值为target的节点（返回新表头）
fun removeElements(head: ListNode?, target: Int): ListNode? {
    val dummy = ListNode(0) // 虚拟头节点（值无意义）
    dummy.next = head
    var current: ListNode? = dummy

    while (current?.next != null) {
        if (current.next?.value == target) {
            // 删除current的下一个节点
            current.next = current.next?.next
        } else {
            // 移动到下一个节点
            current = current.next
        }
    }
    return dummy.next // 新表头
}
// 测试
fun main() {
    val head = createLinkedList(intArrayOf(1, 2, 6, 3, 6))
    println("删除前：")
    traverseLinkedList(head) // 1 -> 2 -> 6 -> 3 -> 6 -> null

    val newHead = removeElements(head, 6)
    println("删除后：")
    traverseLinkedList(newHead) // 1 -> 2 -> 3 -> null
}
```

**复杂度：**

时间复杂度 O(n)（遍历一次链表）。

空间复杂度 O(1)（仅用常数级变量）。

4、单链表指定位置添加节点（头部/尾部/中间）

**题目：**在单链表的指定位置（头部：index=0，中间：index=k，尾部：index=链表长度）添加新节点。

**思路：**

1、特殊处理：若链表为空且添加位置为0，直接返回新节点。

2、头部添加（index=0）：新节点的next指向原表头，返回新节点作为新表头。

3、中间/尾部添加：找到目标位置的「前一个节点」（若index为n，需找到第n-1个节点），新节点的 next 指向「前一个节点的next」，「前一个节点的next」指向新节点。

4、若index超出链表长度（如链表长度为3，index=5），视为尾部添加。

**代码实现：**

```kotlin
// 在指定位置添加节点（返回新表头）
fun addNode(head: ListNode?, value: Int, index: Int): ListNode? {
    val newNode = ListNode(value)
    // 头部添加（index=0，或原链表为空）
    if (index == 0) {
        newNode.next = head
        return newNode
    }

    // 找目标位置的前一个节点（prev）
    var prev = head
    var currentIndex = 0
    // 遍历到index-1的位置，或链表尾部
    while (prev?.next != null && currentIndex < index - 1) {
        prev = prev.next
        currentIndex++
    }

    // 插入新节点（prev此时是index-1的节点，或尾节点）
    newNode.next = prev?.next
    prev?.next = newNode

    return head // 表头不变（除非头部添加）
}
// 测试
fun main() {
    var head = createLinkedList(intArrayOf(1, 3, 4))
    println("初始链表：")
    traverseLinkedList(head) // 1 -> 3 -> 4 -> null

    // 头部添加（index=0，值=0）
    head = addNode(head, 0, 0)
    println("头部添加后：")
    traverseLinkedList(head) // 0 -> 1 -> 3 -> 4 -> null

    // 中间添加（index=2，值=2）
    head = addNode(head, 2, 2)
    println("中间添加后：")
    traverseLinkedList(head) // 0 -> 1 -> 2 -> 3 -> 4 -> null

    // 尾部添加（index=5，值=5）
    head = addNode(head, 5, 5)
    println("尾部添加后：")
    traverseLinkedList(head) // 0 -> 1 -> 2 -> 3 -> 4 -> 5 -> null
}
```

**复杂度：**

时间复杂度 O(n)（最坏情况需遍历到链表尾部）。

空间复杂度 O(1)（仅用常数级变量）。

5、判断单链表是否为空（边界条件处理）

**题目：**判断一个单链表是否为空（无任何节点），需处理未初始化、表头为null等边界条件。

**思路：**单链表为空的核心标志是「表头节点为null」，但需考虑：链表未创建（head本身为null），链表已创建但无节点（head明确为null）。

**代码实现：**

```kotlin
// 判断单链表是否为空
fun isLinkedListEmpty(head: ListNode?): Boolean {
    return head == null
}
// 测试
fun main() {
    val emptyList: ListNode? = null
    val nonEmptyList = createLinkedList(intArrayOf(1))

    println("空链表判断：${isLinkedListEmpty(emptyList)}") // true
    println("非空链表判断：${isLinkedListEmpty(nonEmptyList)}") // false
}
```

**复杂度：**

时间复杂度 O(1)（直接判断表头是否为null）。

空间复杂度 O(1)（无额外空间）。

**6、链表基础总结**

单链表操作的核心是「指针管理」，需重点掌握：节点的创建与链接逻辑（next 指针的正确指向），迭代反转中「三指针」的协作（避免指针丢失），虚拟头节点的使用（简化头节点特殊情况的处理），边界条件的覆盖（空链表、单节点链表、操作位置越界等），这些基础操作是复杂链表算法（如环检测、合并链表）的前提，在Android开发中也常用于实现链表式数据结构（如自定义队列、栈）。

## 四：Android算法基础入门总结

本文通过数组、字符串、链表三大模块的经典题目，系统梳理了基础数据结构的核心解题逻辑与实践技巧，核心要点可总结如下。

#### **核心解题思想沉淀：**

双指针法：贯穿三大模块的通用技巧，适用于数组反转、去重、合并有序数组，字符串回文判断，链表遍历等场景，能有效将时间复杂度从 O (n²) 优化至 O (n)。

哈希表：解决 “快速查找” 类问题（如两数之和）的最优方案，以空间换时间，将查找效率从 O (n) 提升至 O (1)。

原地操作：数组、链表的 “原地修改”（如反转、去重）是面试高频考点，核心在于避免额外空间开销，依赖指针移动与元素覆盖实现。

边界处理：空值、临界索引（如链表头 / 尾）、特殊输入（如字符串非字母数字字符）是容易出错的点，需养成优先处理边界条件的习惯。

#### **各模块特性与技巧：**

数组：随机访问效率高，重点掌握双指针、数学公式（如缺失数字）、反转法（如旋转数组），兼顾时间与空间优化。

字符串：不可变性是关键特性，修改操作需依赖CharArray转换，常用技巧包括过滤预处理、哈希表计数、公共前缀匹配，拼接场景需根据需求选择 String/StringBuilder/StringBuffer。

链表：线性访问、动态扩容的特性使其适用于频繁增删场景，核心是指针管理，虚拟头节点可简化删除 / 添加操作的逻辑，迭代反转比递归更节省空间。

#### **学习价值与延伸：**

这些基础题目看似简单，却覆盖了算法设计的核心思维：“如何用最低的复杂度解决问题”，掌握它们后，不仅能应对面试中的基础算法题，更能在实际开发中写出高效、健壮的代码（如Android中的列表数据处理、文本格式化等场景），后续可基于这些基础拓展学习：数组进阶（滑动窗口、前缀和）、字符串匹配（KMP算法）、链表进阶（环形链表判断、中间节点查找）等内容，算法学习的核心在于 “理解思想+大量实践”，建议结合本文题目反复练习，熟练掌握各类技巧的适用场景，逐步构建完整的算法知识体系。
