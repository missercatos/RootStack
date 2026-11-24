

建议先阅读: [[E_栈_Stack|G 栈 Stack]], [[F_队列_Queue|H 队列 Queue]]

---

## 原理

### 图是什么

社交网络中每个人是顶点，好友关系是边——你和朋友的"距离"是一度人脉，朋友的朋友是二度人脉。地图上每个路口是顶点，道路是边——GPS 导航就是在加权图上求最短路径。图是**最灵活的数据结构**：树是"无环连通图"，链表是"每个节点恰好一条出边的有向图"，哈希表的冲突链是"每个桶一条出边的图"——几乎所有数据结构都是图的特例。

**与其他数据结构的对比**：

| | 数组/链表 | 树 | 图 |
|--|----------|-----|-----|
| 结构 | 线性 | 层次 | **任意** |
| 节点关系 | 前驱/后继 | 父/子 | **任意多邻居** |
| 典型操作 | 按下标访问 | 遍历/搜索 | **路径查找/连通性/排序** |
| 复杂度 | $O(1)$ 或 $O(n)$ | $O(\log n)$ 或 $O(n)$ | **$O(V+E)$** |

![[../assets/images/有向图.png]]
![[../assets/images/无向图.png]]

### 图在哪里

- **地图导航**：加权图 + Dijkstra/A* 寻路——Google Maps 每次导航本质是图搜索
- **社交网络**：好友推荐（二度好友 = BFS 两层）、影响力分析（连通分量大小）
- **包依赖管理**：npm/pip 的依赖关系是有向图，安装顺序 = 拓扑排序——环检测发现循环依赖
- **编译器**：函数调用图 + 拓扑排序确定编译顺序；控制流图 + DFS 检测死循环
- **网络流**：物流/供水/电路的最大流量 = 最大流问题（Dinic 算法）

![[../assets/images/图的分类.png]]

### 图的分类

| 维度 | 类型 | 说明 |
|------|------|------|
| 方向 | 有向图 / 无向图 | 边是否有方向 |
| 权重 | 加权图 / 无权图 | 边是否有数值权重 |
| 连通性 | 连通 / 非连通 | 任意两点是否可达 |
| 密度 | 稠密图（$E \approx V^2$）/ 稀疏图（$E \approx V$） | 边的数量级 |

![[../assets/images/有向图.png]]
![[../assets/images/无向图.png]]

### 度数、边数与连通性

**握手定理**：

- 无向图：所有顶点的度数之和 $=2E$；边数 $E=\frac{1}{2}\sum \deg(v)$。
- 有向图：入度之和 $=$ 出度之和 $=E$；总度数 $=2E$。
- 推论：无向图中度数为奇数的顶点个数一定是偶数。

**边数极值**（$n$ 个顶点）：

| 问题 | 答案 |
|------|------|
| 无向图最多边数 | $n(n-1)/2$（完全图）|
| 有向图最多边数 | $n(n-1)$（每对顶点两个方向）|
| 无向连通图最少边数 | $n-1$（树）|
| 非连通无向图最多边数 | $(n-1)(n-2)/2$（$n-1$ 个点的完全图 + 1 个孤立点）|
| 保证 $n$ 个点任何情况下都连通的最少边数 | $(n-1)(n-2)/2+1$ |

> 注意区分"连通图最少边数"（$n-1$）和"保证任何情况下连通的最少边数"（$(n-1)(n-2)/2+1$）。前者是"存在一种连法"，后者是"无论怎么连都连通"。

**邻接矩阵 / 邻接表的性质**：

| 性质 | 邻接矩阵 | 邻接表 |
|------|----------|--------|
| 空间 | $O(n^2)$ | $O(n+e)$ |
| 无向图对称性 | **一定对称** | —— |
| 有向图对称性 | 不一定（可以对称）| —— |
| 无向图非零元素 | 至少 $2(n-1)$（连通时）| 边结点 $2e$ |
| 有向图边结点 | —— | $e$ |
| 表头结点数 | —— | $n$ |
| 判边 | $O(1)$ | $O(\deg(u))$ |

**遍历与连通性**：

- 无向图从任一顶点出发一次 DFS/BFS 能访问所有顶点 ⇔ **连通图**；
- 有向图从某一顶点出发能访问所有顶点，只说明该点可达其他点（不一定是强连通）；
- BFS 用**队列**，DFS 用**栈/递归**；
- BFS 生成树高度 ≤ DFS 生成树高度（无权图）；
- DFS 类似二叉树的**先序**，BFS 类似**层序**。

