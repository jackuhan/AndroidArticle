# Android算法能力突围系列 | 场景关联篇：结合开发实际

> 原文链接：https://mp.weixin.qq.com/s/aywwoK-PwRwboOVVT2DUUQ
> 公众号：图解Android开发
> 发布时间：2025-12-19

---

算法与数据结构并非只存在于面试题库中，而是Android开发中解决实际问题的“隐形利器”，从列表去重、数据合并到图片处理、缓存设计，很多高频开发场景的性能优化与功能实现，都离不开基础算法思维的支撑，例如RecyclerView列表的高效去重需要哈希表的快速查找能力，有序列表的插入优化依赖二分查找降低时间复杂度，图片压缩与像素处理则是数组操作的实际落地。

本文聚焦多个Android开发高频场景，将数组、哈希表、双指针、二分查找、优先级队列等基础算法与开发需求深度绑定，提供可直接复用的Kotlin实现方案，这些场景覆盖了列表处理、数据缓存、多媒体操作、文件路径匹配、消息调度等核心模块，既解决“功能实现”问题（如日志关键词统计、文件通配符匹配），也聚焦“性能优化”需求（如有序列表插入、LruCache缓存策略），每个方案都兼顾实用性与通用性，同时标注关键注意点（如内存优化、线程安全），帮助开发者将算法思维转化为实际开发能力，写出更高效、健壮的代码。

## 知识点汇总：

![图片](assets/29-android-suanfanenglituweixilie-changjingguanli/01-100001172.png)

## 一：RecyclerView列表高效处理

### 1、RecyclerView列表去重（基于实体唯一ID，原地去重）

需求：对RecyclerView的数据源（MutableList）进行原地去重，基于实体类的唯一ID（如uniqueId），保留第一个出现的元素，移除后续重复元素。

思路：遍历列表，用HashSet记录已出现的uniqueId，使用迭代器（Iterator）遍历，避免遍历中删除元素导致的索引异常，若当前元素的uniqueId已在集合中，通过迭代器移除，否则添加到集合中。

代码实现：

```kotlin
// 实体类示例：假设RecyclerView的item数据类型为Contact
data class Contact(val uniqueId: String, val name: String)
/**
* 对RecyclerView数据源进行原地去重（基于uniqueId）
* @param list 待去重的列表（原地修改）
*/
fun <T : Any> removeDuplicatesById(list: MutableList<T>, idGetter: (T) -> String) {
    val seenIds = HashSet<String>()
    val iterator = list.iterator()
    while (iterator.hasNext()) {
        val item = iterator.next()
        val id = idGetter(item)
        if (seenIds.contains(id)) {
            // 已存在，移除当前元素
            iterator.remove()
        } else {
            // 首次出现，记录ID
            seenIds.add(id)
        }
    }
}
// 测试
fun main() {
    val contacts = mutableListOf(
        Contact("1", "张三"),
        Contact("2", "李四"),
        Contact("1", "张三（重复）"), // uniqueId重复
        Contact("3", "王五"),
        Contact("2", "李四（重复）")  // uniqueId重复
    )
    // 传入获取uniqueId的lambda
    removeDuplicatesById(contacts) { it.uniqueId }
    println(contacts.map { it.name }) // 输出：[张三, 李四, 王五]
}
```

关键点：

1、原地去重避免创建新列表，减少内存开销。

2、迭代器remove()方法是安全删除集合元素的方式，避免ConcurrentModificationException。

3、通用化实现（通过idGetter lambda），适用于任何带唯一ID的实体类。

### 2、RecyclerView Item完全可见性判断（基于坐标计算）

需求：判断RecyclerView中指定position的Item是否完全可见（不被裁剪，完全显示在RecyclerView的可见区域内）。

思路：

获取RecyclerView可见区域：通过getGlobalVisibleRect获取其在屏幕上的可见矩形（rvRect）。

获取ItemView位置：通过findViewHolderForAdapterPosition获取Item对应的View，再用getGlobalVisibleRect获取其屏幕矩形（itemRect）。

判断包含关系：检查itemRect是否完全被rvRect包含（上下左右边界均在rvRect内）。

代码实现：

