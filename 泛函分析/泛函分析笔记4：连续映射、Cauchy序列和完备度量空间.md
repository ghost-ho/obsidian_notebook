---
tags:
  - 泛函分析
---
设$(X,d_X)$和$(Y,d_Y)$是两个度量空间，且$f:X\to Y$是一个映射，连续性其实可以用$\varepsilon$-$\delta$语言来定义。
任取$\varepsilon>0$，存在$\delta>0$，如果对满足$d_X(x,y)<\delta$的任意一个$y$都有$d_Y(f(x),f(y))<\varepsilon$，则称$f$在$x$处连续。
## 连续性的等价刻画
在[[泛函分析笔记1：度量空间#^46fb2f]]这里我们定义了序列的收敛。
于是现在可以给出映射连续性的一个基于序列收敛性的等价刻画：$f$在$x$处连续的充分必要条件是对每一个收敛到$x$的序列$y_n$，都有$f(y_n)\to f(x)$。
## 必要性
假设$f$在$x$处连续，则对任意的$\varepsilon>0$，存在$\delta>0$，对满足$d_X(x,y)<\delta$的每一个点$y$都有$d_Y(f(x),f(y))<\varepsilon$。
任取一个收敛到$x$的序列$\{y_n\}$，即对任意的$\eta>0$，存在$N>0$，当$n>N$时$d_X(y_n,x)<\eta$。
所以对$\eta=\delta$也存在这样的$N$使得$n>N$后$d_X(y_n,x)<\delta$，进而满足$d_Y(f(x),f(y_n))<\varepsilon$，这就意味着$f(y_n)\to f(x)$，
因此当$f$连续时，对收敛到$x$的任意序列$y_n$都有$f(y_n)\to f(x)$。
## 充分性
假设$y_n$是收敛到$x$的任意一个序列且$f(y_n)\to f(x)$。即对任意的$\varepsilon>0$，都存在正整数$N$，当$n>N$时总是有$d_X(y_n,x)<\varepsilon$。
且对任意的$\varepsilon>0$，存在正整数$N$，只要$n>N$，就有$d_Y(f(x),f(y_n))<\varepsilon$。
使用反证法，假设存在$\varepsilon_0>0$，对任意的$\delta>0$，存在$y$满足$d_X(x,y)<\delta$但是$$d_Y(f(x),f(y))\geq\varepsilon_0$$
既然对任意的$\delta>0$都有$y$满足$d_X(x,y)<\delta$，那么取$\delta_n=1/n$，对每一个$\delta_n$都存在$y_n'$使得$d_X(x,y_n')<\delta_n\to0$
从而对任意的$\eta>0$，存在正整数$N'$，使得$n>N'$时有$d_X(x,y_n')<\eta$，即$y_n'\to x$。
于是应该对任意的$\varepsilon>0$都存在正整数$N$使得$d_Y(f(x),f(y_n'))<\varepsilon$，但这和$d_Y(f(x),f(y_n'))\geq\varepsilon_0$矛盾。所以假设出错，必须有$f$在$x$处连续。
# Cauchy序列和完备度量空间
设$\{x_n\}$是度量空间$X$中的一个序列，如果对任意的$\varepsilon>0$，都存在正整数$N$，对任意一对$n,m>N$都有$d_X(x_n,x_m)<\varepsilon$，则称$\{x_n\}$是一个**Cauchy序列**。
如果度量空间$X$中的所有Cauchy序列都收敛，那么就称$X$是完备的。在数学分析中实数轴在绝对值度量下是完备的，而有理数集在绝对值度量下不完备。完备性是一个很重要的概念。
## Cauchy序列的基本性质
首先是最基本的性质：如果序列$x_n$收敛，那么$x_n$必为Cauchy序列。
假设$x_n\to x(n\to\infty)$，于是对任意的$\varepsilon>0$，存在正整数$N$，当$n>N$时$$d(x_n,x)<\frac{\varepsilon}{2}$$
那么对于$m>N$也有$$d(x,x_m)<\frac{\varepsilon}{2}$$
于是$$d(x_n,x_m)\leq d(x_n,x)+d(x,x_m)<\frac{\varepsilon}{2}+\frac{\varepsilon}{2}=\varepsilon$$
从而$x_n$是Cauchy序列。
第二条性质说的是度量空间中的**Cauchy收敛准则**的另一半，由于在数分中证明这个方向用到了**Bolzano-Weierstrass定理**，所以在阐述定理的时候加上了序列拥有收敛子列这个条件。
因为$x_n$是Cauchy序列，因此对任意的$\varepsilon>0$，存在$N$，当$m,n>N$时有$$d(x_n,x_m)<\frac{\varepsilon}{2}$$
由于$x_n$存在收敛子列$x_{n_k}$，故存在一个点$x$，存在$K$使得当$n_k>K$时$$d(x_{n_k},x)<\varepsilon$$
子列的足标是严格单调递增的，只要取$K=N+1$，就能保证每一个$n_k>K>N$，从而两个不等式同时成立，将$x_m$换成$x_{n_k}$，就有$$d(x_n,x_{n_k})<\frac{\varepsilon}{2}$$
令$k\to\infty$得到$$\lim_{k\to\infty}d(x_n,x_{n_k})=d(x_n,x)\leq\frac{\varepsilon}{2}<\varepsilon$$
从而$x_n\to x$。
下面一条性质说的是Cauchy序列必有界，首先设$x_n$是Cauchy序列，从而对任意的$\varepsilon>0$，存在$N$，当$m,n>N$时有$d(x_n,x_m)<\varepsilon$，$n\leq N$时只有有限项，对于$x_1$来说，记
$$R=\max_{i=2,3,...,N}d(x_1,x_i)$$
于是$B(x_1,R+1)$就可以覆盖前面所有项。现在来考虑序列的尾部，Cauchy条件很强，我们取$n=N+1$，于是对任意的$m>N$都有$$d(x_{N+1},x_m)<\varepsilon$$
从而$x_m\in B(x_{N+1},\varepsilon)$，