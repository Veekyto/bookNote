# 第三章 芯片规划

## 3.1 切割树

![alt text](image.png)
![alt text](image-1.png)
每个叶子节点代表一个模块，每个内部节点代表一条水平或垂直的切割线。  
H 为水平分割，V 为垂直分割，W 为轮型分割。

## 3.2 布局表示

**约束图：**

> 一个约束图由连接 n+ 2 加权节点的边组成——一个源节点 s，一个汇点节点 t，以及 n 个模块节点。

**序列对：**

> 一个序列对是一个模块排列的有序对(S+,S-)。这两个排列共同表示模块 a 和 b 之
> 间的几何关系。具体来说，如果 a 在 S+ 和 S-中都出现在 b 之前，则 a 位于 b 左侧。
> 否则，如果 a 在 S+ 中出现在 b 之前，但在 Sí 中不出现，则 a 位于 b 上方。

![alt text](image-2.png)

**主要讨论：**

> 布局转换为约束图。
> 布局转换为序列对。
> 序列对转换为布局。

1. 布局转换为约束图对
   ![alt text](image-3.png)
2. 布局转换为序列对
   ![alt text](image-4.png)
3. 序列对转换为布局
   ![alt text](image-5.png)
   ![alt text](image-6.png)

## 3.3 布局算法

### 3.3.1 Minimum-area floorplan

> 已知两种单元的多种长宽组合，得到两种单元的最小面积布局。

1. 得到多个单元的长宽函数
   ![alt text](image-11.png)
2. 长拼接和宽拼接情况下组合两个单元的函数
   ![alt text](image-12.png)
   ![alt text](image-13.png)
   ![alt text](image-14.png)
3. 对比长宽拼接各种情况下得到最小面积
   ![alt text](image-15.png)

### 3.3.2Linear Ordering Algorithm

> 一种启发式算法，在已知单元和连接关系情况下，得到单元的优先布局的顺序，使线尽可能小

定义以下三种不同的线网类型：
– Terminating nets have no other incident blocks that are unplaced.
– New nets have no pins on any block from the partially-constructed ordering.
– Continuing nets have at least one pin on a block from the partially-constructed
ordering and at least one pin on an unordered block.
![alt text](image-10.png)
算法步骤：
![alt text](image-8.png)
举例：
![alt text](image-9.png)
最后得到的优先布局的顺序应该为：
a-> b-> d-> e-> c.
**算法理解**
增益 gain 的计算为：Terminating nets-New nets，New nets 为后续增长的线长趋势，Terminating nets 为当前固定线长，增益越大，后续线长增长趋势小，优先级越高。

### 3.3.3Cluster Growth

> 结合以上两种算法，先用 Linear Ordering Algorithm 得到布局顺序，再用 Minimum-area floorplan 得到最小面积布局。
> 尽管它产生的解决方案一般，但聚类增长算法速度快且易于实现；因此，它经常用于为迭代算法（如 模拟退火）找到初始版图解决方案。

![alt text](image-16.png)

## 3.4 引脚分配

**使用同心圆进行引脚分配**
![alt text](image-17.png)
![alt text](image-18.png)
**拓扑引脚分配**

> 先投影，再用同心圆

![alt text](image-19.png)

# 第四章 全局布局与详细布局

## 4.1 优化目标

![alt text](image-20.png)
**线长估计（两引脚和多引脚）**
给定布局的布线长度估算。 布局过程中布线长度估算的一个重要考虑因素
是计算给定布线长度估算的速度。此外，该估算必须适用于两引脚和 多引
脚网络。对于两引脚网络，大多数布局工具使用两点（引脚） P1 (x1,y1) 和
P2 (x2,y2) 之间的曼哈顿距离 dM
![alt text](image-21.png)
对于多引脚网络，使用以下估算技术 。
半周长布线长度 (HPWL) 模型通常被使用，因为它相对准确且计算高效。具有 p 个引脚的网络的外接框是最小的矩形，它包围了引脚位置。布线长度估算为外接框周长的一半。![alt text](image-22.png)
**RMST** rectilinear minimum spanning tree
计算最小生成树
![alt text](image-23.png)
**RSMT** rectilinear Steiner minimum tree
需要增加 Steiner 点，复杂度较高，NP-hard 问题
![alt text](image-24.png)

