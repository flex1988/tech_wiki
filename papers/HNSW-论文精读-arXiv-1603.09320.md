---
title: HNSW 论文精读：基于分层可导航小世界图的高效鲁棒近似最近邻检索
aliases:
  - HNSW
  - Hierarchical Navigable Small World
  - arXiv:1603.09320
authors:
  - Yu. A. Malkov
  - D. A. Yashunin
venue: IEEE TPAMI (arXiv:1603.09320v4)
source: https://arxiv.org/abs/1603.09320
pdf: https://arxiv.org/pdf/1603.09320
date: 2026-12-17
tags:
  - paper/ann
  - vector-search/hnsw
  - proximity-graph
  - milvus
status: completed
---

# HNSW 原论文全文精读（arXiv:1603.09320v4）

> **论文原题**：*Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs*  
> **作者**：Yu. A. Malkov, D. A. Yashunin（Institute of Applied Physics RAS, Nizhny Novgorod, Russia）  
> **核心指标速览**：理想查询复杂度 $O(\log N)$ ｜ 增量建图复杂度 $O(N \log N)$ ｜ 单节点图内存 $60 \sim 450\text{ B}$ ｜ 最优层高因子 $m_L = \frac{1}{\ln M}$

---

## 摘要（Abstract）

> [!abstract] 原文核心精译
> 本文提出了一种基于**可控层次可导航小世界图（Hierarchical Navigable Small World，简称 HNSW）**的近似 K 最近邻（K-ANNS）检索方法。该方案是**纯图结构**的，完全不需要大多数近邻图算法在粗检索阶段依赖的额外辅助数据结构（如 KD-tree 或乘积量化索引）。
>
> HNSW 以增量方式构建一个多层图结构，由针对嵌套数据子集的一组近邻图层（layers）组成。每个元素所能出现的最高层号通过**指数衰减的概率分布**随机选取。这使得生成的图在宏观上类似先前研究的可导航小世界（NSW）结构，同时显式地将不同特征距离尺度的边分离到不同层级中。
>
> 从顶层启动检索并利用边尺度分离，不仅大幅提升了相比 NSW 的性能，还实现了**对数级（logarithmic）的复杂度扩展**。此外，引入一种新的**启发式近邻选择算法（heuristic）**来挑选图的连接边，显著提升了高召回率区间以及高度聚类数据下的性能。实验评估表明，这一适用于通用度量空间的检索索引，在性能上大幅超越了此前仅适用于向量空间的开源最优算法；同时，该算法与跳表（skip list）结构的相似性使其天然具备均衡的分布式实现潜力。

---

## 1. 引言（Introduction）

信息资源的持续增长催生了对可扩展、高效相似性检索数据结构的迫切需求。最常见的问题定义是 **K 最近邻搜索（K-NNS）**：给定数据元素之间的距离函数，从数据集中找出距查询点距离最小的 $K$ 个元素。它广泛应用于非参数机器学习、大规模图像特征匹配以及语义文档检索等场景。

- **暴力扫描（Naïve approach）**：需要计算查询点与数据集中每一个元素的距离，时间复杂度随数据量线性增长 $O(N)$，在大规模数据上不可行。
- **精确 K-NNS 与维度灾难**：受限于**维度灾难（curse of dimensionality）**，精确索引仅在相对低维的数据上能带来明显加速。
- **近似最近邻搜索（K-ANNS）**：通过允许少量误差换取数量级的加速；检索质量以**召回率（Recall）**度量，即返回的真实最近邻个数与 $K$ 的比值。

主流 K-ANNS 路线包括：近似树算法（FLANN、Annoy）、局部敏感哈希（LSH）、乘积量化（PQ）以及**近邻图（Proximity Graph）**。近邻图在高维数据上表现出极佳性能，但传统近邻图路由存在**幂律（power-law）步数增长**，导致在低维数据或聚类数据上出现极端退化。

本文提出的 **HNSW** 是一种全新的纯图增量式 K-ANNS 结构，三大核心贡献为：
1. **显式选择图的入口节点（enter-point node）**，消除随机起点的盲目爬坡；
2. **按不同长度尺度分离连接边（separation of links by different scales）**，将图组织为嵌套多层；
3. **采用进阶启发式规则选择近邻边**，显著增强高召回与聚类场景下的连通性和性能。