### 两种存储方式

| | 邻接矩阵 | 邻接表 |
|------|---------|-------|
| 空间 | $O(V^2)$ | $O(V + E)$ |
| 判边 $(u,v)$ 是否存在 | $O(1)$ — 直接访问 `matrix[u][v]` | $O(\deg(u))$ — 遍历邻接表 |
| 遍历所有邻居 | $O(V)$ — 扫描整行 | $O(\deg(u))$ — 仅遍历存在的边 |
| 适用 | 稠密图（$E \approx V^2$），Floyd-Warshall | 稀疏图（$E \ll V^2$），DFS/BFS/Dijkstra |

**邻接表的实现细节**：实际工程中，邻接表用 `vector<vector<int>>` 或 CSR 格式（类比稀疏矩阵一章）而非链表——因为 `vector` 的缓存友好性更好，且边的集合在构建后很少改变。

### BFS 与 DFS

![[graph_bfs.gif]]


![[../assets/images/图遍历算法对比.png]]

BFS 和 DFS 是图遍历的两条基本路径：

| | BFS | DFS |
|------|------|------|
| 数据结构 | 队列 | 栈（递归/显式） |
| 遍历特性 | 层序：先处理最近发现的节点 | 深度优先：一路到底再回溯 |
| 最短路 | **无权图的单源最短路径**——首次发现即是最短 | 不保证最短路 |
| 适用问题 | 最短路径、二分图判定、最小生成树（Prim） | 拓扑排序、强连通分量、回溯搜索 |
| 复杂度 | $O(V + E)$ | $O(V + E)$ |

### Dijkstra 算法

Dijkstra 算法求解**非负权图**上的单源最短路径。BFS 是 Dijkstra 在边权全为 1 时的特例——因为队列的 FIFO 性质天然维护了"距离递增"。

**算法正确性**基于贪心选择性质：

$$
\text{设 } d(v) \text{ 是当前已知的从源点到 } v \text{ 的最短距离。}
$$

每次从优先队列中取出 $d(v)$ 最小的顶点 $v$，此时 $d(v)$ 已为最终最短距离——因为任何尚未处理的顶点 $u$ 都有 $d(u) \geq d(v)$，而所有边权非负，不可能通过 $u$ 再找到更短的到 $v$ 的路径。

$$
d_{\text{final}}(v) = d(v) \quad \text{（一旦被优先队列弹出，即为终值）}
$$

**复杂度分析**：
- 朴素实现（每次遍历所有顶点找最小值）：$O(V^2)$
- 二叉堆：$O((V+E) \log V)$ —— 优先队列加速
- 斐波那契堆：$O(E + V \log V)$（理论最优，常数因子大）

### BFS → Dijkstra → A*

这三者构成一个连续谱：

```
BFS: 队列 (FIFO) 边权全为 1 ← 处理时间最早 = 距离最近
Dijkstra: 优先队列（最小堆） 边权 ≥ 0 ← 当前距离最小 = 最终最短距离
A*: 优先队列 + 启发式 边权 ≥ 0 ← d(v) + h(v) 最小（启发式估计到目标的剩余距离）
```

A* 将贪心选择从"已走距离最短"改为"已走距离 + 预计剩余距离最短"。若启发式函数 $h(v)$ 是可容许的（admissible，即 $h(v) \leq$ 真实剩余距离），A* 保证最优解。从这层意义上看，Dijkstra 就是 A* 在 $h(v) = 0$ 时的退化。

---

## 实现

### 加权邻接表

无权图的 BFS 只能求最短路径长度（边数），而 Dijkstra 需要边权重。我们用加权邻接表：

```c
#include <stdlib.h>
#include <limits.h>

// 加权邻接表边节点
typedef struct WeightedAdjNode {
 int vertex;
 int weight;
 struct WeightedAdjNode* next;
} WeightedAdjNode;

typedef struct {
 int V;
 WeightedAdjNode** adj;
} WeightedGraph;

WeightedAdjNode* create_wadj_node(int v, int w) {
 WeightedAdjNode* node = malloc(sizeof(WeightedAdjNode));
 node->vertex = v;
 node->weight = w;
 node->next = NULL;
 return node;
}

void wgraph_init(WeightedGraph* g, int V) {
 g->V = V;
 g->adj = calloc(V, sizeof(WeightedAdjNode*));
}

void wgraph_destroy(WeightedGraph* g) {
 for (int i = 0; i < g->V; i++) {
 WeightedAdjNode* cur = g->adj[i];
 while (cur) {
 WeightedAdjNode* tmp = cur;
 cur = cur->next;
 free(tmp);
 }
 }
 free(g->adj);
}

// directed=1 有向，directed=0 无向
void wgraph_add_edge(WeightedGraph* g, int u, int v, int w, int directed) {
 WeightedAdjNode* node = create_wadj_node(v, w);
 node->next = g->adj[u];
 g->adj[u] = node;
 if (!directed)
 wgraph_add_edge(g, v, u, w, 1);
}
```