```kotlin
import android.graphics.Rect
import android.view.View
import androidx.recyclerview.widget.RecyclerView
/**
* 判断RecyclerView中指定position的Item是否完全可见
* @param recyclerView 目标RecyclerView
* @param position 待判断的Item位置
* @return 是否完全可见
*/
fun isItemFullyVisible(recyclerView: RecyclerView, position: Int): Boolean {
    // 1. 获取Item对应的View（可能为null，如未绑定或已回收）
    val viewHolder = recyclerView.findViewHolderForAdapterPosition(position) ?: return false
    val itemView = viewHolder.itemView
    if (itemView.visibility != View.VISIBLE) return false
    // 2. 获取RecyclerView的可见区域（全局坐标）
    val rvRect = Rect()
    recyclerView.getGlobalVisibleRect(rvRect)
    // 3. 获取ItemView的可见区域（全局坐标）
    val itemRect = Rect()
    itemView.getGlobalVisibleRect(itemRect)
    // 4. 判断ItemView是否完全在RecyclerView可见区域内
    return itemRect.left >= rvRect.left
            && itemRect.right <= rvRect.right
            && itemRect.top >= rvRect.top
            && itemRect.bottom <= rvRect.bottom
}
```

关键点：

1、findViewHolderForAdapterPosition可能返回null（Item未加载或已回收），需处理。

2、全局坐标确保不受父布局滚动影响（相对于屏幕原点）。

3、完全可见需满足所有边界均在RecyclerView可见区域内（无裁剪）。

### 3、有序列表插入优化（插入新元素保持有序且不重复）

需求：对已按升序排序的列表，插入新元素时保持有序且不重复（若元素已存在则不插入），要求优化插入效率。

思路：

二分查找定位：利用列表有序性，通过二分查找找到新元素的插入位置（第一个大于新元素的位置）。

去重检查：插入前检查目标位置的前一个元素是否等于新元素（若存在），避免重复。

高效插入：通过add(index, element)插入，二分查找将定位时间从O(n)降至O(log n)。

代码实现：

```kotlin
/**
* 向有序列表插入元素（保持升序，不重复）
* @param list 已排序的列表（升序）
* @param element 待插入元素
* @return 是否成功插入（未重复则返回true）
*/
fun <T : Comparable<T>> insertIntoSortedList(list: MutableList<T>, element: T): Boolean {
    // 1. 二分查找插入位置（第一个大于element的索引）
    val index = findInsertPosition(list, element)
    // 2. 检查是否重复（index>0时，前一个元素可能等于element）
    if (index > 0 && list[index - 1] == element) {
        return false // 已存在，不插入
    }
    // 3. 插入元素
    list.add(index, element)
    return true
}
/**
* 二分查找元素在有序列表中的插入位置（第一个大于element的索引）
*/
private fun <T : Comparable<T>> findInsertPosition(list: List<T>, element: T): Int {
    var left = 0
    var right = list.size
    while (left < right) {
        val mid = left + (right - left) / 2
        if (list[mid] > element) {
            right = mid
        } else {
            left = mid + 1
        }
    }
    return left
}
// 测试
fun main() {
    val list = mutableListOf(1, 3, 5, 7)
    insertIntoSortedList(list, 4) // 插入4
    println(list) // [1, 3, 4, 5, 7]
    insertIntoSortedList(list, 3) // 重复，不插入
    println(list) // [1, 3, 4, 5, 7]
    insertIntoSortedList(list, 9) // 插入末尾
    println(list) // [1, 3, 4, 5, 7, 9]
}
```

关键点：

1、二分查找是优化核心，将定位时间从线性搜索的O(n)降至O(log n)。

2、去重检查只需比较插入位置的前一个元素（因列表有序）。

3、适用于MutableList，插入操作本身为O(n)（数组复制），但整体比线性查找+插入更高效（尤其大数据量）。

## 二：数据合并与统计

### 1、有序联系人列表合并（按拼音排序的两个列表合并）

需求：两个联系人列表已按拼音升序排序，将其合并为一个按拼音升序的列表（去重，保留第一个出现的元素）。

思路：类似归并排序的“合并”步骤，利用双指针遍历两个有序列表：

1、初始化指针i=0（列表1）、j=0（列表2）。

2、比较两列表当前元素的拼音，将较小的元素加入结果列表（若相同则去重，只加一次）。