从数据结构本质看，HNSW 可以直接理解为：**将经典概率跳表（Skip List）中的一维链表推广替换成了多维近邻图**。

> [!tip] 工程批注：为什么强调“通用度量空间”？
> HNSW 建图与检索全程只依赖 `distance(a, b)`，不要求坐标轴切分（不像 KD-tree）也不要求子空间正交分解（不像 PQ），因此既能处理欧氏/余弦向量，也能直接处理编辑距离、JS 散度、SQFD 等非欧甚至违反三角不等式的距离函数。

---

## 2. 相关工作（Related Works）

### 2.1 近邻图技术（Proximity Graph Techniques）

绝大多数图检索算法采用 **k-NN 图上的贪心路由（greedy routing）**：从某个入口节点出发（随机选取或由额外粗搜算法提供），每一步评估当前基准节点所有邻居到查询点的距离，选择距离最小的邻接点作为下一个基准节点，同时维护迄今发现的最优候选集，直到满足停止条件（如达到距离计算次数上限）。

- **与 Delaunay 图的关系**：k-NN 图中的最近邻连边是对 **Delaunay 图**的一种简单近似——Delaunay 图在理论上保证了最基本的贪心游走必然能找到精确最近邻。在缺乏空间先验结构时无法高效构造精确 Delaunay 图，但仅靠点间距离即可近似构造 k-NN 图。
- **传统 k-NN 图的两大缺陷**：
  1. 路由步数随数据规模呈**幂律扩展**，数据一大跳数急剧上升；
  2. 可能丢失**全局连通性**，在聚类数据上检索效果极差。
- **NSW（Navigable Small World，又称 MSW）**：作者此前提出的可导航图方案。将元素按**随机顺序**逐个插入，每个新元素与已插入元素中最近的 $M$ 个点建立双向连接（通过多次随机起点贪心搜索找到）。**早期插入节点之间的“最近邻”连边，在后续海量点插入后自然演变成横跨全局枢纽（hub）的长距离“高速公路”**，从而维持全局连通并降低跳数。但 NSW 的复杂度仍是**多对数（polylogarithmic）**，导致在低维数据集上严重退化，甚至比树算法慢几个数量级。

### 2.2 可导航小世界网络模型（Navigable Small World Models）

贪心路由跳数呈对数或多对数增长的网络称为可导航小世界网络：
- **Kleinberg 晶格模型**：在 $d$ 维规则晶格上按概率 $r^{-\alpha}$ 添加长距离随机边；当且仅当 $\alpha = d$ 时贪心跳数呈多对数增长，其余任意 $\alpha$ 均为幂律。
- **无标度网络模型（Scale-free models）**：贪心搜索复杂度退化为更差的幂律。
- **共同局限**：Kleinberg 模型和无标度模型均需预先知晓全局数据分布，无法用于动态检索；而 NSW 以去中心化生长机制在任意空间自组织出可导航网络，却仍受困于多对数复杂度瓶颈。

---

## 3. 动机与核心直觉（Motivation）

### 3.1 为什么 NSW 会退化为多对数复杂度？

NSW 的一次贪心搜索分为两个阶段：
1. **拉远阶段（zoom-out）**：从随机低度数节点出发，沿度数越来越高的节点往上爬，直到节点的特征边长半径达到与查询点的距离尺度。爬坡中途极易卡在远离目标的伪局部极小值。
2. **拉近阶段（zoom-in）**：到达枢纽后，沿越来越短的边逼近目标。

即便跳过 zoom-out、直接从度数最大的枢纽出发，NSW 单次搜索的总距离计算次数仍近似满足：

$$\text{距离计算次数} \approx \underbrace{\text{平均贪心跳数 } O(\log N)}_{\text{路径长度}} \times \underbrace{\text{枢纽节点平均度数 } O(\log N)}_{\text{每跳邻居检查量}} = O(\log^2 N)$$

因为随着规模扩大，搜索路径必然反复经过早期枢纽节点，而枢纽节点的度数本身也会随 $N$ 呈对数增长，两个对数相乘锁死了多对数复杂度。

### 3.2 核心突破一：按边长度尺度显式分层（Fig. 1）