### BFS / DFS 遍历（无权图）

![[graph_dfs.gif]]


```c
typedef struct AdjNode { int vertex; struct AdjNode* next; } AdjNode;

void graph_bfs(AdjNode** adj, int V, int start) {
 int* visited = calloc(V, sizeof(int));
 int* queue = malloc(V * sizeof(int));
 int head = 0, tail = 0;
 visited[start] = 1;
 queue[tail++] = start;
 while (head < tail) {
 int u = queue[head++];
 for (AdjNode* cur = adj[u]; cur; cur = cur->next)
 if (!visited[cur->vertex]) {
 visited[cur->vertex] = 1;
 queue[tail++] = cur->vertex;
 }
 }
 free(visited); free(queue);
}

void graph_dfs(AdjNode** adj, int V, int start) {
 int* visited = calloc(V, sizeof(int));
 int stack[V], top = 0;
 stack[top++] = start;
 while (top > 0) {
 int u = stack[--top];
 if (visited[u]) continue;
 visited[u] = 1;
 for (AdjNode* cur = adj[u]; cur; cur = cur->next)
 if (!visited[cur->vertex])
 stack[top++] = cur->vertex;
 }
 free(visited);
}
```

### Dijkstra 最短路径

![[dijkstra.gif]]


![[../assets/images/Dijkstra算法.png]]

Dijkstra 的核心思想是**贪心**：每次从未确定的顶点中选出距离起点最近的顶点，用它去松弛其邻居。重复 V 次，每次选最近顶点需要 O(V)，总 O(V^2)。用最小堆优化后选顶点降为 O(log V)，总 O((V+E)log V)。

```mermaid
flowchart TD
 A["dist[start]=0, 其余 dist=INF"] --> B{"所有顶点已确定？"}
 B -->|否| C["从未确定顶点中选 dist 最小的 u"]
 C --> D["标记 u 为已确定"]
 D --> E["遍历 u 的每个邻居 v"]
 E --> F{"dist[u] + w(u,v) < dist[v]?"}
 F -->|是| G["更新 dist[v]"]
 G --> H["将 (v, dist[v]) 入堆"]
 H --> E
 E --> B
 B -->|是| I["结束，dist 数组即为最短路径"]
```

C 实现：用数组模拟最小堆作为优先队列。

```c
// ---------- 最小堆优先队列 ----------
typedef struct { int dist; int vertex; } PQNode;

typedef struct { PQNode* data; int size; int cap; } MinPQ;

void pq_init(MinPQ* pq, int cap) {
 pq->data = malloc(cap * sizeof(PQNode));
 pq->size = 0; pq->cap = cap;
}
void pq_destroy(MinPQ* pq) { free(pq->data); }

static void pq_swap(PQNode* a, PQNode* b) {
 PQNode t = *a; *a = *b; *b = t;
}

void pq_push(MinPQ* pq, int dist, int v) {
 int i = pq->size++;
 pq->data[i] = (PQNode){dist, v};
 while (i > 0) {
 int p = (i - 1) / 2;
 if (pq->data[p].dist <= pq->data[i].dist) break;
 pq_swap(&pq->data[p], &pq->data[i]);
 i = p;
 }
}

int pq_pop(MinPQ* pq, int* out_dist, int* out_v) {
 if (pq->size == 0) return -1;
 *out_dist = pq->data[0].dist;
 *out_v = pq->data[0].vertex;
 pq->data[0] = pq->data[--pq->size];
 int i = 0;
 while (1) {
 int smallest = i;
 int left = 2 * i + 1, right = 2 * i + 2;
 if (left < pq->size && pq->data[left].dist < pq->data[smallest].dist)
 smallest = left;
 if (right < pq->size && pq->data[right].dist < pq->data[smallest].dist)
 smallest = right;
 if (smallest == i) break;
 pq_swap(&pq->data[i], &pq->data[smallest]);
 i = smallest;
 }
 return 0;
}

int pq_empty(MinPQ* pq) { return pq->size == 0; }
// ---------- 堆结束 ----------

void dijkstra(WeightedGraph* g, int start, int* dist) {
 for (int i = 0; i < g->V; i++) dist[i] = INT_MAX / 2;
 dist[start] = 0;

 MinPQ pq;
 pq_init(&pq, g->V * 2);
 pq_push(&pq, 0, start);

 while (!pq_empty(&pq)) {
 int d, u;
 pq_pop(&pq, &d, &u);
 if (d != dist[u]) continue; // 过期条目跳过

 for (WeightedAdjNode* cur = g->adj[u]; cur; cur = cur->next) {
 int v = cur->vertex, w = cur->weight;
 if (dist[u] + w < dist[v]) {
 dist[v] = dist[u] + w;
 pq_push(&pq, dist[v], v);
 }
 }
 }
 pq_destroy(&pq);
}
```