3、移动对应指针，重复步骤2，直到其中一个列表遍历完毕。

4、将剩余元素添加到结果列表。

代码实现：

```kotlin
// 联系人实体类（含拼音字段）
data class Contact(val id: String, val name: String, val pinyin: String)
/**
* 合并两个按拼音升序的联系人列表（去重）
* @param list1 有序列表1
* @param list2 有序列表2
* @return 合并后的有序列表
*/
fun mergeContactLists(list1: List<Contact>, list2: List<Contact>): List<Contact> {
    val result = mutableListOf<Contact>()
    var i = 0
    var j = 0
    while (i < list1.size && j < list2.size) {
        val contact1 = list1[i]
        val contact2 = list2[j]
        when {
            contact1.pinyin < contact2.pinyin -> {
                // 列表1元素更小，加入结果
                result.add(contact1)
                i++
            }
            contact1.pinyin > contact2.pinyin -> {
                // 列表2元素更小，加入结果
                result.add(contact2)
                j++
            }
            else -> {
                // 拼音相同（可能重复），只加一次（优先加列表1的）
                result.add(contact1)
                i++
                j++
            }
        }
    }
    // 添加剩余元素
    while (i < list1.size) {
        result.add(list1[i++])
    }
    while (j < list2.size) {
        result.add(list2[j++])
    }
    return result
}
// 测试
fun main() {
    val list1 = listOf(
        Contact("1", "张三", "zhangsan"),
        Contact("3", "王五", "wangwu")
    )
    val list2 = listOf(
        Contact("2", "李四", "lisi"),
        Contact("4", "赵六", "zhaoliu")
    )
    val merged = mergeContactLists(list1, list2)
    println(merged.map { it.name }) // 输出：[张三, 李四, 王五, 赵六]（按拼音排序）
}
```

关键点：

1、利用列表有序性，双指针遍历实现O(m+n)时间复杂度（m、n为两列表长度）。

2、去重逻辑可根据需求调整（如保留ID较小的元素）。

3、拼音比较需注意大小写（通常统一转为小写后比较）。

### 2、日志关键词滑动窗口统计（1小时内关键词次数）

需求：给定包含时间戳的日志列表，统计任意1小时（3600秒）窗口内某关键词出现的最大次数（日志按时间戳递增，可含重复）。

思路：

过滤与预处理：先过滤出包含关键词的日志，按时间戳排序（若原始日志无序）.

滑动窗口（双指针）：用left和right标记窗口左右边界，确保日志\[right\].time - 日志\[left\].time ≤ 3600000ms。

动态调整窗口：移动right时，若窗口超出1小时，右移left直至窗口合法，同时记录窗口内最大次数。

代码实现：

```kotlin
// 日志实体类（时间戳：毫秒，内容）
data class LogEntry(val timestamp: Long, val content: String)
/**
* 统计1小时窗口内关键词出现的最大次数
* @param logs 日志列表（假设已按timestamp递增排序）
* @param keyword 目标关键词
* @return 最大次数
*/
fun countKeywordInHourWindow(logs: List<LogEntry>, keyword: String): Int {
    // 过滤包含关键词的日志
    val filtered = logs.filter { it.content.contains(keyword) }
    if (filtered.isEmpty()) return 0
    var maxCount = 0
    var left = 0
    // 滑动窗口：right为当前右边界
    for (right in filtered.indices) {
        val currentTime = filtered[right].timestamp
        // 窗口左边界右移，确保窗口不超过1小时（3600000ms）
        while (currentTime - filtered[left].timestamp > 3600000) {
            left++
        }
        // 当前窗口大小（次数）= right - left + 1
        maxCount = maxOf(maxCount, right - left + 1)
    }
    return maxCount
}
// 测试
fun main() {
    val logs = listOf(
        LogEntry(1000, "error: network"),    // 含关键词"error"
        LogEntry(2000, "info: start"),
        LogEntry(3600000, "error: disk"),   // 1小时时
        LogEntry(3601000, "error: memory"), // 1小时1秒（与第一个日志差3600000ms）
        LogEntry(7200000, "error: cpu")     // 2小时
    )
    println(countKeywordInHourWindow(logs, "error")) // 2（窗口[3600000, 3601000]包含2条）
}
```