HNSW **按边的长度尺度将连接分离到不同层级（layers）中**，使得每个节点在任意一层上的最大连接数都严格受限于**常数**（与数据规模 $N$ 无关），从而把总查询复杂度降至真正的对数级 $O(\log N)$。

- 每个元素插入时按指数衰减概率分布随机抽签一个最高层号 $l$；
- 第 $l_c$ 层只包含所有最高层 $\ge l_c$ 的元素子集，并仅构建该子集上的近似 Delaunay“短边”；
- 越往高层节点越稀疏，其“层内短边”在全局视角下就是最长的高速公路；
- **检索流程**：从顶层固定入口 `ep` 出发 $\rightarrow$ 每层以 `ef = 1` 贪心走到局部最近点 $\rightarrow$ 垂直下钻到下一层 $\rightarrow$ 第 0 层以参数 `ef` 精细检索。

```mermaid
flowchart TB
    subgraph L2["Layer 2（最稀疏 · 最长特征边长）"]
        ep2(("入口点 ep")) -->|"贪心步 ef=1"| a2(("枢纽 A"))
    end
    subgraph L1["Layer 1（中等密度 · 中等边长）"]
        ep1(("ep")) --- m1(("节点")) --- a1(("枢纽 A"))
        a1 -->|"贪心步 ef=1"| b1(("枢纽 B"))
    end
    subgraph L0["Layer 0（全量节点 · 最短特征边长）"]
        ep0(("ep")) --- n01(("·")) --- a0(("A")) --- n02(("·")) --- b0(("枢纽 B"))
        b0 -->|"束搜索 ef"| n03(("局部邻居")) --> q0(("查询目标 q"))
    end
    a2 ==>|"垂直下钻"| a1
    b1 ==>|"垂直下钻"| b0
```

与 NSW 不同，**HNSW 不再需要插入前全局打乱数据（shuffle）**——随机性由层号分布自身提供，因此即使数据分布随时间缓慢漂移，也支持真正的增量建图。

### 3.3 核心突破二：近似 RNG 的启发式选边（Fig. 2）

如果插入新点 $q$ 时只简单连接距离最近的 $M$ 个点，在**高度聚类的数据**中，所有 $M$ 条边都会耗尽在当前簇内部，导致簇与簇之间彻底断联。

HNSW 引入**启发式选边规则**（思想类似于 SA-tree）：按距 $q$ 从近到远考察候选点 $e$，**只有当 $e$ 离 $q$ 更近于 $e$ 离所有已选邻居 $r \in R$ 的距离时，才建立连接**：

$$\forall r \in R,\quad d(q, e) < d(e, r)$$

```mermaid
flowchart LR
    subgraph C1["Cluster 1"]
        n1(("点1")) --- r(("已选邻居 r"))
        r --- q(("新插入点 q"))
        q -. "被 r 遮挡, 剪枝跳过" .- n2(("同向点"))
        r --- n2
    end
    subgraph C2["Cluster 2"]
        e2(("跨簇点 e₂")) --- c2a(("点")) --- c2b(("点"))
    end
    q ===|"满足 d(q,e₂) < d(e₂,r), 保留跨簇桥边"| e2
```

当候选集足够大时，该启发式能够把精确的**相对邻域图（Relative Neighborhood Graph, RNG）**作为子图包含进来——RNG 是仅凭点间距离即可推导的 Delaunay 最小子图，能够在孤立簇间架起关键桥梁以维持全局连通；而在 1D 数据特例下，RNG 与精确 Delaunay 图重合，HNSW 平滑退化为标准 1D 概率跳表。

> [!tip] 工程批注：与 DiskANN / Vamana 的演进关系
> HNSW 启发式判据 $d(q, e) < d(e, r)$ 等价于松弛因子 $\alpha = 1.0$；后续微软 DiskANN（Vamana 图）将其推广为 $\alpha \cdot d(e, r) > d(q, e)$（通常 $\alpha \approx 1.2$），在单层图上同时保留长边和局部连通性。

---

## 4. 五大核心算法详述（Algorithm Description）

### Algorithm 1: `INSERT(hnsw, q, M, Mmax, efConstruction, mL)`

- **输入**：多层图 `hnsw`、新元素 `q`、建边数 `M`、每层最大度数 `Mmax`（第 0 层为 `Mmax0`）、建图动态候选集大小 `efConstruction`、层高归一化因子 `mL`
- **输出**：插入 `q` 并更新后的多层图 `hnsw`