**Maximum cut size**

> ???为什么要最大化

![alt text](image-25.png)
![alt text](image-26.png)

**Routing congestion**

![alt text](image-27.png)
要使所有的密度都小于 1
![alt text](image-28.png)
![alt text](image-29.png)

## 4.2 全局布局

### 4.2.1 最小割布局

重复划分区域直至最小
![alt text](image-30.png)
划分的方式有：交替割线方向和重复的切割线方向
![alt text](image-31.png)
![alt text](image-32.png)
这种方法并没有考虑到外部引脚的位置，实际上外部引脚也会影响布局
![alt text](image-33.png)
![alt text](image-34.png)

### 4.2.2 解析布局

已知线长公式为：
![alt text](image-35.png)
可以通过求偏导找到极值：
![alt text](image-36.png)
这里举例找 x 坐标
![alt text](image-37.png)
**力导向布局。**
通过类比力来建模
![alt text](image-38.png)
![alt text](image-39.png)
![alt text](image-40.png)
也有可能计算得到的位置已经有其他单元，此时可以采取不同策略：
放在计算的位置附近，或者比较交换这两个单元位置的增益，或者改变原单元的位置，下面是其中一种方法

```
1. foreach (cell c ∈ V)
2.   degree[c] = CONNECTION_DEGREE(c)  // 计算单元c的连接度（相邻线网数）
3. L = SORT(V, degree)                 // 按连接度降序排序单元列表
4. while (iteration_count < iteration_limit)
5.   end_ripple_move = false
6.   seed = NEXT_ELEMENT(L)            // 取列表L中下一个单元作为种子
7.   pos_type[seed] = VACANT            // 初始化种子位置类型为“空闲”
8.   while (end_ripple_move == false)
9.     curr_pos = ZFT_POSITION(seed)    // 计算种子的零力目标位置（ZFT）
10.    curr_pos_type = ZFT_POSITION_TYPE(seed) // 判断ZFT位置类型
11.    switch (curr_pos_type)
12.      case VACANT:                   // ZFT位置空闲
13.        pos[seed] = MOVE(seed, curr_pos) // 移动种子到ZFT位置
14.        pos_type[seed] = LOCKED      // 锁定种子位置
15.        end_ripple_move = true       // 结束当前涟漪移动
16.        abort_count = 0              // 重置中止计数器
17.        break
18.      case LOCKED:                   // ZFT位置被锁定（不可移动）
19.        pos[seed] = MOVE(seed, NEXT_FREE_POS()) // 将种子移至最近空闲位
20.        pos_type[seed] = LOCKED      // 锁定种子位置
21.        end_ripple_move = true       // 结束涟漪移动
22.        abort_count += 1             // 中止计数+1
23.        if (abort_count > abort_limit) // 若中止次数超限
24.          foreach (pos_type[c] == LOCKED)
25.            RESET(pos_type[c])       // 重置所有锁定单元的状态
26.          iteration_count += 1       // 迭代计数+1
27.        break
28.      case SAME_AS_PRESENT_LOCATION: // ZFT位置与当前位置相同
29.        pos[seed] = MOVE(seed, curr_pos) // 保持原位（虚拟移动）
30.        pos_type[seed] = LOCKED      // 锁定位置
31.        end_ripple_move = true
32.        abort_count = 0
33.        break
34.      case OCCUPIED:                 // ZFT位置被占用（未锁定）
35.        prev_cell = CELL(curr_pos)   // 获取占用该位置的单元prev_cell
36.        pos[seed] = MOVE(seed, curr_pos) // 移动种子到ZFT位置
37.        pos_type[seed] = LOCKED      // 锁定种子
38.        seed = prev_cell             // 将prev_cell设为新种子
39.        end_ripple_move = false      // 继续涟漪移动
40.        abort_count = 0
41.        break

```

# 第五章 全局布线

## 5.2

通道容量 表示 可用布线轨道或列的数量。对于单层布线，容量是通道高度 h 除以间距 dpitch，其中 dpitch 是相关（垂直或水平）方向中两条布线路径之间的最小距离（图 5.3 ）。对于多层布线，容量 是所有层容量的总和。
![alt text](image-41.png)
![alt text](image-42.png)

## 5.6 单网布线