关键点：

1、过滤步骤减少无效计算，仅处理含关键词的日志。

2、双指针确保窗口调整高效（O(n)时间复杂度）。

3、时间戳单位需统一（此处为毫秒，1小时=3600000ms）。

## 三：缓存与消息调度

### 1、基础LruCache实现（基于LinkedHashMap，get/put/移除最少使用）

需求：实现一个基础的LruCache（最近最少使用缓存），支持get(key)、put(key, value)操作，当缓存容量满时，自动移除最少使用的元素。

核心原理：LinkedHashMap可通过构造参数accessOrder = true开启“访问有序”模式（每次get或put时，将元素移到链表尾部），此时链表头部为“最少使用”元素，重写removeEldestEntry方法，当缓存大小超过最大容量时返回true，触发自动移除最老元素。

代码实现：

```kotlin
import java.util.LinkedHashMap
import java.util.Map
/**
* 基础LruCache实现（基于LinkedHashMap）
* @param maxSize 最大缓存容量
*/
class LruCache<K, V>(private val maxSize: Int) : LinkedHashMap<K, V>(
    initialCapacity = maxSize,
    loadFactor = 0.75f,
    accessOrder = true // 开启访问有序模式
) {
    /**
     * 获取缓存中的值（访问后该元素变为“最近使用”）
     */
    override fun get(key: K): V? {
        return super.get(key)
    }
    /**
     * 存入缓存（存入后该元素变为“最近使用”）
     */
    override fun put(key: K, value: V): V? {
        return super.put(key, value)
    }
    /**
     * 重写移除最老元素的判断逻辑：当size > maxSize时移除
     */
    override fun removeEldestEntry(eldest: Map.Entry<K, V>): Boolean {
        return size > maxSize
    }
}
// 测试
fun main() {
    val cache = LruCache<String, String>(3) // 容量3
    cache.put("a", "A")
    cache.put("b", "B")
    cache.put("c", "C")
    println(cache.keys) // [a, b, c]（此时最少使用为a）
    cache.get("a") // 访问a，a变为最近使用，顺序变为[b, c, a]
    cache.put("d", "D") // 容量满，移除最少使用的b
    println(cache.keys) // [c, a, d]
}
```

关键点：

1、accessOrder = true是实现Lru的核心，确保元素按访问顺序排序。

2、removeEldestEntry控制何时移除最老元素，避免缓存溢出。

3、适用于Android中图片缓存、数据缓存等场景（系统已提供android.util.LruCache，此处为自定义实现原理）。

### 2、Handler消息队列优先级排序（基于Message.priority）

需求：自定义Handler消息队列，使消息按priority（优先级）排序，优先级高（数值大）的消息优先处理，同优先级按发送时间（when）排序。

思路：

自定义MessageQueue：继承MessageQueue，用PriorityQueue存储消息，按priority（降序）和when（升序）排序。

重写入队/出队方法：enqueueMessage将消息加入优先级队列，next取出优先级最高的消息。

兼容Handler机制：确保消息的recycle和状态管理符合Android消息机制规范。

代码实现（简化版）：