```text
 1: W ← ∅                                   // 当前找到的最近邻列表
 2: ep ← get enter point for hnsw
 3: L ← level of ep                         // 当前图的最高层号
 4: l ← ⌊-ln(unif(0..1)) · mL⌋              // 按几何分布随机决定新点最高层
 5: for lc ← L ... l + 1:                   // 阶段一：高层粗定位（ef = 1）
 6:     W ← SEARCH-LAYER(q, ep, ef=1, lc)
 7:     ep ← get the nearest element from W to q
 8: for lc ← min(L, l) ... 0:               // 阶段二：逐层精细建边
 9:     W ← SEARCH-LAYER(q, ep, efConstruction, lc)
10:     neighbors ← SELECT-NEIGHBORS(q, W, M, lc)     // 调用 Alg. 3 或 Alg. 4
11:     add bidirectional connections from neighbors to q at layer lc
12:     for each e ∈ neighbors:             // 检查老邻居是否超度
13:         eConn ← neighbourhood(e) at layer lc
14:         if |eConn| > Mmax:              // 若 lc = 0 则上限取 Mmax0
15:             eNewConn ← SELECT-NEIGHBORS(e, eConn, Mmax, lc)
16:             set neighbourhood(e) at layer lc to eNewConn
17:     ep ← W                              // 本层结果作为下一层入口
18: if l > L:                               // 突破历史最高层时更新全局入口
19:     set enter point for hnsw to q
```

### Algorithm 2: `SEARCH-LAYER(q, ep, ef, lc)`

- **输入**：查询点 `q`、入口点集 `ep`、返回最近邻数 `ef`、目标层号 `lc`
- **输出**：第 `lc` 层中距 `q` 最近的 `ef` 个近似邻居 `W`

```text
 1: v ← ep                                  // 已访问集合（Visited）
 2: C ← ep                                  // 待扩展候选集（小根堆：按距 q 从近到远）
 3: W ← ep                                  // 动态最近邻列表（大根堆：方便取最远点 f）
 4: while |C| > 0:
 5:     c ← extract nearest element from C to q
 6:     f ← get furthest element from W to q
 7:     if distance(c, q) > distance(f, q): // 核心终止判据：所有更近候选已探索完
 8:         break
 9:     for each e ∈ neighbourhood(c) at layer lc:
10:         if e ∉ v:
11:             v ← v ∪ {e}
12:             f ← get furthest element from W to q
13:             if distance(e, q) < distance(f, q) or |W| < ef:
14:                 C ← C ∪ {e}
15:                 W ← W ∪ {e}
16:                 if |W| > ef:
17:                     remove furthest element from W to q
18: return W
```

### Algorithm 3: `SELECT-NEIGHBORS-SIMPLE(q, C, M)`

```text
 1: return M nearest elements from C to q
```

### Algorithm 4: `SELECT-NEIGHBORS-HEURISTIC(q, C, M, lc, extendCandidates, keepPrunedConnections)`

- **输入**：基准点 `q`、候选集 `C`、目标邻居数 `M`、层号 `lc`、是否扩展候选 `extendCandidates`（默认 `false`，仅极度聚类数据开启）、是否补齐被裁边 `keepPrunedConnections`
- **输出**：兼顾近邻性与方向多样性的 `M` 个邻居集合 `R`

```text
 1: R ← ∅                                   // 最终选中的邻居集
 2: W ← C                                   // 候选工作队列
 3: if extendCandidates:                    // 可选：纳入候选点的 1-hop 邻居
 4:     for each e ∈ C:
 5:         for each e_adj ∈ neighbourhood(e) at layer lc:
 6:             if e_adj ∉ W:
 7:                 W ← W ∪ {e_adj}
 8: Wd ← ∅                                  // 暂存被剪枝丢弃的候选点
 9: while |W| > 0 and |R| < M:
10:     e ← extract nearest element from W to q
11:     if e is closer to q compared to any element from R:  // ∀r∈R, d(q,e) < d(e,r)
12:         R ← R ∪ {e}                     // 方向不冗余，保留
13:     else:
14:         Wd ← Wd ∪ {e}                   // 被已有邻居遮挡，暂存
15: if keepPrunedConnections:               // 若不足 M 个，用最近的被裁点补足度数
16:     while |Wd| > 0 and |R| < M:
17:         R ← R ∪ {extract nearest element from Wd to q}
18: return R
```