**一种构建 RSMTs 的方法**
![alt text](image-43.png)

**Hanan 网格**
![alt text](image-44.png)
**启发式算法**

```
# 输入：引脚集合 P
# 输出：斯坦纳树 T(V, E)
def sequential_steiner_tree(P):
    # 初始化
    P_prime = P.copy()                 # 复制引脚集合
    T = {"V": set(), "E": set()}        # 初始化树结构（节点集V，边集E）

    # Step 1: 寻找最近引脚对
    pA, pB = find_closest_pair(P_prime)
    T["V"].update({pA, pB})             # 添加节点到树
    P_prime.remove(pA)
    P_prime.remove(pB)

    # Step 2: 处理仅有两个引脚的情况
    if not P_prime:
        add_L_shape(T, pA, pB)          # 直接添加L形路径
        return T

    # Step 3: 初始化最小包围盒(MBB)
    curr_MBB = calculate_mbb(pA, pB)    # 计算pA和pB的MBB

    # Step 4: 迭代扩展树结构
    while P_prime:
        # 4.1 寻找最近点对（MBB边界点 vs 剩余引脚）
        pMBB, pC = find_closest_pair_to_mbb(curr_MBB, P_prime)

        # 4.2 更新树节点
        T["V"].update({pMBB, pC})
        P_prime.remove(pC)

        # 4.3 添加L形路径
        if pMBB in P:                   # pMBB是原始引脚
            add_L_shape(T, pMBB, pC)
        else:                           # pMBB是斯坦纳点
            add_L_shape_through_point(T, pMBB, pC)

        # 4.4 更新最小包围盒
        curr_MBB = update_mbb(curr_MBB, pMBB, pC)

    return T
```

举例
![alt text](image-45.png)
![alt text](image-46.png)

**连接图**
![alt text](image-47.png)
![alt text](image-48.png)

## 5.7 全局网表布线

### 5.7.1 线形规划求解

![alt text](image-49.png)
![alt text](image-50.png)

**拆除重布**
![alt text](image-51.png)
可以修改代价函数引导布线绕开原本拥堵区域

# 第六章详细布线

OCT 布线
![alt text](image-52.png)
​​ 节省通道空间：​​ 部分线网不再挤在单元行之间的通道内，从而 ​​ 显著减少了通道所需的高度（轨道数）​​。
​​ 提高布局紧凑度：​​ 通道高度的降低直接导致芯片 ​​ 整体面积更小、布局更紧凑 ​​（对比左右两图的整体高度）。

## 6.2 水平和垂直约束图

在一个通道中，所有水平线段必须至少跨越其各自网线的最左和最右引脚。令 S(col) 表示通过列 col 的网线集合。换句话说，S(col) 包含所有要么 (1) 连接到列 col 中的引脚，要么 (2) 在 col 的左右两侧都有引脚连接的网线。由于水平段不能重叠，S(col) 中的每个网线都必须分配到列 col 中的不同轨道上。只需要描述整个通道的一小部分列。如果存在列 i 和 j 使得 S(i) 是 S(j) 的子集，那么 S(i) 可以忽略，因为它对布线解施加的约束比 S(j)更少。**_在图 6.6 中，每个 S(col) 都是至少一个 S(c), S(f), S(g) 或 S(i) 的子集。此外，最大 列 c, f, g 和 i 构成具有此属性的最小列集。_**
![alt text](image-53.png)
水平约束的图表示。如上我们分析 S ( c ) S(c)S(c),S ( f ) S(f)S(f),S ( g ) S(g)S(g),S ( i ) S(i)S(i)四个集合，以各网络为点，并把同一个集合中的网络两两相连即可。
![alt text](image-54.png)
**_？？？_**
垂直约束图不知道怎么得到
![alt text](image-55.png)

## 6.3 通道布线算法

**左边缘算法**
![alt text](image-56.png)
![alt text](image-57.png)

**dogleg 布线**

> 解决循环冲突问题

![alt text](image-58.png)
具体是切割网络解决
![alt text](image-59.png)
![alt text](image-60.png)
**Switchbox 布线**
![alt text](image-61.png)

> 没说明具体怎么做，只有以下例子