### Kruskal 最小生成树

Kruskal 的核心思想：将所有边按权重排序，从小到大依次加入，若加入后不形成环则保留，直到有 V-1 条边。

```mermaid
flowchart LR
 A["所有边按 w 排序"] --> B["依次取最小边 (u,v,w)"]
 B --> C{"u 和 v 已连通？"}
 C -->|否| D["加入此边，合并 u 和 v"]
 C -->|是| E["跳过"]
 D --> F{"已有 V-1 条边？"}
 E --> B
 F -->|否| B
 F -->|是| G["生成树完成"]
```

C 实现需要并查集，这里直接内联一个简易版：

```c
#include <stdlib.h>

typedef struct { int u, v, w; } KEdge;

int kedge_cmp(const void* a, const void* b) {
 return ((KEdge*)a)->w - ((KEdge*)b)->w;
}

static int kruskal_find(int* parent, int x) {
 return parent[x] == x ? x : (parent[x] = kruskal_find(parent, parent[x]));
}

int kruskal(int V, KEdge* edges, int E) {
 int* parent = malloc(V * sizeof(int));
 int* rank = calloc(V, sizeof(int));
 for (int i = 0; i < V; i++) parent[i] = i;

 qsort(edges, E, sizeof(KEdge), kedge_cmp);

 int total_weight = 0, cnt = 0;
 for (int i = 0; i < E && cnt < V - 1; i++) {
 int pu = kruskal_find(parent, edges[i].u);
 int pv = kruskal_find(parent, edges[i].v);
 if (pu != pv) {
 if (rank[pu] < rank[pv]) { int t = pu; pu = pv; pv = t; }
 parent[pv] = pu;
 if (rank[pu] == rank[pv]) rank[pu]++;
 total_weight += edges[i].w;
 cnt++;
 }
 }
 free(parent); free(rank);
 return total_weight;
}
```

### Prim 最小生成树

Prim 的核心思想：从任意一个顶点出发，维护"已加入 MST 的顶点集合 $S$"，每次选择一条连接 $S$ 与 $V-S$ 的最小权边，把新顶点加入 $S$，直到所有顶点都加入。

```c
// 邻接矩阵版 Prim：O(V^2)，适合稠密图
int prim(int V, int** w) {
    int* dist = malloc(V * sizeof(int));   // 到 MST 的最小边权
    int* used = calloc(V, sizeof(int));
    for (int i = 0; i < V; i++) dist[i] = INT_MAX;  // 需 <limits.h>
    dist[0] = 0;
    int total = 0;
    for (int k = 0; k < V; k++) {
        int u = -1;
        for (int i = 0; i < V; i++)
            if (!used[i] && (u == -1 || dist[i] < dist[u])) u = i;
        if (dist[u] == INT_MAX) return -1;  // 图不连通
        used[u] = 1;
        total += dist[u];
        for (int v = 0; v < V; v++)
            if (!used[v] && w[u][v] < dist[v]) dist[v] = w[u][v];
    }
    free(dist); free(used);
    return total;
}
```

**Prim vs Kruskal**：

| 维度 | Prim | Kruskal |
|------|------|---------|
| 思路 | 从一个点"长"出一棵树 | 按边权从小到大"挑"边 |
| 适合 | **稠密图**（$E\approx V^2$）| **稀疏图**（$E\approx V$）|
| 复杂度 | 邻接矩阵 $O(V^2)$；堆优化 $O((V+E)\log V)$ | $O(E\log E)$ |
| 辅助结构 | 距离数组 / 优先队列 | 并查集 + 排序 |
| 负权 | 可用（只看边权）| 可用 |

> 选型口诀：**稠密图 Prim，稀疏图 Kruskal**。两者都是贪心，正确性都来自"割性质"（跨越任意割的最小边一定属于某棵 MST）。