### Algorithm 5: `K-NN-SEARCH(hnsw, q, K, ef)`

```text
 1: W ← ∅
 2: ep ← get enter point for hnsw
 3: L ← level of ep
 4: for lc ← L ... 1:
 5:     W ← SEARCH-LAYER(q, ep, ef=1, lc)
 6:     ep ← get nearest element from W to q
 7: W ← SEARCH-LAYER(q, ep, ef, lc=0)
 8: return K nearest elements from W to q
```

> [!warning] 工程批注：论文伪代码 vs 工业实现（`hnswlib` / Milvus Knowhere）
> 1. **下层入口传递**：Algorithm 1 第 17 行写的是 `ep ← W`，但工业界实现为减少开销通常只传最近的那 1 个点给下一层。
> 2. **超度裁剪单向性**：Algorithm 1 第 12–16 行收缩老邻居时只修改老邻居的出边而不反向删边，因此实际图中存在少量有向边，节省并发锁开销且不损连通性。

---

## 4.1 构图参数的影响（Parameter Analysis）

`mL` 和 `Mmax0` 将三类经典图索引统一到了同一框架：

| 参数配置 | 退化成的图结构 | 搜索复杂度 |
| :--- | :--- | :--- |
| $m_L = 0,\; M_{\max 0} = M$（配合 Alg. 3） | 传统有向 k-NN 图 | 幂律（Power-law） |
| $m_L = 0,\; M_{\max 0} = \infty$ | 基础 NSW 图 | 多对数（Polylogarithmic） |
| $m_L > 0,\; M_{\max 0} = 2M$（配合 Alg. 4） | 可控层次 HNSW 图 | 对数级 $O(\log N)$ |

### 核心参数调优规律

1. **层高因子 $m_L$**：最优理论推荐为 $m_L = \frac{1}{\ln M}$（等价于跳表晋升概率 $p = 1/M$，层间平均仅重叠 1 个邻居）。
   - **低维随机数据（10M, $d=4$，Fig. 3）**：开启分层使耗时骤降约 **4 倍**（0.04 ms $\rightarrow$ 0.01 ms）。
   - **真实中维数据（5M SIFT, $d=128$，Fig. 5）**：分层与启发式均有明显收益（0.144 ms $\rightarrow$ 0.096 ms），其中启发式贡献更大。
   - **极高维随机数据（$d=1024$，Fig. 4）**：分层收益极微（14.20 ms $\rightarrow$ 14.14 ms），但无负面开销。
2. **第 0 层最大度数 $M_{\max 0}$**（Fig. 6）：5M SIFT（$M=20$）上，在 Recall=0.94 时将 $M_{\max 0}$ 从 20 提到 $2M = 40$，耗时从 **1.1 ms 暴降至 0.20 ms（5.5 倍提速）**；继续增至 200 几乎无额外收益且徒增内存。默认锁定 **$M_{\max 0} = 2M$**。
3. **启发式选边 vs 简单最近邻**（Fig. 7）：在 100 个隔离聚类（10M, $d=10$）上，简单选边（Alg. 3）无论耗时多久召回都**卡死在 0.47**；启发式（Alg. 4）可迅速达到 **1.00 满召回**。
4. **实际需用户调节的参数**：
   - **$M \in [5, 48]$**（常用 16 / 32）：低维或低召回选小 $M$ 更快，高维或高召回选大 $M$（Fig. 8），图内存近似正比于 $M$。
   - **$efConstruction$**：建议设到让建图期搜索召回达 $\sim 0.95$（如 100~200）；10M SIFT 上 40 核 `efConstruction=100` 仅需 **3 分钟**建完且检索耗时基本饱和（Fig. 9、Fig. 10）。
   - **$ef$（查询期，$\ge K$）**：在 $d=4$ 数据规模从 $10^0$ 增至 $10^8$ 时，维持 Recall=0.999 所需的平均 `ef` 迅速在 `10.5` 附近饱和为常数（Fig. 11）。

---

## 4.2 复杂度与内存分析（Complexity Analysis）

### 4.2.1 搜索复杂度：$O(\log N)$