![alt text](image-62.png)
前面提过的方法都是基于两层布线的，但现在的工艺的金属层往往大于两层，这样可以使用较高的金属层，绕到单元上面进行布线。由于功能单元并不会在较高金属层造成障碍，所以在这些金属层进行布线可以跨单元模块进行布线，有更高的自由度。由于能借助高层金属层进行布线，功能单元也可以放得更加紧凑，不必依赖单元间的通道进行布线，这样能进一步减短线长，减小面积和提升可靠度。
![alt text](image-63.png)
OTC 设计可以和通道并存，如在 FPGA 中，为了压缩层数，很多厂家会倾向于把线都布在通道里，但有的部件，比如 乘法器, 数字信号处理模块(digital signal processing ，DSP),存储,会使用高层金属层进行 OTC 布线。

# 第七章 Specialized Routing

## 7.1 区域布线

![alt text](image-64.png)
欧几里得路径的数量
![alt text](image-65.png)

## 7.2 区域布线的线网顺序

1.  规则 1：对于两个网络 i 和 j，如果长宽比(i) > 长宽比(j)，则 i 在 j 之前布线.
    ![alt text](image-66.png)
2.  规则 2：对于两个网络 i 和 j，如果 i 的引脚包含在 MBB(j)，则 i 在 j 之前布线。
    ![alt text](image-67.png)
3.  规则 3：设 Π(net)为 net 在 MBB(net)内的引脚数量。对于两个网络 i 和 j，如果 Π(i) < Π(j)，则 i 在 j 之前进行布线。如果相等，则优先布边界上引脚数量少的。
    ![alt text](image-68.png)

## 7.3 非曼哈顿布线

![alt text](image-71.png)
**八折线 Steiner 树**

八折线 Steiner 最小树 (OSMT) 通过允许沿八个方向延伸的段来推广 Steiner 树。

```
Octilinear Steiner Tree Algorithm [7.9]
Input: set of all pins P and their coordinates
Output: heuristic octilinear minimum Steiner tree OST
1. OST = Ø
2. T = set of all three-pin nets of P found by Delaunay triangulation
3. sortedT = SORT(T,minimum octilinear distance)
4. for (i = 1 to |sortedT|)
5. subT = ROUTE(sortedT[i]) // route minimum tree over subT
6. ADD(OST,subT) // add route to existing tree
7. IMPROVE(OST,subT) // locally improve OST based on subT
```

![alt text](image-69.png)
这些成本是预先计算好的。 在实际算法中，这需要一个子程序来找到任意三个点之间的最小八叉 Steiner 树及其成本。当尝试合并 T 8,9,12 时，发现它会与已经存在的 T
7,8,9 共享 P8 和 P9。原本 T7,8,9​ 可能已经引入了一个 Steiner 点，例如 S7,8,9。如果 T8,9,12 也引入了一个 Steiner 点 S8,9,12​，并且这两个 Steiner 点与 P8,P9
的连接方式不兼容，就可能形成一个“循环”或非最小的连接方式。图片最右下方的两个小图展示了这种冲突和解决方式。
**迷宫算法**
![alt text](image-70.png)

## 7.5 时钟树综合

### 7.5.1 构建全局零偏差的树

**H 树**
![alt text](image-72.png)

使用均值中位法构建(MMM)

![alt text](image-73.png)  
![alt text](image-74.png)

递归几何法(RGM)

![alt text](image-75.png)  
![alt text](image-76.png)

![alt text](image-77.png)

**延迟合并嵌入 (DME)**
它的核心在于延迟（deferring）决定时钟树子树的合并点（taping points）的位置。这意味着在算法的早期阶段，并不会立即为时钟树的中间节点确定一个固定的物理位置。
现有算法（如 MMM 和 RGM）的一个根本性弱点是它们在时钟树构建的早期阶段就决定了内部节点的物理位置。这些决策（例如，确定几何中心点或一个抽头点）是在没有充分智能地考虑全局最优性的情况下做出的。
在曼哈顿距离几何中，对于连接两个点 S1 和 S2 的中间点，存在无限多个满足条件的中间点。这些中间点形成了一个倾斜的线段或曼哈顿弧。这个曼哈顿弧上的每一个点都可以提供相同的最小线长和精确的零偏斜。
![alt text](image-78.png)
正是因为曼哈顿几何中这种“无限多”的选择性，DME 算法能够尽可能长时间地延迟内部节点嵌入点的选择
![alt text](image-79.png)

