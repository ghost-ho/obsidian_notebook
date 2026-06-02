---
tags:
  - 微积分
  - 分段估计
---

> [!NOTE] Toeplitz定理
> 设$t_{nk}$满足如下两个性质：
> - 所有的$t_{nk}$都是非负实数
> - $$\lim_{n\to\infty}\sum_{k=1}^{n}t_{nk}=1$$
> - $$\lim_{n\to\infty}t_{nk}=0$$
> 则对任意的收敛数列$a_n$，有$$\lim_{n\to\infty}\sum_{k=1}^{n}t_{nk}a_k=\lim_{n\to\infty}a_n$$

^6c8cfd

我们先从直观上理解一下这个定理，给定一个无穷大的矩阵：
$$\mathbf{T}=
\begin{pmatrix}
t_{11}&t_{12}&...&t_{1n}&...\\
t_{21}&t_{22}&...&t_{2n}&...\\
...&...&...&...&...
\end{pmatrix}$$
和一个无限维列向量$$\mathbf{a}=\begin{pmatrix}a_1\\a_2\\...\\a_n\\...\end{pmatrix}$$
则变换后的无穷维列向量就是
$$\mathbf{Ta}=
\begin{pmatrix}\sum_{k=1}^{\infty}t_{1k}a_k\\\sum_{k=1}^{\infty}t_{2k}a_k\\...\\\sum_{k=1}^{\infty}t_{nk}a_k\\...\end{pmatrix}$$
我们取$a_{\infty}$为"最后一个分量"，则有$a_{\infty}=a$，类似的，变换后的最后一个分量$(\mathbf{Ta})_{\infty}=a$。
也就是说这个无穷维的变换矩阵保持序列极限不变，当然这些文字只是直观理解，即使是在通俗意义下也毫无数学严谨性，因为我们根本没有定义为无限维矩阵和向量之间的运算。
## 证明过程
设$a_n\to a(n\to\infty)$，则对任意的$\varepsilon>0$，能找出正整数$N$使得$n>N$时$$|a_n-a|<\varepsilon/4$$
然后我们要估计的求和是$$\left|\sum_{k=1}^{n}t_{nk}a_k-a\right|$$
首先可以改写成如下的形式：$$\left|\sum_{k=1}^{n}t_{nk}a_k-a\right|=\left|\sum_{k=1}^{n}t_{nk}(a_k-a)+a\left(\sum_{k=1}^{n}t_{nk}-1\right)\right|$$
利用三角不等式得到$$\left|\sum_{k=1}^{n}t_{nk}a_k-a\right|\leq\left|\sum_{k=1}^{n}t_{nk}(a_k-a)\right|+|a|\left|\sum_{k=1}^{n}t_{nk}-1\right|$$
根据条件2，存在$N'>0$，当$n>N'$时可以把第二项控制到$\varepsilon/2$之下，下面估计头部。
在$N$处把头部分成两段：$$\begin{align*}
\left|\sum_{k=1}^{n}t_{nk}(a_k-a)\right|=\left|\sum_{k=1}^{N}t_{nk}(a_k-a)+\sum_{k=N+1}^{n}t_{nk}(a_k-a)\right|\\
\leq\left|\sum_{k=1}^{N}t_{nk}(a_k-a)\right|+\left|\sum_{k=N+1}^{n}t_{nk}(a_k-a)\right|\\
\leq\sum_{k=1}^{N}|t_{nk}||a_k-a|+\sum_{k=N+1}^{n}|t_{nk}||a_k-a|
\end{align*}$$

因为对每一个$k$都有$t_{nk}\to0(n\to\infty)$，于是有$$|t_{nk}||a_k-a|<\varepsilon|t_{nk}|\to0$$
而**有限多个无穷小的和还是无穷小**，所以$$\sum_{k=1}^{N}|t_{nk}||a_k-a|\to0$$
然后估计尾部，有$$\sum_{k=N+1}^{n}|t_{nk}||a_k-a|<\frac{\varepsilon}{4}\sum_{k=N+1}^{n}|t_{nk}|\leq\frac{\varepsilon}{4}\sum_{k=1}^{n}|t_{nk}|$$
根据条件中的第二条可知，存在$N''>0$，当$n>N''$就有$$\sum_{k=1}^{n}|t_{nk}|<2$$
于是$$\sum_{k=N+1}^{n}|t_{nk}||a_k-a|<\frac{\varepsilon}{2}$$
从而证明完毕。