---

## 常用算法复杂度

| 算法 | 用途 | 时间复杂度 | 条件 |
|------|------|-----------|------|
| BFS | 无权最短路径、层序遍历 | O(V+E) | 任意图 |
| DFS | 遍历、环检测、连通分量 | O(V+E) | 任意图 |
| Dijkstra | 单源最短路径 | O((V+E)logV) | 非负权 |
| Bellman-Ford | 单源最短路径（可负权） | O(VE) | 可检负环 |
| Floyd-Warshall | 全源最短路径 | O(V^3) | 稠密图 |
| Kruskal | 最小生成树 | O(E log E) | 任意图 |
| Prim | 最小生成树 | O((V+E)logV) | 任意图 |

#### Dijkstra 手算轨迹

给定加权有向图（5 个顶点 0-4），源点 = 0：

```mermaid
graph LR
    0 -->|10| 1
    0 -->|3| 2
    1 -->|1| 3
    1 -->|2| 4
    2 -->|2| 3
    3 -->|4| 4
```

边：(0→1,10), (0→2,3), (1→3,1), (1→4,2), (2→3,2), (3→4,4)

| 步 | 选取 u | dist[] 变化 | 邻居松弛 |
|:--:|:------:|:----------:|---------|
| 初始 | — | `[0,∞,∞,∞,∞]` | — |
| 1 | 0 (dist=0) | `[0,10,3,∞,∞]` | 0→1: 0+10=10, 0→2: 0+3=3 |
| 2 | 2 (dist=3) | `[0,10,3,5,∞]` | 2→3: 3+2=5 |
| 3 | 3 (dist=5) | `[0,10,3,5,9]` | 3→4: 5+4=9 |
| 4 | 4 (dist=9) | `[0,10,3,5,9]` | 4 无出边 |
| 5 | 1 (dist=10) | `[0,10,3,5,9]` | 1→3: 10+1=11>5 不更新, 1→4: 10+2=12>9 不更新 |

最终 dist = `[0, 10, 3, 5, 9]`。从 0 到各点的最短距离：0→0=0, 0→1=10, 0→2=3, 0→3=5, 0→4=9。

**核心推演：Dijkstra**

4 个顶点，源点 = 0，边：(0→1,5), (0→2,1), (1→3,2), (2→1,3), (2→3,7)。求 dist[]。

答案：

| 步 | u | dist[] | 松弛 |
|:--:|:-:|:------:|------|
| 初始 | — | `[0,∞,∞,∞]` | — |
| 1 | 0 | `[0,5,1,∞]` | 0→1:5, 0→2:1 |
| 2 | 2 (dist=1) | `[0,4,1,∞]` | 2→1: 1+3=4<5 更新 |
| 3 | 1 (dist=4) | `[0,4,1,6]` | 1→3: 4+2=6 |
| 4 | 3 (dist=6) | `[0,4,1,6]` | — |

最终 dist = `[0, 4, 1, 6]`。

#### Kruskal 手算轨迹

6 个顶点（0-5），边按权重排序后依次加入：

| 步 | 边 | w | Find(u), Find(v) | 动作 | 已选边数 |
|:--:|:---:|:---:|:----------------:|:----:|:-------:|
| 1 | (1,4) | 1 | 1≠4 | **选入** | 1 |
| 2 | (3,4) | 2 | 3≠4 | **选入** | 2 |
| 3 | (0,3) | 3 | 0≠3 | **选入** | 3 |
| 4 | (2,5) | 4 | 2≠5 | **选入** | 4 |
| 5 | (0,4) | 5 | 0 和 4 已连通（0→3→4）| 跳过（成环）| 4 |
| 6 | (1,3) | 6 | 1 和 3 已连通（1→4→3）| 跳过（成环）| 4 |
| 7 | (2,3) | 7 | 2≠3 | **选入** | 5 |

5 条边（V-1=5），MST 总权重 = 1+2+3+4+7 = 17。

**核心推演：Kruskal**

5 个顶点（0-4），边：(0,1,2), (0,2,5), (1,2,1), (1,3,6), (2,3,3), (3,4,4)。画出 MST。

答案：

按权重排序：(1,2,1), (0,1,2), (2,3,3), (3,4,4), (0,2,5), (1,3,6)

