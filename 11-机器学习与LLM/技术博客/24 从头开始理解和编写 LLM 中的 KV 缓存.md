原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247486235&idx=1&sn=a816f5075ce0ad783dc1a3055de4d185&scene=21

# 24 从头开始理解和编写 LLM 中的 KV 缓存

公众号：human five | 作者：AI椰青 | 发布时间：2025-06-19 10:38

![封面图](24_从头开始理解和编写_LLM_中的_KV_缓存_img_01.jpg)


> https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms

KV 缓存是生产环境中实现计算高效的 LLM 推理的重要组成部分。本文从概念和代码层面解释了其工作原理，并提供了一个从零开始、易于人类阅读的实现。

简而言之，KV 缓存存储了在推理过程中（训练之后）可重复使用的中间键（K）和值（V）计算结果，这在生成文本时能够显著提升速度。KV 缓存的缺点在于它会使代码更加复杂，增加内存需求（这也是我最初没有在书中包含它的主要原因），并且在训练过程中无法使用。然而，在生产环境中使用 LLM 时，推理速度的提升通常值得在代码复杂性和内存方面做出这些权衡。

## 什么是 KV 缓存？

假设 LLM 正在生成一些文本。具体来说，假设 LLM 被赋予了以下提示：“时间”。正如你可能已经知道的，LLM 一次生成一个词（或标记），接下来的两个文本生成步骤可能如下面的图所示：

![img](24_从头开始理解和编写_LLM_中的_KV_缓存_img_02.png) 该图展示了 LLM 如何一次生成一个标记的文本。从提示“时间”开始，模型生成下一个标记“飞逝”。在下一步中，整个序列“时间飞逝”被重新处理以生成标记“快速”。

请注意，在生成的 LLM 文本输出中存在一些冗余，正如接下来的图所示：

![img](24_从头开始理解和编写_LLM_中的_KV_缓存_img_03.png) 该图突出了必须在每个生成步骤中由 LLM 重新处理的重复上下文（“时间飞逝”）。由于 LLM 没有缓存中间键/值状态，因此每次生成新标记（例如，“快速”）时，它都会重新编码整个序列。

当我们实现 LLM 文本生成函数时，我们通常只使用每个步骤中最后生成的标记。然而，上面的可视化突出了概念层面的一个主要低效之处。如果我们深入关注注意力机制本身，这种低效（或冗余）会更加清晰。

下图展示了 LLM 核心的注意力机制计算的一个摘录。在这里，输入标记（“时间”和“飞逝”）被编码为 3 维向量（实际上，这些向量要大得多，但如果将它们放入一个小图中就会很困难）。矩阵 *W* 是注意力机制的权重矩阵，它们将这些输入转换为键、值和查询向量。

下图展示了带有突出显示的键和值向量的基本注意力分数计算的一个摘录：

![img](24_从头开始理解和编写_LLM_中的_KV_缓存_img_04.jpg) 该图展示了 LLM 如何在注意力计算过程中从标记嵌入中推导出键（`k`）和值（`v`）向量。每个输入标记（例如，“时间”和“飞逝”）都使用学习到的矩阵 `W_k` 和 `W_v` 进行投影，以获得其对应的键和值向量。

如前所述，LLM 一次生成一个词（或标记）。假设 LLM 生成了单词“快速”，因此下一轮的提示变为“时间飞逝快速”。这在下图中展示：

![img](24_从头开始理解和编写_LLM_中的_KV_缓存_img_05.jpg) 该图展示了 LLM 在每个生成步骤中为之前见过的标记（“时间”和“飞逝”）重新计算键和值向量。当生成第三个标记（“快速”）时，模型再次重新计算相同的 `k(1)/v(1)` 和 `k(2)/v(2)` 向量，而不是重复使用它们。这种重复计算突出了在自回归解码过程中不使用 KV 缓存的低效性。

正如我们通过比较前两个图所看到的，前两个标记的键和值向量完全相同，而在每个下一个标记的文本生成轮次中重新计算它们是浪费的。

现在，KV 缓存的理念是实现一个缓存机制，存储之前生成的键和值向量以便重复使用，这有助于我们避免这些不必要的重新计算。

## LLM 如何生成文本（有和无 KV 缓存）

在前一节介绍了基本概念之后，让我们在查看具体的代码实现之前再详细了解一下。如果我们有一个“时间飞逝快速”的文本生成过程，**没有** KV 缓存，我们可以这样理解：

![](24_从头开始理解和编写_LLM_中的_KV_缓存_img_06.png)

