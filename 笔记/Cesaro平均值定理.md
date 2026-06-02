---
tags:
  - 微积分
  - 分段估计
---

> [!NOTE] Cesaro平均值定理
> 设$a_n\to a(n\to\infty)$，则极限
> $$\lim_{n\to\infty}\frac{a_1+a_2+...+a_n}{n}=a$$

证明就是使用分段估计。
从$a_n\to a$可知对任意的$\varepsilon>0$，都存在正整数$N_1$使得当$n>N_1$时$$|a_n-a|<C_1\varepsilon$$
我们将$a_1+a_2+...+a_n$分解为头部和尾部两段，但在此之前可由三角不等式得到
$$\frac{1}{n}\left|\sum_{i=1}^{n}(a_i-a)\right|\leq\frac{1}{n}\sum_{i=1}^{n}|a_i-a|$$
考虑到前面$N_1$项不一定能被$\varepsilon$控制住，那我们就以$N_1$为分段点，把求和分成两段：
$$\frac{1}{n}\sum_{i=1}^{n}|a_i-a|=\frac{1}{n}\sum_{i=1}^{N_1}|a_i-a|+\frac{1}{n}\sum_{i=N_1+1}^{n}|a_i-a|$$
先估计头部，当$\varepsilon$给定后，头部只有有限多项，因此第一项实际上是$c/n$的形式（其中$c$是一个正实数），于是对任意的$\varepsilon>0$，存在常数$N_2$使得第一项可以被控制到$C_2\varepsilon$的水平；
因为这里有尾部项，所以其实隐含了$n>N_1$，于是存在另一个正整数$N=\max\{N_1,N_2\}$使得当$n>N$时有$$|a_n-a|<C_1\varepsilon$$
从而尾部可以估计到$$\frac{1}{n}\sum_{i=N_1+1}^{n}|a_i-a|\leq\frac{(n-N_1)C_1\varepsilon}{n}<C_1\varepsilon$$
两项合并起来得到$$\frac{1}{n}\sum_{i=1}^{n}|a_i-a|<(C_1+C_2)\varepsilon$$
总可以选取合适的$N_1,N_2$使得$C_1=C_2=1/2$，从而得到$$\left|\frac{1}{n}\sum_{i=1}^{n}(a_i-a)\right|<\varepsilon$$