| 步 | 边 | w | 动作 |
|:--:|:---:|:---:|:----:|
| 1 | (1,2) | 1 | 选入 |
| 2 | (0,1) | 2 | 选入 |
| 3 | (2,3) | 3 | 选入 |
| 4 | (3,4) | 4 | 选入 |
| 5 | (0,2) | 5 | 跳过（0-1-2 已连通）|
| 6 | (1,3) | 6 | 跳过（1-2-3 已连通）|

MST 边：(1,2,1), (0,1,2), (2,3,3), (3,4,4)，总权重 = **10**。

---

## 高频考点（含真题与典型例题）

> 先给概念结论，再给真题与典型例题——考点在上、题目在下。图论选择题大多可以直接套下面的表。

### 概念考点速记

**1. 度数与边数**

| 结论 | 公式 |
|------|------|
| 无向图度数和 | $\sum \deg(v)=2E$ |
| 有向图入度/出度和 | $\sum \text{in}(v)=\sum \text{out}(v)=E$ |
| 有向图总度数 | $2E$ |
| 无向图最多边数 | $n(n-1)/2$ |
| 有向图最多边数 | $n(n-1)$ |
| 无向连通图最少边数 | $n-1$ |
| 非连通无向图最多边数 | $(n-1)(n-2)/2$ |
| 保证任何情况下连通的最少边数 | $(n-1)(n-2)/2+1$ |

> 无向图中奇度顶点个数一定是偶数——这是"度数和为偶数"的直接推论。

**2. 存储结构**

| 结论 | 邻接矩阵 | 邻接表 |
|------|----------|--------|
| 空间 | $O(n^2)$ | $O(n+e)$ |
| 无向图对称 | **一定对称** | —— |
| 有向图对称 | 可对称可不对称 | —— |
| 表头结点 | —— | $n$ 个 |
| 边结点 | —— | 有向图 $e$ 个；无向图 $2e$ 个 |
| 判边 $(u,v)$ | $O(1)$ | $O(\deg(u))$ |
| 适合 | 稠密图、Floyd | 稀疏图、DFS/BFS/Dijkstra |

**3. 遍历与连通性**

| 结论 | 说明 |
|------|------|
| BFS 用队列，DFS 用栈/递归 | DFS 类似先序，BFS 类似层序 |
| BFS 生成树高度 ≤ DFS 生成树高度 | 无权图 |
| 无向图一次 DFS/BFS 访问所有点 ⇔ 连通 | 从任一顶点出发都成立 |
| 有向图一次遍历访问所有点 | 只说明该点可达其他点，不一定强连通 |
| BFS 首次到达即最短 | 仅无权图；带权用 Dijkstra |

**4. 最小生成树与最短路径**

| 算法 | 适合 | 复杂度 | 限制 |
|------|------|--------|------|
| Prim | **稠密图** | $O(n^2)$（矩阵）/ $O((n+e)\log n)$（堆）| 无负权要求 |
| Kruskal | **稀疏图** | $O(e\log e)$ | 无负权要求 |
| Dijkstra | 单源最短路 | $O(n^2)$ / $O((n+e)\log n)$ | **不能有负权边** |
| Bellman-Ford | 单源最短路 | $O(ne)$ | 可负权，可检测负环 |
| Floyd | 全源最短路 | $O(n^3)$ | 可负权，不能有负权回路 |

- MST 有 $n-1$ 条边；边权互不相同时 MST 唯一；
- Dijkstra 不能处理负权；Floyd 允许负权但要求无负权回路；
- 关键路径/拓扑排序见 [[V_图的高级算法_AdvancedGraph|图的高级算法]]。

### 真题与典型例题

#### 一、度数与边数

```text
QUIZ
question: 在一个图中，所有顶点的度数之和等于图的边数的（ ）倍。
A: 1/2
B: 1
C: 2
D: 4
answer: C
explanation: 无向图每条边给两个端点各贡献 1 度，所以度数和 = 2E。
```

```text
QUIZ
question: 具有 n 个顶点的有向图最多有（ ）条边。
A: n
B: n(n-1)
C: n(n+1)
D: n²
answer: B
explanation: 每对有序顶点 (u,v) 和 (v,u) 各一条，共 n(n-1) 条；不允许自环。
```

```text
QUIZ
question: 一个有 n 个顶点的无向图最多有（ ）条边。
A: n
B: n(n-1)
C: n(n-1)/2
D: 2n
answer: C
explanation: 完全无向图每对顶点一条边，共 C(n,2)=n(n-1)/2。
```

```text
QUIZ
question: 在一个有向图中，所有顶点的入度之和等于所有顶点的出度之和的（ ）倍。
A: 1/2
B: 1
C: 2
D: 4
answer: B
explanation: 每条有向边贡献一个入度和一个出度，所以两者都等于 E，比例为 1。
```