**DME**
DME 算法分为两个主要阶段：

1. 自底向上阶段（Bottom-Up Phase）： “构建线段树算法”（Build Tree of Segments Algorithm），此阶段计算出时钟树中每个节点的“合并线段”（merging segment），表示这些节点所有可能的零偏斜位置范围。
   ![alt text](image-80.png)
   ![alt text](image-81.png)
2. 自顶向下阶段（Top-Down Phase）： “查找精确位置算法”（Find Exact Locations Algorithm），此阶段在第一阶段计算出的线段中，为每个内部节点选择一个精确的物理位置。
   ![alt text](image-82.png)
   ![alt text](image-83.png)

[商业工具（Innovus）Design Flow](https://vlsitalks.com/physical-design/cts/)

# 第八章 时序约束

![alt text](image-84.png)

## 8.2 时序分析

### 8.2.1 静态时序分析

**AAT 计算**
![alt text](image-85.png)
![alt text](image-86.png)
**RAT 计算**
AAT 是根据从 上游 输入和触发器输出路径确定的，RAT 是从多个路径到 下游 输出和触发器输入确定的。
![alt text](image-87.png)

![alt text](image-88.png)

### 8.2.2 时序预估

零弛豫分析（ZSA）等时序预算算法的确会利用路径上的正 Slack。如果一条路径有很多正 Slack，ZSA 就会“识别”出这些富余时间，并将它们“转化”为这条路径上各个门和线的额外延迟预算。
晚期模式分析（Late-Mode Analysis）。在时序分析中，晚期模式关注的是信号不能到达得太晚，主要用于检查建立时间（Setup Time）违例。
![alt text](image-89.png)
将时间均匀分配到关键路径上  
ADD_TO_FRONT 和 ADD_TO_BACK 是查找关键路径的算法
![alt text](image-90.png)
![alt text](image-91.png)
解决保持时间（Hold Time）问题。早期模式关注信号不能到达得太早。如果信号太早到达，可能会在当前时钟沿到来时，数据还没有被上一个时钟周期捕获，就被新的数据覆盖了，导致保持时间违例。
![alt text](image-92.png)

## 8.3 时序驱动布局

### 8.3.1 基于网络

传统的布局器优化总布线长度和可布线性。为了考虑时序，布局器可以最小化总加权布线长度，其中每个网络被分配一个网络权重。通常，网络权重越高，该网络被认为越时序关键。在实践中，网络权重要么静态分配，要么动态分配，以改善时序。
时序分析后重新分配网络权重
![alt text](image-93.png)
![alt text](image-94.png)
还要考虑其他参数
![alt text](image-95.png)

### 8.3.2 STA+线性规划布局

线性规划（ LP ）最小化松弛函数（如 TNS ），并满足两种主要类型的约束：(1) 物理，它定义了单元的位置，以及 (2) 时序，它定义了松弛要求。其他约束，如电气约束，也可能被包含在内。
**约束**
物理约束
![alt text](image-96.png)
时序约束
![alt text](image-98.png)
![alt text](image-99.png)
**目标函数**
![alt text](image-97.png)

## 8.4 基于时序的布线

需要平衡总线长和最长路径
![alt text](image-100.png)
平衡算法，参数 İ 为自定义阈值
![alt text](image-101.png)

## 8.5 物理综合

优化有两个方面 —— 时序预算 和 时序校正。在时序预算阶段，目标时序被分配到时序路径上的弧上，以在布局和布线阶段以及时序校正阶段促进时序收敛。在时序校正阶段，通过改变门的大小、插入缓冲器以及网表重构等操作修改网表，以满足时序约束。
实践中，会识别出两个连续元素之间最小时序余量节点构成的关键路径，并对时序进行优化以改善时序余量，而不改变逻辑功能。

相同门的不同实现，门的大小和延时不同
![alt text](image-102.png)

复制门使扇出减少
![alt text](image-103.png)

输入信号可能不是同时到达，重新设计扇入树平衡时序
![alt text](image-104.png)

根据输入信号的不同延迟交换引脚顺序
![alt text](image-105.png)

## 8.6 设计流程

![alt text](image-106.png)