注意冗余之处：标记“时间”和“飞逝”在每个新的生成步骤中都会被重新计算。KV 缓存通过存储和重复使用之前计算的键和值向量解决了这种低效性：

1. 最初，模型计算并缓存输入标记的键和值向量。
2. 对于每个新生成的标记，模型仅计算该特定标记的键和值向量。
3. 从缓存中检索之前计算的向量，以避免冗余计算。

下表总结了计算和缓存步骤以及状态：

![](24_从头开始理解和编写_LLM_中的_KV_缓存_img_07.png)

好处在于，“时间”被计算一次并重复使用两次，“飞逝”被计算一次并重复使用一次。（这是一个简短的文本示例，只是为了简单起见，但应该直观地看出，文本越长，我们重复使用的已计算键和值就越多，从而提高了生成速度。）速度。）

下图并排展示了有和没有 KV 缓存的生成步骤 3。

![](24_从头开始理解和编写_LLM_中的_KV_缓存_img_08.png)

比较有和没有 KV 缓存的文本生成。在上图（没有缓存）中，每个标记步骤都会重新计算键和值向量，这导致了冗余操作。在下图（有缓存）中，从 KV 缓存中检索之前计算的键和值，以避免重新计算，从而实现更快的生成。

因此，如果我们要在代码中实现 KV 缓存，我们只需要像往常一样计算键和值，然后将它们存储起来，以便在下一轮中检索它们。下一节通过一个具体的代码示例来说明这一点。

## 从头开始实现 KV 缓存

实现 KV 缓存有多种方法，主要思想是在每个生成步骤中仅计算新生成标记的键和值张量。

我选择了一个简单的方法，强调代码的可读性。我认为直接浏览代码更改以了解其实现方式是最简单的。

我在 GitHub 上分享了两个文件，它们是自包含的 Python 脚本，分别从零开始实现带和不带 KV 缓存的 LLM：

1. gpt_ch04.py

> https://github.com/rasbt/LLMs-from-scratch/blob/main/ch04/03_kv-cache/gpt_ch04.py

1. gpt_with_kv_cache.py

> https://github.com/rasbt/LLMs-from-scratch/blob/main/ch04/03_kv-cache/gpt_with_kv_cache.py

要查看与 KV 缓存相关的代码修改，你可以：

a. 打开 `gpt_with_kv_cache.py` 文件，并留意标记为 `# NEW` 的新更改部分：

![](24_从头开始理解和编写_LLM_中的_KV_缓存_img_09.png)

b. 使用你选择的文件比较工具查看这两个代码文件的差异：

![](24_从头开始理解和编写_LLM_中的_KV_缓存_img_10.png)

此外，为了总结实现细节，在接下来的小节中有一个简短的介绍。

#### 1. Registering the Cache Buffers

在 `MultiHeadAttention` 构造函数中，我们添加了两个非持久化缓冲区，`cache_k` 和 `cache_v`，它们将保存跨步骤连接的键和值：

```
self.register_buffer("cache_k", None, persistent=False)
self.register_buffer("cache_v", None, persistent=False)
```

#### 2. 使用 use_cache 标志的前向传递

接下来，我们扩展 `MultiHeadAttention` 类的 `forward` 方法，使其接受一个 `use_cache` 参数：

```
def forward(self, x, use_cache=False):
    b, num_tokens, d_in = x.shape

    keys_new = self.W_key(x)  # 形状：(b, num_tokens, d_out)
    values_new = self.W_value(x)
    queries = self.W_query(x)
    #...

    if use_cache:
        if self.cache_k is None:
            self.cache_k, self.cache_v = keys_new, values_new
        else:
            self.cache_k = torch.cat([self.cache_k, keys_new], dim=1)
            self.cache_v = torch.cat([self.cache_v, values_new], dim=1)
        keys, values = self.cache_k, self.cache_v
    else:
        keys, values = keys_new, values_new
```

这里存储和检索键和值实现了 KV 缓存的核心思想。

**存储**

具体来说，在通过 `if self.cache_k is None: ...` 初始化缓存之后，我们分别通过 `self.cache_k = torch.cat(...)` 和 `self.cache_v = torch.cat(...)` 将新生成的键和值添加到缓存中。

**检索**

然后，`keys, values = self.cache_k, self.cache_v` 从缓存中检索存储的值和键。

基本上就是这样：KV 缓存的核心存储和检索机制。接下来的第 3 和第 4 节只是处理一些次要的实现细节。

#### 3.清除缓存