```text
QUIZ
question: 设某无向图中有 n 个顶点 e 条边，则该无向图中所有顶点的度数之和为（ ）。
A: n
B: e
C: 2n
D: 2e
answer: D
explanation: 握手定理：无向图度数和 = 2e。
```

```text
QUIZ
question: 在一个具有 n 个顶点的有向图中，所有顶点的出度之和为 D_OUT，则所有顶点的入度之和为（ ）。
A: D_OUT
B: D_OUT-1
C: D_OUT+1
D: n
answer: A
explanation: 有向图入度之和恒等于出度之和，都等于边数 E。
```

```text
QUIZ
question: G 是一个非连通无向图，共有 28 条边，则该图至少有（ ）个顶点。
A: 7
B: 8
C: 9
D: 10
answer: C
explanation: 非连通图边数最多时，是 n-1 个点的完全图加 1 个孤立点。C(8,2)=28，所以 n-1=8，n=9。
```

#### 二、存储结构

```text
QUIZ
question: n 个顶点的无向连通图用邻接矩阵表示时，该矩阵至少有（ ）个非零元素。
A: n
B: 2(n-1)
C: n/2
D: n²
answer: B
explanation: 连通图至少有 n-1 条边；无向图每条边在对称矩阵中占两个位置，所以至少 2(n-1) 个非零元素。
```

```text
QUIZ
question: 若采用邻接矩阵法存储一个 n 个顶点的无向图，则该邻接矩阵是一个（ ）。
A: 上三角矩阵
B: 稀疏矩阵
C: 对角矩阵
D: 对称矩阵
answer: D
explanation: 无向边 (u,v) 与 (v,u) 同时存在，矩阵关于主对角线对称。
```

```text
QUIZ
question: 设某有向图中有 n 个顶点，则该有向图对应的邻接表中有（ ）个表头结点。
A: n-1
B: n
C: n+1
D: 2n-1
answer: B
explanation: 邻接表的表头数组为每个顶点各设一个表头结点，共 n 个。
```

```text
QUIZ
question: 设某有向图的邻接表中有 n 个表头结点和 m 个边结点，则该图中有（ ）条有向边。
A: n
B: n-1
C: m
D: m-1
answer: C
explanation: 有向图每条边在邻接表中对应一个边结点，所以边数 = m。
```

```text
QUIZ
question: 关于图的邻接矩阵，下列结论正确的是（ ）。
A: 有向图的邻接矩阵总是不对称的
B: 无向图的邻接矩阵总是不对称的
C: 有向图的邻接矩阵可以是对称的，也可以是不对称的
D: 无向图的邻接矩阵可以是不对称的，也可以是对称的
answer: C
explanation: 无向图邻接矩阵一定对称；有向图若每对顶点的两个方向边都存在且权相同，也可以对称。
```

#### 三、遍历与连通性

```text
QUIZ
question: 如果从无向图的任一顶点出发进行一次深度优先搜索可访问所有顶点，则该图一定是（ ）。
A: 连通图
B: 完全图
C: 有回路的图
D: 一棵树
answer: A
explanation: 从任一点都能到达所有点，正是连通的定义；不要求是完全图或树。
```

```text
QUIZ
question: 用邻接表表示图进行广度优先遍历时，通常借助（ ）来实现算法。
A: 栈
B: 队列
C: 树
D: 图
answer: B
explanation: BFS 逐层展开，用先进先出的队列保存同层待访问结点。
```

```text
QUIZ
question: 若从无向图的任意一个顶点出发进行一次广度优先搜索可以访问图中所有的顶点，则该图一定是（ ）图。
A: 非连通
B: 连通
C: 强连通
D: 有向
answer: B
explanation: 无向图中任一点可达所有点即连通；强连通是有向图的概念。
```

```text
QUIZ
question: 图的 BFS 生成树的树高比 DFS 生成树的树高（ ）。
A: 小
B: 相等
C: 小或相等
D: 大或相等
answer: C
explanation: BFS 每次走最短边数到达，生成树高度不会超过 DFS 的深度优先链；两者可能相等。
```

```text
QUIZ
question: 用邻接表表示图进行深度优先遍历时，通常借助（ ）来实现算法。
A: 栈
B: 队列
C: 树
D: 图
answer: A
explanation: DFS 一条路走到底再回溯，后进先出的栈（或系统调用栈）正好匹配。
```