在每层为精确 Delaunay 图的理想假设下：
1. **单层期望跳数为常数**：当前层游走遇到的任意节点恰好也属于上一层的固定概率为 $p = e^{-m_L}$。因为上一层贪心已停在当前入口点，本层必在触及任何更近上层节点前停止，故走 $s$ 步未终止的概率上界为 $e^{-s \cdot m_L}$。由几何级数求和，单层期望步数上界为：
   $$S = \frac{1}{1 - e^{-m_L}}$$
2. **每层距离计算量为常数**：假设大数据集极限下 Delaunay 平均度数有常数上界 $C$，则每层期望计算量 $\le C \cdot S$。
3. **乘以期望层数**：最高层号期望为 $O(\log N)$，故总检索复杂度为 $O(\log N)$。

> [!note] 论文的严谨保留
> 实际 HNSW 以固定度数图近似 Delaunay，第 0 层需要靠 `ef` 回溯。低维仿真证实 `ef` 随 $N$ 趋于常数饱和；但**高维空间中精确 Delaunay 的平均度数随维度指数增长**，极大规模高维下是否严格保持对数扩展仍有待进一步理论证明。

### 4.2.2 建图复杂度：$O(N \log N)$

单元素期望出现的层数由论文公式 (1) 给出：

$$E[l + 1] = E\big[-\ln(\text{unif}(0, 1)) \cdot m_L\big] + 1 = m_L + 1$$

单次插入与单次查询同阶 $O(\log N)$，全量建图复杂度为 $O(N \log N)$，且极易多线程并发（40 核近线性加速，Fig. 9）。

### 4.2.3 内存开销（不含原始向量）

$$\text{Memory}_{\text{per node}} \approx \big(M_{\max 0} + m_L \cdot M_{\max}\big) \times \text{bytes\_per\_link}$$

在数据集上限 40 亿以内、每条边占 4 字节整数 ID 时，对于典型 $M \in [6, 48]$，**单节点图结构内存约为 60 ~ 450 字节**。

---

## 5. 实验评估（Performance Evaluation）

基于 C++ `nmslib` 与单头文件紧凑版 `hnswlib`，采用 C 风格连续内存布局与硬件/软件内存预取（prefetching）。

### 5.1 对比基线 NSW（Fig. 12）

- 10M $d=4$ 随机向量、超高召回（$1-\text{recall} = 3\times 10^{-4}$）：HNSW 仅需 **~170 次**距离计算，原版 NSW 需 **40,000 次**（差距超 200 倍）。
- $d=8$、Recall=0.95、规模 $10^2 \to 3\times 10^7$：HNSW 距离计算从 80 平缓对数增长至 **330 次**（耗时维持在 **0.05 ms**），NSW 飙升至 **1200 次**（耗时 **2.5 ms**）。

### 5.2 欧氏 / 向量空间对比（Table 1 & Fig. 13）

评测平台：`ann-benchmarks`，单线程查询 1000 条 Query，10-NN，对比 **NSW、FLANN、Annoy、VP-tree、FALCONN**：

| 数据集 | 规模 | 维度 $d$ | 距离 | 暴力耗时 | Fig. 13 核心结果（10-NN） |
| :--- | :---: | :---: | :---: | :---: | :--- |
| SIFT | 1M | 128 | L2 | 94 ms | HNSW 0.1ms 达 ~0.95；Annoy ~0.35，FLANN ~0.20 |
| GloVe | 1.2M | 100 | Cosine | 95 ms | HNSW 1ms 达 ~0.95；NSW ~0.65，Annoy/FLANN ~0.55 |
| CoPhIR | 2M | 272 | L2 | 370 ms | HNSW 1ms 接近 1.00；NSW ~0.85，Annoy ~0.70 |
| Random | 30M | 4 | L2 | 590 ms | HNSW 0.1ms 即达 ~1.00；高召回全面领先 |
| DEEP | 1M | 96 | L2 | 60 ms | HNSW 0.1ms 达 ~0.75、1ms 达 1.00，大幅领先 |
| MNIST | 60k | 784 | L2 | 22 ms | HNSW 0.1ms 达 ~0.85；Annoy/VP-tree 仅 ~0.20 |

### 5.3 广义非度量空间对比（Table 2 & Fig. 14）

在包含不对称及违反三角不等式度量的 5 个数据集上，HNSW **全部夺冠**：