在生成文本时，我们需要记住在两次单独的文本生成调用之间重置键和值缓冲区。否则，新提示的查询将关注之前序列中留下的旧键，这会导致模型依赖于不相关的上下文并产生不连贯的输出。为了避免这种情况，我们在 `MultiHeadAttention` 类中添加了一个 `reset_kv_cache` 方法，以便在稍后的文本生成调用之间使用：

```
def reset_cache(self):
    self.cache_k, self.cache_v = None, None
```

#### 4. 在完整模型中传播 use_cache

在对 `MultiHeadAttention` 类进行了更改之后，我们现在修改 `GPTModel` 类。首先，我们在指令中添加了一个用于跟踪标记索引位置的计数器：

```
self.current_pos = 0
```

这是一个简单的计数器，它记住了在增量生成会话期间模型已经缓存了多少个标记。

然后，我们将一行代码的块调用替换为一个显式的循环，并在每个 Transformer 块中传递 `use_cache`：

```
def forward(self, in_idx, use_cache=False):
    # ...

    if use_cache:
        pos_ids = torch.arange(
            self.current_pos, self.current_pos + seq_len,
            device=in_idx.device, dtype=torch.long
        )
        self.current_pos += seq_len
    else:
        pos_ids = torch.arange(
            0, seq_len, device=in_idx.device, dtype=torch.long
        )

    pos_embeds = self.pos_emb(pos_ids).unsqueeze(0)
    x = tok_embeds + pos_embeds
    # ...
    for blk in self.trf_blocks:
        x = blk(x, use_cache=use_cache)
```

如果我们将 `use_cache=True`，上面会发生什么：我们从 `self.current_pos` 开始并计数 `seq_len` 步。然后，增加计数器，以便下一次解码调用从我们离开的地方继续。

`self.current_pos` 跟踪的原因是新查询必须直接跟在已经存储的键和值之后。如果不使用计数器，每个新步骤都会再次从位置 0 开始，因此模型会将新标记视为与之前的标记重叠。（或者，我们也可以通过 `offset = block.att.cache_k.shape[1]` 来跟踪。）

上述更改还需要对 `TransformerBlock` 类进行一个小的修改，以接受 `use_cache` 参数：

```
def forward(self, x, use_cache=False):
    # ...
    self.att(x, use_cache=use_cache)
```

最后，我们为 `GPTModel` 添加了一个模型级别的重置，以便一次性清除所有块缓存，方便我们使用：

```
def reset_kv_cache(self):
    for blk in self.trf_blocks:
        blk.att.reset_cache()
    self.current_pos = 0
```

#### 5. 在生成中使用缓存

在对 `GPTModel`、`TransformerBlock` 和 `MultiHeadAttention` 进行更改之后，最后，这里是一个简单的文本生成函数，展示如何使用 KV 缓存：

```
def generate_text_simple_cached(
        model, idx, max_new_tokens, use_cache=True
    ):
    model.eval()

    ctx_len = model.pos_emb.num_embeddings  # 最大支持长度，例如 1024
    if use_cache:
        # 使用完整提示初始化缓存
        model.reset_kv_cache()
        with torch.no_grad():
            logits = model(idx[:, -ctx_len:], use_cache=True)

        for _ in range(max_new_tokens):
            # a) 选择具有最高对数概率的标记
            next_idx = logits[:, -1].argmax(dim=-1, keepdim=True)
            # b) 将其附加到运行序列中
            idx = torch.cat([idx, next_idx], dim=1)
            # c) 只将新标记输入模型
            with torch.no_grad():
                logits = model(next_idx, use_cache=True)
    else:
        for _ in range(max_new_tokens):
            with torch.no_grad():
                logits = model(idx[:, -ctx_len:], use_cache=False)
            next_idx = logits[:, -1].argmax(dim=-1, keepdim=True)
            idx = torch.cat([idx, next_idx], dim=1)

    return idx
```

注意，我们通过 `logits = model(next_idx, use_cache=True)` 只将新标记输入模型。如果没有缓存，我们将整个输入输入模型 `logits = model(idx[:, -ctx_len:], use_cache=False)`，因为它没有存储可重复使用的键和值。

## 简单的性能比较

在从概念层面介绍了 KV 缓存之后，一个重要的问题是它在实际中的表现如何。为了尝试这个实现，我们可以将上述两个代码文件作为 Python 脚本运行，它们将运行一个小型的 124 M 参数 LLM 以生成 200 个新标记（给定一个 4 标记的提示“你好，我是”以开始）：

```
pip install -r https://raw.githubusercontent.com/rasbt/LLMs-from-scratch/refs/heads/main/requirements.txt

python gpt_ch04.py

python gpt_with_kv_cache.py
```