```text
QUIZ
question: 深度优先遍历类似于二叉树的（ ）。
A: 先序遍历
B: 中序遍历
C: 后序遍历
D: 层次遍历
answer: A
explanation: DFS 先访问当前顶点，再递归访问邻居，和"根左右"的先序一致。
```

```text
QUIZ
question: 广度优先遍历类似于二叉树的（ ）。
A: 先序遍历
B: 中序遍历
C: 后序遍历
D: 层次遍历
answer: D
explanation: BFS 按距离逐层访问，正是二叉树的层序遍历。
```

```text
QUIZ
question: 图中有关路径的定义是（ ）。
A: 由顶点和相邻顶点序偶构成的边所形成的序列
B: 由不同顶点所形成的序列
C: 由不同边所形成的序列
D: 上述定义都不是
answer: A
explanation: 路径是顶点与边的交替序列，相邻顶点之间必须有边；顶点可以重复（简单路径才要求不重复）。
```

```text
QUIZ
question: 下列哪一种图的邻接矩阵是对称矩阵？
A: 有向图
B: 无向图
C: AOV 网
D: AOE 网
answer: B
explanation: 无向图的边没有方向，矩阵必然关于主对角线对称。
```

```text
QUIZ
question: 下列说法不正确的是（ ）。
A: 图的遍历是从给定的源点出发每一个顶点仅被访问一次
B: 遍历的基本算法有两种：深度遍历和广度遍历
C: 图的深度遍历不适用于有向图
D: 图的深度遍历是一个递归过程
answer: C
explanation: DFS 对有向图、无向图都适用；有向图只是遍历时要注意方向。
```

#### 四、最小生成树与最短路径

```text
QUIZ
question: 下面（ ）算法适合构造一个稠密图 G 的最小生成树。
A: Prim 算法
B: Kruskal 算法
C: Floyd 算法
D: Dijkstra 算法
answer: A
explanation: Prim 从一个点扩展，邻接矩阵实现 O(n²)，适合边多的稠密图；Kruskal 适合稀疏图。
```

```text
QUIZ
question: 一个有 n 个顶点 e 条边的无向连通网，其最小生成树含有（ ）条边。
A: n
B: n-1
C: e
D: e-1
answer: B
explanation: 任何含 n 个顶点的树都有 n-1 条边，MST 也不例外。
```

```text
QUIZ
question: 对于一个具有 n 个顶点 e 条边的无向图的邻接表表示，表头向量大小为（ ），邻接表的边结点个数为（ ）。
A: n，e
B: n，2e
C: 2n，e
D: 2n，2e
answer: B
explanation: 每个顶点一个表头，共 n 个；无向图每条边在两个顶点的链表中各出现一次，共 2e 个边结点。
```

---

## 应用场景

- **地图导航**: 加权图 + Dijkstra/A* 寻路
- **社交网络**: 好友推荐（二度好友）、影响力分析（连通分量大小）
- **包依赖管理**: 有向无环图（DAG）+ 拓扑排序确定安装顺序

---

## 练习

| 题号 | 题目 | 说明 |
|------|------|------|
| [743](https://leetcode.cn/problems/network-delay-time/) | 网络延迟时间 | Dijkstra |
| [1584](https://leetcode.cn/problems/min-cost-to-connect-all-points/) | 连接所有点的最小费用 | 最小生成树 |
| [200](https://leetcode.cn/problems/number-of-islands/) | 岛屿数量 | BFS/DFS 遍历 |
| [133](https://leetcode.cn/problems/clone-graph/) | 克隆图 | BFS/DFS + 哈希 |
| [207](https://leetcode.cn/problems/course-schedule/) | 课程表 | 拓扑排序 |

> 力扣 (LeetCode) 有对应题型，竞赛方向推荐力扣/Codeforces。

## 动手实验

| 编号 | 题目 | 说明 |
|:----:|------|------|
| E1 | 邻接矩阵 vs 邻接表空间对比 | 随机生成稀疏图（E = 2V）和稠密图（E = V^2/4），分别用邻接矩阵和邻接表存储，比较内存占用和遍历耗时 |
| E2 | Dijkstra 优先级队列必要性验证 | 分别用"优先队列"和"每次 O(V) 扫描"实现 Dijkstra，对顶点数 V=10000, E=50000 的图运行，对比耗时，验证堆优化从 O(V^2) 到 O(E log V) 的差距 |
| E3 | DFS/BFS 遍历树对比 | 对同一个图分别用 DFS 和 BFS 生成遍历树，打印两种遍历树的结构（边集），观察前驱子图与最短路径树的结构差异 |
