---
tags:
  - 微积分
---

> [!NOTE] 问题1
> 证明$\sin n$的极限不存在。

用Cauchy收敛准则，我的最终目标是估计$|\sin n-\sin m|$的一个正下界。用和差化积公式有
$$|\sin n-\sin m|=2\left|\cos\frac{n+m}{2}\sin\frac{n-m}{2}\right|\leq2\left|\cos\frac{n-m}{2}\right|$$
现在得到了一个负下界，所以下一步的目标是把下界改进到0