```kotlin
import android.os.*
import java.util.*
import kotlin.Comparator
// 自定义带优先级的Message（扩展系统Message）
class PriorityMessage(
    val priority: Int = 0, // 优先级：默认0，越大越优先
    what: Int = 0,
    obj: Any? = null
) : Message() {
    init {
        this.what = what
        this.obj = obj
    }
}
// 自定义优先级消息队列
class PriorityMessageQueue : MessageQueue() {
    // 优先级队列：按priority降序，同优先级按when升序
    private val queue = PriorityQueue<PriorityMessage>(
        Comparator { m1, m2 ->
            if (m1.priority != m2.priority) {
                m2.priority - m1.priority // 高优先级在前
            } else {
                m1.when.compareTo(m2.when) // 同优先级按时间早的在前
            }
        }
    )
    // 入队：添加消息到优先级队列
    override fun enqueueMessage(msg: Message, when: Long): Boolean {
        if (msg !is PriorityMessage) return false // 只处理PriorityMessage
        msg.when = when // 记录发送时间
        synchronized(this) {
            queue.add(msg)
            return true
        }
    }
    // 出队：取出优先级最高的消息
    override fun next(): Message? {
        while (true) {
            synchronized(this) {
                if (queue.isEmpty()) return null
                return queue.poll() // 取出队首（优先级最高）
            }
        }
    }
    // 移除消息（简化实现）
    override fun removeMessages(handler: Handler, what: Int, obj: Any?) {
        synchronized(this) {
            queue.removeIf { msg ->
                msg.target === handler && msg.what == what && (obj == null || msg.obj == obj)
            }
        }
    }
}
// 自定义Handler使用优先级队列
class PriorityHandler(looper: Looper) : Handler(looper)
// 测试
fun main() {
    // 模拟Looper（实际需在Android主线程或创建子线程Looper）
    val looper = Looper.myLooper() ?: run {
        Looper.prepare()
        Looper.myLooper()!!
    }
    // 使用自定义消息队列
    val handler = PriorityHandler(looper)
    handler.looper.queue = PriorityMessageQueue()
    // 发送不同优先级的消息
    handler.sendMessage(PriorityMessage(priority = 1, what = 1, obj = "低优先级"))
    handler.sendMessage(PriorityMessage(priority = 3, what = 3, obj = "高优先级"))
    handler.sendMessage(PriorityMessage(priority = 2, what = 2, obj = "中优先级"))
    // 处理消息（实际中由Looper循环处理）
    var msg: Message? = handler.looper.queue.next()
    while (msg != null) {
        println("处理消息：${(msg as PriorityMessage).obj}（优先级：${msg.priority}）")
        msg = handler.looper.queue.next()
    }
    // 输出顺序：高优先级 → 中优先级 → 低优先级
}
```

关键点：

1、优先级队列确保消息按规则排序，Comparator是核心。

2、需兼容系统Message的when（处理延迟消息）和target（关联Handler）。

3、实际使用需注意线程安全（synchronized保护队列操作）。

## 四：多媒体与文件操作

### 1、图片RGB像素反转（ARGB分量取反）

需求：对图片的RGB像素进行反转（A分量保持不变），即R = 255 - R，G = 255 - G，B = 255 - B。

思路：

1、通过Bitmap获取像素数组（getPixels）。

2、遍历每个像素，解析ARGB分量（Android中像素格式为ARGB\_8888，即32位整数，A占8位，R占8位，G占8位，B占8位）。

3、反转RGB分量（A分量不变），重新组合为像素值。

4、将处理后的像素数组写回Bitmap（setPixels）。

代码实现：

```kotlin
import android.graphics.Bitmap
/**
* 对Bitmap进行RGB像素反转（A分量不变）
* @param bitmap 原始图片（需为ARGB_8888格式，否则可能需要转换）
* @return 处理后的图片
*/
fun reverseRgb(bitmap: Bitmap): Bitmap {
    val width = bitmap.width
    val height = bitmap.height
    // 创建可修改的Bitmap副本（避免直接修改原图）
    val result = bitmap.copy(Bitmap.Config.ARGB_8888, true)
    // 存储像素的数组（大小为宽*高）
    val pixels = IntArray(width * height)
    // 获取所有像素
    result.getPixels(pixels, 0, width, 0, 0, width, height)
    for (i in pixels.indices) {
        val pixel = pixels[i]
        // 解析ARGB分量（ARGB_8888格式）
        val a = pixel and 0xFF000000.toInt() // 高8位：Alpha
        var r = (pixel shr 16) and 0xFF      // 次高8位：Red
        var g = (pixel shr 8) and 0xFF       // 中8位：Green
        var b = pixel and 0xFF               // 低8位：Blue
        // RGB反转
        r = 255 - r
        g = 255 - g
        b = 255 - b
        // 重新组合像素（A保持不变）
        pixels[i] = a or (r shl 16) or (g shl 8) or b
    }
    // 将处理后的像素写回Bitmap
    result.setPixels(pixels, 0, width, 0, 0, width, height)
    return result
}
```

关键点：

1、需处理Bitmap的可修改性（copy时isMutable = true）。

2、像素格式解析依赖ARGB\_8888，其他格式（如RGB\_565）需调整解析逻辑。

3、处理大图片时需注意内存（可分块处理，避免OOM）。

