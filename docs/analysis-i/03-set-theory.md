# 《分析 I》第 3 章：集合论

## 1. 学习目标

- 熟练使用集合、子集、并、交、补和笛卡尔积。
- 理解函数、像、原像、单射、满射、双射和复合。
- 理解等价关系与等价类，为构造整数、有理数和实数做准备。
- 初步用双射比较集合的基数。

## 2. 集合与逻辑

集合由元素组成，$x\in A$ 表示 $x$ 是 $A$ 的元素。子集关系定义为

$$
A\subseteq B\iff(\forall x,\ x\in A\Rightarrow x\in B).
$$

因此

$$
A=B\iff A\subseteq B\quad\text{且}\quad B\subseteq A.
$$

空集是任何集合的子集，因为“若 $x\in\varnothing$，则 $x\in A$”的前提永远为假，条件命题因此为真。

### 集合运算

$$
A\cup B=\{x:x\in A\text{ 或 }x\in B\},
$$

$$
A\cap B=\{x:x\in A\text{ 且 }x\in B\},
$$

$$
A\setminus B=\{x:x\in A\text{ 且 }x\notin B\}.
$$

德摩根律指出，在给定全集 $X$ 中：

$$
X\setminus(A\cup B)=(X\setminus A)\cap(X\setminus B),
$$

$$
X\setminus(A\cap B)=(X\setminus A)\cup(X\setminus B).
$$

证明时直接翻译“并非（属于 $A$ 或属于 $B$）”等逻辑命题即可。

## 3. 集合族与任意并交

若 $\{A_i:i\in I\}$ 是一族集合，则

$$
\bigcup_{i\in I}A_i
=\{x:\exists i\in I,\ x\in A_i\},
$$

$$
\bigcap_{i\in I}A_i
=\{x:\forall i\in I,\ x\in A_i\}.
$$

这里 $I$ 不一定有限，也不一定可数。开集、闭集和可测集的区别，很大程度上就是它们对不同并交运算的封闭程度不同。

## 4. 函数

函数 $f:A\to B$ 包含定义域 $A$、陪域 $B$ 和对应规则。每个 $x\in A$ 必须有唯一的 $f(x)\in B$。

- **单射**：$f(x_1)=f(x_2)\Rightarrow x_1=x_2$；
- **满射**：$\forall y\in B,\ \exists x\in A,\ f(x)=y$；
- **双射**：同时是单射和满射。

函数是否满射依赖陪域。例如 $f:\mathbb R\to\mathbb R$，$f(x)=x^2$ 不满射；若把陪域改为 $[0,\infty)$，则满射。

### 复合

若 $f:A\to B$、$g:B\to C$，则

$$
g\circ f:A\to C,\qquad(g\circ f)(x)=g(f(x)).
$$

复合满足结合律，但通常不满足交换律。

若 $g\circ f$ 为单射，则 $f$ 必为单射；若 $g\circ f$ 为满射，则 $g$ 必为满射。反方向关于 $g$ 或 $f$ 的结论一般不成立。

## 5. 像与原像

若 $E\subseteq A$、$F\subseteq B$，定义

$$
f(E)=\{f(x):x\in E\},
$$

$$
f^{-1}(F)=\{x\in A:f(x)\in F\}.
$$

原像符号 $f^{-1}(F)$ 不要求反函数存在。

原像保持良好的运算性质：

$$
f^{-1}(F_1\cup F_2)=f^{-1}(F_1)\cup f^{-1}(F_2),
$$

$$
f^{-1}(F_1\cap F_2)=f^{-1}(F_1)\cap f^{-1}(F_2),
$$

$$
f^{-1}(B\setminus F)=A\setminus f^{-1}(F).
$$

这些恒等式解释了为什么“开集的原像是开集”特别适合作为连续性的抽象定义。

对于像，一般有

$$
f(E_1\cup E_2)=f(E_1)\cup f(E_2),
$$

但

$$
f(E_1\cap E_2)\subseteq f(E_1)\cap f(E_2)
$$

可能严格。例如 $f(x)=x^2$，取 $E_1=\{-1\}$、$E_2=\{1\}$，左边为空集，右边为 $\{1\}$。

## 6. 笛卡尔积与关系

$$
A\times B=\{(a,b):a\in A,\ b\in B\}.
$$

有序对满足 $(a,b)=(c,d)\iff a=c$ 且 $b=d$。

从 $A$ 到 $B$ 的关系可视为 $A\times B$ 的子集。等价关系 $R\subseteq A\times A$ 满足：

1. 自反性：$xRx$；
2. 对称性：$xRy\Rightarrow yRx$；
3. 传递性：$xRy$ 且 $yRz\Rightarrow xRz$。

等价类为

$$
[x]=\{y\in A:xRy\}.
$$

不同等价类互不相交，所有等价类的并为 $A$，因此它们构成 $A$ 的划分。

### 例：模 $n$ 同余

在整数上定义 $a\sim b\iff n\mid(a-b)$。可以验证它是等价关系，其等价类就是模 $n$ 的剩余类。

## 7. 基数

若 $A,B$ 之间存在双射，就说它们等势，记作 $|A|=|B|$。

这一定义同时适用于有限和无限集合。无限集合可以与真子集等势，例如

$$
f:\mathbb N\to\{2,4,6,\ldots\},\qquad f(n)=2n
$$

是双射。因此“整体大于部分”不能直接用于无限集合的基数。

## 8. 常见误区

- 混淆元素与集合：$a\in A$ 和 $\{a\}\subseteq A$ 才是相应关系。
- 看到 $f^{-1}$ 就假定反函数存在。
- 忘记满射依赖陪域。
- 认为无限集合不能与其真子集等势。
- 构造等价类上的运算时，忘记检查结果是否依赖代表元。

## 9. 自测题

1. 证明 $A\cap(B\cup C)=(A\cap B)\cup(A\cap C)$。
2. 若 $g\circ f$ 是单射，证明 $f$ 是单射；举例说明 $g$ 不一定是单射。
3. 证明原像与交集运算交换。
4. 在 $\mathbb Z$ 上定义 $a\sim b\iff a^2=b^2$。判断它是否为等价关系，并描述等价类。

### 参考思路

1. 双向包含，并把“且、或”分配到逻辑命题上。
2. 若 $f(x)=f(y)$，作用 $g$ 后用复合单射；反例可让 $g$ 在 $f$ 的像之外不单射。
3. $x$ 属于两边都等价于 $f(x)\in F_1$ 且 $f(x)\in F_2$。
4. 由 $a^2=b^2\iff |a|=|b|$ 验证三条性质；等价类为 $\{a,-a\}$。