| 数据集 | 规模 | 维度 / 类型 | 距离度量 | 暴力耗时 | 相对原版 NSW / 对手表现 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Wiki-sparse | 4M | $10^5$（稀疏） | Sparse Cosine | 5.9 s | 10ms 达 0.95（NSW 0.62），比 NAPP 快百倍 |
| Wiki-8 | 2M | 8（主题直方图） | JS 散度 | - | 提升最猛：比 NSW/kNN 少近 **3 个数量级**距离计算 |
| Wiki-128 | 2M | 128（主题直方图） | JS 散度 | 1.17 s | 3ms 达 0.95（NSW 0.88），远胜 VP-tree / NAPP |
| ImageNet | 1M | 272（图像签名） | SQFD | 18.3 s | 50ms 达 0.97（NSW 0.91），100ms 达 0.99 |
| DNA | 1M | 基因组序列 | Levenshtein 编辑距离 | 2.4 s | 30ms 达 0.94（NNDescent/NAPP 0.82） |

### 5.4 2 亿规模 SIFT 对比 Faiss IVF-PQ（Table 3 & Fig. 15）

硬件：128 GB RAM 服务器，200M SIFT（1-NN）：

| 算法 | 构建耗时 | 峰值内存 | 核心参数 | 1 ms Recall | 10 ms Recall | 20 ms Recall |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: |
| **HNSW (1) 高精度** | 5.6 h | 64 GB | `M=16, efC=500` | **0.94** | **1.00** | **1.00** |
| **HNSW (2) 快构图** | **42 min** | 64 GB | `M=16, efC=40` | **0.90** | **0.99** | **1.00** |
| Faiss (1) | 12 h | 30 GB | `PQ64, IMI2×14` | 0.43 | 0.60 | 0.60 |
| Faiss (2) | 11 h | **23.5 GB** | `PQ32, IMI2×14` | 0.57 | 0.78 | 0.82 |

> [!note] 规模扩展插图观察（Fig. 15 inset）
> 在 128 维 SIFT 上维持 Recall=0.95，HNSW 查询耗时随规模变化为：`1M: 0.14 ms` $\rightarrow$ `10M: 0.25 ms` $\rightarrow$ `100M: 0.56 ms`（略微偏离严格对数增长，源于 128 维较高的有效维度）。

---

## 6. 讨论、局限与现代工程演进（Discussion）

### 核心价值：多尺度鲁棒性

真实数据在不同空间尺度上往往呈现不同的有效维度（例如高维超立方体中的低维流形曲线）。HNSW 同时在低维与高维都达到顶尖性能，省去了用户针对不同分布反复切换索引结构的成本。

### 原论文指出的 4 项局限与现代向量库（如 Milvus 3.0）解法

| 论文局限 / 未来工作 | 具体问题 | 现代向量库工程解法 |
| :--- | :--- | :--- |
| **1. 内存占用偏高** | 200M SIFT 需 64 GB RAM（全图+原向量常驻内存），为 PQ 的 2~2.7 倍 | `HNSW + SQ8/PQ/BQ/RaBitQ` 量化压缩，或采用外存图索引 **DiskANN / AISAQ** |
| **2. 需手动调参 $M$** | 唯一强敏感建图参数，作者建议未来探索自动推断 | Milvus `AUTOINDEX` 按维度与数据分布自动映射 |
| **3. 缺少更新与删除** | 仅支持只增不删的增量插入 | **逻辑删除位图（Delete Bitset / Tombstone）** + 后台 Compaction 重建 Segment |
| **4. 顶层入口分布式拥塞** | 固定从顶层入口启动，跨机拆分单图会导致顶层少数节点成为热点；论文建议借鉴 Skip Graph | 工业界主流不跨机拆单图，改用 **Shard + Segment 独立建图 + 多副本（ResourceGroup/Domain）** 水平扩容 |

---

> [!tip] 一句话总结
> HNSW 的成功并不是“只靠分层”——消融实验证明：**按边尺度分层（Skip List 化）** 解决了低维幂律/多对数扩展瓶颈，而 **Algorithm 4 启发式选边（RNG 近似）** 才是解决真实高维与聚类数据高召回瓶颈的灵魂，两者合体造就了至今最通用的内存向量索引。