### 2、简单图片压缩（按目标宽高比例缩小像素）

需求：将图片按目标宽高比例缩小（保持原比例），避免拉伸，压缩后的宽高不超过目标宽高。

思路：

1、计算原图宽高（srcWidth, srcHeight）和目标宽高（targetWidth, targetHeight）。

2、计算缩放比例：scale = min(targetWidth/srcWidth, targetHeight/srcHeight)（确保不超过目标尺寸）。

3、计算压缩后的宽高：newWidth = (srcWidth \* scale).toInt()，newHeight = (srcHeight \* scale).toInt()。

4、使用Bitmap.createScaledBitmap生成压缩后的图片。

代码实现：

```kotlin
import android.graphics.Bitmap
/**
* 按目标宽高比例压缩图片（保持原比例，不超过目标尺寸）
* @param src 原始图片
* @param targetWidth 目标宽度
* @param targetHeight 目标高度
* @return 压缩后的图片
*/
fun compressBitmap(src: Bitmap, targetWidth: Int, targetHeight: Int): Bitmap {
    val srcWidth = src.width
    val srcHeight = src.height
    // 若原图已小于目标尺寸，直接返回原图（避免放大）
    if (srcWidth <= targetWidth && srcHeight <= targetHeight) {
        return src
    }
    // 计算缩放比例（取最小比例，确保不超过目标尺寸）
    val scaleWidth = targetWidth.toFloat() / srcWidth
    val scaleHeight = targetHeight.toFloat() / srcHeight
    val scale = minOf(scaleWidth, scaleHeight)
    // 计算压缩后的宽高
    val newWidth = (srcWidth * scale).toInt()
    val newHeight = (srcHeight * scale).toInt()
    // 生成压缩后的Bitmap
    return Bitmap.createScaledBitmap(src, newWidth, newHeight, true)
}
```

关键点：

1、保持比例是核心（避免图片拉伸变形）。

2、Bitmap.createScaledBitmap的filter参数设为true可获得更平滑的缩放效果。

3、实际开发中还需结合文件大小压缩（如质量压缩compress方法），此处为像素压缩。

### 3、本地文件路径通配符匹配（如匹配"/sdcard/\*.jpg"）

需求：实现简单的文件路径通配符匹配，支持\*（匹配任意长度字符，包括空）和?（匹配单个字符），如"/sdcard/\*.jpg"匹配所有sdcard下的jpg文件。

思路：

分解模式串：将含通配符的模式拆分为固定片段（非\*/?部分）。

逐段匹配：对\*之间的固定片段，检查路径是否按顺序包含这些片段，且?匹配单个字符。

处理首尾：若模式以\*开头/结尾，允许路径前缀/后缀为任意字符。

代码实现：

```kotlin
/**
* 通配符匹配文件路径（支持*和?）
* @param path 待匹配的文件路径
* @param pattern 通配符模式（如"/sdcard/*.jpg"）
* @return 是否匹配
*/
fun matchPathWithWildcard(path: String, pattern: String): Boolean {
    // 拆分模式为不含*的片段（过滤空字符串）
    val segments = pattern.split("*").filter { it.isNotEmpty() }
    var currentPos = 0 // 当前在path中匹配到的位置
    // 处理模式不含*的情况（精确匹配，?匹配单个字符）
    if (segments.isEmpty()) {
        return if (pattern.contains("*")) {
            true // 模式全是*（如"*"），匹配任意路径
        } else {
            matchExactWithQuestion(path, pattern) // 无*，精确匹配+?
        }
    }
    // 模式不以*开头：需匹配路径开头
    if (!pattern.startsWith("*")) {
        val firstSegment = segments[0]
        if (!matchExactWithQuestion(path.substring(0, minOf(firstSegment.length, path.length)), firstSegment)) {
            return false
        }
        currentPos += firstSegment.length
        if (currentPos > path.length) return false
    }
    // 匹配中间片段（segments[0]可能已处理，从1开始）
    val startIdx = if (pattern.startsWith("*")) 0 else 1
    for (i in startIdx until segments.size) {
        val segment = segments[i]
        // 在path中从currentPos开始找segment（支持?）
        val foundPos = findSegmentInPath(path, currentPos, segment)
        if (foundPos == -1) return false
        currentPos = foundPos + segment.length
    }
    // 模式不以*结尾：需匹配路径结尾
    if (!pattern.endsWith("*")) {
        val lastSegment = segments.last()
        if (currentPos + lastSegment.length > path.length) return false
        return matchExactWithQuestion(path.substring(currentPos), lastSegment)
    }
    return true
}
// 辅助：精确匹配（含?），s和p长度必须相等
private fun matchExactWithQuestion(s: String, p: String): Boolean {
    if (s.length != p.length) return false
    for (i in s.indices) {
        if (p[i] != '?' && s[i] != p[i]) return false
    }
    return true
}
// 辅助：在path的[startPos, ...]中查找能匹配segment（含?）的位置
private fun findSegmentInPath(path: String, startPos: Int, segment: String): Int {
    val maxStart = path.length - segment.length
    if (maxStart < startPos) return -1 // 剩余长度不足
    for (i in startPos..maxStart) {
        if (matchExactWithQuestion(path.substring(i, i + segment.length), segment)) {
            return i
        }
    }
    return -1
}
// 测试
fun main() {
    println(matchPathWithWildcard("/sdcard/photo.jpg", "/sdcard/*.jpg")) // true
    println(matchPathWithWildcard("/sdcard/img.png", "/sdcard/*.jpg"))  // false
    println(matchPathWithWildcard("/data/file.txt", "/*/file.?"))       // true（?匹配txt的最后一个字符t）
    println(matchPathWithWildcard("test.doc", "*.doc"))                 // true
}
```