在配备 M4 芯片（CPU）的 Mac Mini 上，结果如下：

![](24_从头开始理解和编写_LLM_中的_KV_缓存_img_11.png)

因此，正如我们所看到的，即使是一个小型的 124 M 参数模型和一个简短的 200 标记序列长度，我们也已经获得了大约 5 倍的速度提升。（注意，这个实现是为了代码的可读性而优化的，并没有针对 CUDA 或 MPS 运行时速度进行优化，这需要预先分配张量而不是重新分配和连接它们。）

**注意**：在两种情况下，模型生成的都是“胡言乱语”，即像这样的文本：

> 输出文本：你好，我是 Featureiman Byeswickattribute argue logger Normandy Compton analogous bore ITVEGIN ministriesysics Kle functional recountrictionchangingVirgin embarrassedgl ...

这是因为我们还没有训练模型。下一章将训练模型，你可以对训练后的模型使用 KV 缓存（然而，KV 缓存仅在推理期间使用）来生成连贯的文本。在这里，我们使用未训练的模型是为了保持代码的简单性。

更重要的是，`gpt_ch04.py` 和 `gpt_with_kv_cache.py` 的实现生成了完全相同的文本。这告诉我们 KV 缓存实现正确——很容易在索引处出错，从而导致结果出现偏差。

## KV 缓存的优点和缺点

随着序列长度的增加，KV 缓存的利弊在以下方面变得更加明显：

- [好] **计算效率提高**：如果没有缓存，步骤 *t* 中的注意力必须将新查询与 *t* 个之前的键进行比较，因此累积工作量呈二次方增长，O(n²)。有了缓存，每个键和值只计算一次，然后重复使用，将每步的总复杂度降低到线性，O(n)。
- [坏] **内存使用呈线性增长**：每个新标记都会附加到 KV 缓存中。对于长序列和更大的 LLM，累积的 KV 缓存会变得更大，这可能会消耗大量的（GPU）内存，甚至达到不可接受的程度。作为一种解决方法，我们可以截断 KV 缓存，但这会增加更多的复杂性（但again, it may well be worth it when deploying LLMs.）

## 优化 KV Cache 实现

尽管我在上面的概念性实现有助于清晰性，主要侧重于代码的可读性和教育目的，但在现实场景中部署（尤其是对于更大的模型和更长的序列长度）需要更仔细的优化。

- **内存碎片化和重复分配**：通过 `torch.cat` 不断连接张量，如前面所示，会导致性能瓶颈，因为频繁的内存分配和重新分配。
- **内存使用呈线性增长**：如果不加以适当处理，KV 缓存的大小对于非常长的序列会变得不切实际。

与其反复连接张量，我们不如基于预期的最大序列长度预先分配一个足够大的张量。这可以确保一致的内存使用并减少开销。用伪代码表示，可能如下所示：

```
# 键和值的示例预先分配
max_seq_len = 1024  # 预期的最大序列长度
cache_k = torch.zeros(
    (batch_size, num_heads, max_seq_len, head_dim), device=device
)
cache_v = torch.zeros(
    (batch_size, num_heads, max_seq_len, head_dim), device=device
)
```

在推理过程中，我们随后可以直接写入这些预先分配的张量的切片。

为了避免使我们的 GPU 内存爆炸，我们可以实现一个带有动态截断的滑动窗口方法。通过滑动窗口，我们只在缓存中保留最后的 `window_size` 个标记：

```
# 滑动窗口缓存实现
window_size = 512
cache_k = cache_k[:, :, -window_size:, :]
cache_v = cache_v[:, :, -window_size:, :]
```

你可以在 `gpt_with_kv_cache_optimized.py` 文件中找到这些优化。

在配备 M4 芯片（CPU）的 Mac Mini 上，对于 200 个标记的生成和等于 LLM 上下文长度的窗口大小（以保证相同的结果，从而进行公平比较），代码运行时间如下：

![](24_从头开始理解和编写_LLM_中的_KV_缓存_img_12.png)

不幸的是，对于 CUDA 设备，速度优势消失了，因为这是一个小型模型，设备传输和通信超过了 KV 缓存带来的好处。

## Conclusion

尽管缓存引入了额外的复杂性和内存考虑因素，但在生产环境中，效率的显著提升通常值得这些权衡。

虽然我在这里优先考虑了代码的清晰性和可读性，而不是效率，但重点是实际实现通常需要深思熟虑的优化，例如预先分配内存或应用滑动窗口缓存以有效管理内存增长。从这个意义上说，我希望这篇文章能给你带来启发。
