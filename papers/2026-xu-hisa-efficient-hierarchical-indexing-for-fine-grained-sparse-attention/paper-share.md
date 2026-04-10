# Paper Share

## One-Sentence Takeaway

这篇论文解决的不是“稀疏注意力本身慢”，而是“为每个 query 在全前缀里找 top-k token 的索引过程仍然太慢”。HISA 用“先按 block 粗筛、再在候选 block 里做 token 细排”的两阶段搜索，尽量保留 DSA 的精细 token 选择能力，同时把索引路径从全量扫描改成更便宜的分层搜索。

## Why This Paper Matters

如果你已经接受“token-level sparse attention 比 block sparse 更精细”，这篇论文抓住了一个非常关键但容易被忽略的工程问题：下游 attention 虽然已经是 sparse 的，但上游 indexer 还在对整段历史做打分，所以真正的瓶颈可能从 attention 本体转移到了 indexer。HISA 的贡献是把这个瓶颈单独拿出来优化，而且尽量不改动原有 Sparse MLA 接口。

## Read This First

### 1. 方法总览图

![HISA method overview](./assets/figure-method-overview.png)

这张图基本就是整篇论文的核心。

- 左边是原始 DSA：每个 query 直接对全前缀 token 打分，再选 top-k。
- 右边是 HISA：先把 prefix 划成 block，对每个 block 做 pooled representation，再选 top-m blocks；之后只在这些候选 block 内继续做 token-level 打分和 top-k 选择。
- 最关键的一点不是“用了 block”，而是“最终输出的数据结构没变”。HISA 仍然输出 token-level top-k indices，所以可以直接喂给原来的 Sparse MLA。

这也是论文最有价值的地方：它不是重新设计一整套 attention，而是做了一个尽量可插拔的 indexer replacement。

### 2. Kernel Speedup 图

![HISA kernel speedup](./assets/figure-kernel-speedup.png)

这张图对应论文最亮眼的效率结论。

- 在长上下文下，原始 DSA 的 indexer latency 会明显上升。
- HISA 把计算拆成 block coarse filter 和 token refinement 两段后，总体 indexer 开销更低。
- 论文正文里明确写到，在 64K context 下，HISA 在固定 8K candidate budget 时可达到最高 `3.75x` kernel-level speedup；在 16K candidate budget 下约 `2.16x`。

这里要注意一个边界：这个结果是 `kernel-level`，不是完整 serving stack 的端到端吞吐。因此应该把它理解为“核心索引算子显著更快”，而不是直接等同于“线上推理整体就会快 3.75 倍”。

### 3. NIAH 热力图

![HISA NIAH heatmaps](./assets/figure-niah-heatmaps.png)

这张图回答的是一个很自然的担心：你先做 block 粗筛，会不会把真正重要的信息块直接筛掉？

- 原始 DSA 几乎是理想上界，热图接近全绿。
- HISA 的表现非常接近 DSA，说明粗筛虽然更便宜，但大多数时候没有把关键信息块错杀掉。
- 纯 block-sparse baseline 明显差很多，尤其在 needle 位于上下文中部时退化更明显。

这张图实际上支撑了论文最核心的论点：`hierarchical selection` 比 `block-only selection` 更合理，因为它保留了第二阶段 token refinement。

### 4. LongBench 主结果表

![HISA LongBench main table](./assets/table-longbench-main-results.png)

这张表告诉我们：HISA 不只是“快”，而且在真实长上下文任务上没有明显把质量打坏。

- 在 DeepSeek-V3.2 上，HISA 的平均分是 `50.78`，原始 DSA 是 `51.05`，差距很小。
- 在 GLM-5 上，HISA 的平均分是 `46.32`，略高于 DSA 的 `46.01`。
- 与之相比，去掉 token refinement 的 block baseline 下降更明显。

这说明 HISA 的价值不在于全面超过原始 DSA，而在于“用明显更便宜的索引代价，换来几乎不变的总体质量”。

## Main Innovation

这篇论文真正的新意，我认为有三层：

1. 它把问题定义成 `search-path optimization`，即优化“怎么找 token”，而不是直接重写整个 sparse attention。
2. 它用 `block -> token` 的 coarse-to-fine 路径来加速索引，但保留最终 token-level top-k 输出格式。
3. 它强调 `training-free` 和 `plug-and-play`，也就是不要求重新训练模型，也不要求重做 downstream Sparse MLA。

所以它更像一篇“稀疏注意力系统优化/推理工程”论文，而不是新的基础模型结构论文。

## Main Contributions

1. 指出 token-wise sparse indexer 在长上下文下会重新暴露出二次复杂度瓶颈。
2. 提出 HISA，用 block-level coarse filtering 加 token-level refinement 降低索引成本。
3. 给出 TileLang kernel 实现，并在 64K context 上报告最高 `3.75x` kernel-level speedup。
4. 证明 HISA 相比纯 block sparse 更能保住质量，在 NIAH 和 LongBench 上都更接近原始 DSA。

## How To Understand The Method Quickly

你可以把 HISA 理解成一个两步检索系统：

1. 先问：“哪些大区块可能有用？”
2. 再问：“这些区块里，究竟哪些 token 最值得保留？”

这个思路和很多粗到细检索系统很像。关键区别在于，论文不是把 block 直接当最终粒度，而是把 block 当成候选生成器，最后仍然回到 token-level ranking。这正是它比单纯 block sparse 更稳的原因。

## Strengths

1. 问题抓得很准，是真正在系统里会暴露出来的瓶颈。
2. 方法改动集中在 indexer，兼容性故事清楚。
3. 实验设计能说明“为什么需要第二阶段 token refinement”，不只是证明方法有效。
4. 论文对局限性写得比较诚实，没有把 kernel gain 直接包装成 full-stack serving gain。

## Weak Points

1. 最强结果还是 kernel-level，不是端到端 serving throughput。
2. coarse filter 目前依赖 mean pooling，遇到跨语义边界的 block 可能丢信息。
3. 评测模型和场景还不算特别广，更多模型族和线上负载验证会更有说服力。

## What To Remember

如果只记三件事，可以记这三条：

1. HISA 的核心不是“用 block sparse attention”，而是“把 token-wise indexer 变成 hierarchical search”。
2. 它的关键价值不是完全超过 DSA，而是在质量几乎不掉的情况下显著降低索引成本。
3. 它之所以比纯 block baseline 更强，是因为保留了 token-level refinement 这一步。