关键点：

1、用于匹配任意长度字符，通过拆分模式为固定片段简化匹配。

2、仅匹配单个字符，需严格检查长度和字符。

3、边缘情况处理（如模式全为\*、无通配符、首尾\*等）。

## 五：Android算法场景关联总结

本文通过10个Android高频开发场景，系统展示了基础算法在实际开发中的落地应用，核心要点可总结如下。

### 一、核心算法思维的场景化落地

哈希表：用于列表去重（快速判断ID是否重复）、LruCache的内部存储，核心价值是将查找效率从O(n)降至O(1)。

双指针：适用于有序列表合并、滑动窗口统计，通过一次遍历完成数据处理，时间复杂度优化至O(m+n)或O(n)。

二分查找：赋能有序列表插入优化、元素定位，将线性查找的O(n)耗时降至O(log n)，尤其适合大数据量场景。

优先级队列：实现Handler消息优先级排序，确保高优先级消息优先处理，契合“按规则调度”的需求。

数组操作：支撑图片像素反转与压缩，通过解析像素数组实现多媒体处理，核心是对二进制数据的精准操作。

二、各场景模块核心价值

RecyclerView列表处理：围绕“高效”与“准确”，解决列表去重、插入、可见性判断等高频需求，避免卡顿（如迭代器安全删除、二分查找插入）。

数据合并与统计：针对有序数据与时间窗口统计，确保数据处理的有序性与准确性（如联系人拼音排序合并、日志1小时窗口统计）。

缓存与消息调度：聚焦“资源管理”与“调度规则”，LruCache避免内存溢出，优先级消息队列满足复杂业务的消息处理顺序。

多媒体与文件操作：覆盖图片处理与文件匹配，提供像素级操作与路径匹配方案，适配本地文件管理、图片编辑等场景。

**三、开发实践关键注意点**

性能优化：优先选择时间复杂度更优的算法（如二分查找替代线性查找），避免大数据量下的卡顿。

内存安全：处理图片、大列表时注意内存开销（如图片分块处理、原地去重避免创建新列表）。

通用性设计：通过泛型、lambda表达式（如列表去重的idGetter）提升方案复用性，适配不同实体类与业务场景。

边界处理：兼容异常情况（如ItemView未加载、图片尺寸小于目标尺寸、模式串全为通配符），确保代码健壮性。

这些场景的实现方案并非孤立，核心是“算法思维+场景需求”的深度结合，掌握这种结合能力，既能解决当前开发中的具体问题，也能在面对复杂需求时（如大数据量筛选、高并发消息调度）快速找到优化方向，建议开发者在实际开发中多思考“该场景能用什么算法优化”，逐步将算法思维内化为开发本能，写出更高效、优雅的代码。
