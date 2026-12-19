> 核心逻辑：
> 常微分方程初值问题的适定性 → 基本离散方法及误差 → 线性多步法的生成多项式 → 相容性
> 零稳定性与收敛性 → 绝对稳定性及刚性问题。
>
> #数值分析 #ODE #LMM #稳定性

**※【定义】** 12.2 常微分方程组(ordinary differential equation system, ODE system)
$\mathbf u'(t)=\mathbf f(\mathbf u(t),t)$ (12.1)
其中 $t$ 为时间，$\mathbf u\in\mathbb R^N$ 为状态变量，$\mathbf f:\mathbb R^N\times(0,+\infty)\to\mathbb R^N$。
当 $N=1$ 时为标量常微分方程。

**※【定义】** 12.3 方程组的分类
- 线性：$\mathbf f(\mathbf u,t)=A(t)\mathbf u+\boldsymbol\beta(t)$；否则为非线性。
- 齐次：线性且 $\boldsymbol\beta(t)=\mathbf 0$。
- 自治(autonomous)：$\mathbf f$ 不显含 $t$；否则为非自治。
- 常系数(constant-coefficient)：线性系统的矩阵 $A$ 不随时间变化。

**※【定义】** 12.4 相空间(phase space)：系统所有可能状态构成的空间。

**※【定义】** 12.6 初值问题(initial value problem, IVP)
给定 $T>0$、$\mathbf u_0\in\mathbb R^N$ 和右端函数 $\mathbf f$，求 $\mathbf u\in C^1([0,T];\mathbb R^N)$ 满足
$\begin{cases}\mathbf u'=\mathbf f(\mathbf u,t),&t\in[0,T],\\\mathbf u(0)=\mathbf u_0.\end{cases}$ (12.3)

## §12.1 数学基础

### §12.1.1 解的存在唯一性

**※【定义】** 12.8 Lipschitz 连续性(Lipschitz continuity)
在区域 $\mathcal D=\{(\mathbf u,t):\|\mathbf u-\mathbf u_0\|\le a,\ t\in[0,T]\}$ (12.4)
若存在 $L\ge0$，使得同一时刻的任意两点 $(\mathbf u,t),(\mathbf v,t)\in\mathcal D$ 满足 $\|\mathbf f(\mathbf u,t)-\mathbf f(\mathbf v,t)\|\le L\|\mathbf u-\mathbf v\|$ (12.5)
则称 $\mathbf f$ 关于第一变量 Lipschitz 连续，$L$ 为 Lipschitz 常数。

**※【例题】** 12.9 若 $\mathbf f(\mathbf u,t)=\mathbf f(t)$，可取 $L=0$。

**※【例题】** 12.10 若 $\mathbf f$ 关于 $\mathbf u$ 不连续，则不可能关于 $\mathbf u$ Lipschitz 连续。

**※【定理】** 12.11 常微分方程基本定理(fundamental theorem of ODEs)
若 $\mathbf f$ 在 (12.4) 上关于 $t$ 连续、关于 $\mathbf u$ 一致 Lipschitz 连续，
则初值问题至少在 $[0,T^*]$ 上存在唯一解，其中
$T^*=\min\{T,a/S\}$，$S=\max_{(\mathbf u,t)\in\mathcal D}\|\mathbf f(\mathbf u,t)\|$。
当 $S=0$ 时取 $T^*=T$。

**证明**
取 $K>L$，在连续函数空间中定义闭集
$M=\{\mathbf u\in C([0,T^*];\mathbb R^N):\mathbf u(0)=\mathbf u_0,\ \sup_t\|\mathbf u(t)-\mathbf u_0\|\le a\}$，
并赋予距离 $d(\mathbf u,\mathbf v)=\sup_{0\le t\le T^*}e^{-Kt}\|\mathbf u(t)-\mathbf v(t)\|$。
该距离等价于一致范数，因此 $M$ 完备。
构造积分算子 $\Phi(\mathbf u)(t)=\mathbf u_0+\int_0^t\mathbf f(\mathbf u(s),s)\,ds$ (12.6)
由 $\|\Phi(\mathbf u)(t)-\mathbf u_0\|\le St\le a$，知 $\Phi:M\to M$。
利用 Lipschitz 条件，$d(\Phi\mathbf u,\Phi\mathbf v)\le Ld(\mathbf u,\mathbf v)\sup_t e^{-Kt}\int_0^t e^{Ks}\,ds\le\frac LK d(\mathbf u,\mathbf v)$。
由于 $L/K<1$，Banach 压缩映射定理保证唯一不动点。对积分方程求导即得初值问题的唯一解。

**※【例题】** 12.12 Lipschitz 条件并非存在解的必要条件
$u'=\sqrt u$，$u(0)=0$。由于 $f'(u)=1/(2\sqrt u)\to+\infty$，在零点附近不满足 Lipschitz 条件。然而 $u(t)\equiv0$ 和 $u(t)=t^2/4$ 均为解，所以解存在但不唯一。

### §12.1.2 适定性

**※【定义】** 12.15 适定性(well-posedness)
初值问题适定是指其在 $[0,T]$ 上存在唯一解，并且解对初值、右端项的扰动连续依赖。考虑 $\mathbf v'=\mathbf f(\mathbf v,t)+\boldsymbol\delta(t)$，$\mathbf v(0)=\mathbf u_0+\boldsymbol\epsilon_0$ (12.7)

若存在 $\hat\epsilon>0$，对任意 $0<\epsilon<\hat\epsilon$，当 $\|\boldsymbol\epsilon_0\|<\epsilon$、$\sup_t\|\boldsymbol\delta(t)\|<\epsilon$ 时，扰动问题也存在唯一解，且 $\sup_{0\le t\le T}\|\mathbf u(t)-\mathbf v(t)\|\le C\epsilon$，
其中 $C$ 与初值、右端函数、区间有关，但与 $\epsilon$ 无关。

**※【定理】** 12.16 若 $\mathbf f$ 在 $\mathbb R^N\times[0,T]$ 上关于 $t$ 连续、关于 $\mathbf u$ 全局一致 Lipschitz 连续，则初值问题适定（扰动项连续）。

**证明**
全局 Lipschitz 条件保证有限区间上的存在唯一性。将两个初值问题的积分形式相减，记 $q(t)=\|\mathbf v(t)-\mathbf w(t)\|$，有 $q(t)\le(1+t)\epsilon+L\int_0^t q(s)\,ds$。
构造 $h(t)=e^{-Lt}\int_0^t Lq(s)\,ds$，则 $h(0)=0$，且
$h'(t)=Le^{-Lt}(q(t)-\int_0^t Lq(s)\,ds)\le Le^{-Lt}(1+t)\epsilon$。
积分后代回，
$q(t)\le(1+t)\epsilon+\int_0^t Le^{L(t-s)}(1+s)\epsilon\,ds=\epsilon+\epsilon(1+1/L)(e^{Lt}-1)$。
取 $C=1+(1+1/L)(e^{LT}-1)$ 即可；$L=0$ 时直接取 $C=1+T$。

### §12.1.3 常系数线性初值问题

**※【定理】** 12.18 Duhamel 原理(Duhamel's principle)

对于常矩阵 $A$，连续函数 $\mathbf g(t)$，$\mathbf u'=A\mathbf u+\mathbf g(t)$ (12.8)
在初值 $\mathbf u(0)=\mathbf u_0$ 下，其解为 $\mathbf u(t)=e^{tA}\mathbf u_0+\int_0^t e^{(t-\tau)A}\mathbf g(\tau)\,d\tau$ (12.9)

**※【例题】** 12.19 高阶线性方程降阶

$v^{(m)}-\sum_{j=1}^m c_jv^{(m-j)}=\phi(t)$ (12.10)
令 $u_j=v^{(j-1)}$、$\mathbf u=(u_1,\ldots,u_m)^\top$，得 $\mathbf u'=A\mathbf u+\mathbf g(t)$ (12.11)
其中 $\mathbf g=(0,\ldots,0,\phi)^\top$，

$A=\begin{pmatrix}0&1&&0\\&\ddots&\ddots&\\0&&0&1\\c_m&c_{m-1}&\cdots&c_1\end{pmatrix}$。

若 $A=X^{-1}\Lambda X$ 可对角化，则令 $\mathbf v=X\mathbf u$，得到 $\mathbf v'=\Lambda\mathbf v+X\mathbf g$，可逐个求解标量方程，再乘以 $X^{-1}$ 恢复原解。

**※【例题】** 12.20 不可对角化的系统

$\begin{pmatrix}u'\\v'\end{pmatrix}=\begin{pmatrix}\lambda&1\\0&\lambda\end{pmatrix}\begin{pmatrix}u\\v\end{pmatrix}$ (12.12)

先求得 $v(t)=v(0)e^{\lambda t}$。设 $u=(E+Ft)e^{\lambda t}$，代入得 $E=u(0)$、$F=v(0)$，因此 $u(t)=u(0)e^{\lambda t}+tv(t)$。

## §12.2 基本数值方法

设均匀时间步长为 $k>0$，$t_n=nk$，$N_T=T/k$ 为整数，$\mathbf U^n\approx\mathbf u(t_n)$，$\mathbf U^0=\mathbf u_0$。

**※【定义】** 12.21 前向 Euler 法(forward Euler method)
$\mathbf U^{n+1}=\mathbf U^n+k\mathbf f(\mathbf U^n,t_n)$ (12.13)
用前向差分近似 $\mathbf u'(t_n)$，新时刻的值可直接计算，属于显式方法。

**※【定义】** 12.22 后向 Euler 法(backward Euler method)
$\mathbf U^{n+1}=\mathbf U^n+k\mathbf f(\mathbf U^{n+1},t_{n+1})$ (12.14)
在新时刻使用后向差分，需要求解关于 $\mathbf U^{n+1}$ 的方程，属于隐式方法。

**※【定义】** 12.23 梯形法(trapezoidal method)
$\mathbf U^{n+1}=\mathbf U^n+\frac k2[\mathbf f(\mathbf U^n,t_n)+\mathbf f(\mathbf U^{n+1},t_{n+1})]$ (12.15)

**※【定义】** 12.24 中点法或蛙跳法(midpoint method, leapfrog method)
$\mathbf U^{n+1}=\mathbf U^{n-1}+2k\mathbf f(\mathbf U^n,t_n)$ (12.16)

该方法为显式两步法，需要两个起始值。

**※【例题】** 12.25 对 $u'=u$、$u(0)=1$、$t\in[0,1]$，取 $k=0.2$ 使用前向 Euler 法。

$U^{n+1}=1.2U^n$，所以各步近似为 $1,1.2,1.44,1.728,2.0736,2.48832$。精确解为 $e^t$。

### §12.2.1 截断误差与解误差

**※【定义】** 12.26 局部截断误差(local truncation error, LTE)：以有限差分代替连续导数所产生的残差，使用精确解计算，而非数值解。

**※【例题】** 12.27 蛙跳法的局部截断误差
将精确解在 $t_n$ 处 Taylor 展开（假设足够光滑）：
$\boldsymbol\tau^n=\frac{\mathbf u(t_{n+1})-\mathbf u(t_{n-1})}{2k}-\mathbf f(\mathbf u(t_n),t_n)=\frac{k^2}{6}\mathbf u'''(t_n)+O(k^4)$。

偶数阶导数项因对称差分相消。

**※【定义】** 12.28 单步误差(one-step error)

对数值格式 $\mathbf U^{n+1}=\phi(\mathbf U^{n+1},\mathbf U^n,\ldots,\mathbf U^{n-m})$ (12.17)
定义代入精确值后所得残差
$\mathcal L^n=\mathbf u(t_{n+1})-\phi(\mathbf u(t_{n+1}),\ldots,\mathbf u(t_{n-m}))$ (12.18)
单步误差不包含历史数值误差的传播。

**※【例题】** 12.29 蛙跳法的单步误差
$\mathcal L^n=\mathbf u(t_{n+1})-\mathbf u(t_{n-1})-2k\mathbf f(\mathbf u(t_n),t_n)=2k\boldsymbol\tau^n=\frac{k^3}{3}\mathbf u'''(t_n)+O(k^5)$。

**※【定义】** 12.30 解误差(solution error，也称全局误差)
$\mathbf E^n=\mathbf U^n-\mathbf u(t_n)$，$\mathbf E^{N_T}=\mathbf U^{T/k}-\mathbf u(T)$ (12.19)

### §12.2.2 Euler 法的收敛性

**※【定义】** 12.31 Euler 法收敛(convergence)
对任意固定 $T>0$，任意满足 $\|\mathbf U^0-\mathbf u(0)\|\to0$ 的起始数据以及右端关于时间连续、关于状态 Lipschitz 连续的 IVP，
若 $\lim_{k\to0}\max_{0\le n\le T/k}\|\mathbf E^n\|=0$ (12.20) 则称 Euler 法收敛。

**※【引理】** 12.32 线性 IVP 的误差递推式
考虑 $\mathbf u'=\lambda\mathbf u+\mathbf g(t)$，$\mathbf u(0)=\mathbf u_0$ (12.21)
其中 $\lambda$ 是标量或对角矩阵（矩阵情形下下式中的 $1$ 表示单位矩阵）。
前向 Euler 法满足 $\mathbf E^{n+1}=(1+k\lambda)\mathbf E^n-k\boldsymbol\tau^n$ (12.22)

**证明**
精确解满足 $\mathbf u(t_{n+1})=(1+k\lambda)\mathbf u(t_n)+k\mathbf g(t_n)+k\boldsymbol\tau^n$；
数值解满足 $\mathbf U^{n+1}=(1+k\lambda)\mathbf U^n+k\mathbf g(t_n)$。二式相减即得。

**※【引理】** 12.33 误差的显式表达
$\mathbf E^n=(1+k\lambda)^n\mathbf E^0-k\sum_{m=1}^n(1+k\lambda)^{n-m}\boldsymbol\tau^{m-1}$ (12.23)

**证明** 对 (12.22) 逐步迭代，或对 $n$ 归纳，将 $\mathbf E^n$ 的表达代入下一步递推式即可。

**※【定理】** 12.34 线性 IVP 的 Euler 法收敛；
当初始误差为 $O(k)$ 且精确解有有界二阶导数时，全局误差为 $O(k)$。

**证明**
$|1+k\lambda|^{n-m}\le e^{(n-m)k|\lambda|}\le e^{T|\lambda|}$。
矩阵情形可使用对角元模长的最大值。
因此由 (12.23)，$\|\mathbf E^n\|\le e^{T|\lambda|}(\|\mathbf E^0\|+T\max_j\|\boldsymbol\tau^j\|)$。

由 Taylor 展开，$\boldsymbol\tau^n=\frac{k}{2}\mathbf u''(t_n)+O(k^2)$（余项需要有界三阶导数），故全局误差为 $O(k)$。仅需一阶导数连续时，差商余项仍一致趋于零，足以保证收敛性。

**※【引理】** 12.35 非线性 IVP 的误差递推不等式
设 $\mathbf f$ 关于时间连续、关于状态 Lipschitz 连续，常数为 $L$，
则前向 Euler 法满足 $\|\mathbf E^{n+1}\|\le(1+kL)\|\mathbf E^n\|+k\|\boldsymbol\tau^n\|$ (12.24)

**证明**
用数值格式减去含截断误差的精确格式：
$\mathbf E^{n+1}=\mathbf E^n+k[\mathbf f(\mathbf U^n,t_n)-\mathbf f(\mathbf u(t_n),t_n)]-k\boldsymbol\tau^n$。
取范数并利用 Lipschitz 条件即可。

**※【定理】** 12.36 对引理 12.35 中的非线性 IVP，Euler 法收敛。

**证明**
迭代 (12.24)，利用 $(1+kL)^n\le e^{LT}$，
$\max_n\|\mathbf E^n\|\le e^{LT}(\|\mathbf E^0\|+T\max_j\|\boldsymbol\tau^j\|)$。
当 $k\to0$ 时两项趋于零。若初始误差和 LTE 都为 $O(k)$，则全局为 $O(k)$。

### §12.2.3 零稳定性与绝对稳定性

**※【定义】** 12.37 零稳定性(zero-stability)：对固定 $T>0$ 及适定 IVP，当 $k\to0$、$N_Tk=T$ 时，数值解保持有界（起始数据有界）。

$\limsup_{k\to0,\ N_Tk=T}\|\mathbf U^{N_T}\|<\infty$ (12.25)

**※【例题】** 12.38 步长对 Euler 法稳定性的影响

$u'=\lambda(u-\cos t)-\sin t$，$\lambda=-2100$，$u(0)=1$。精确解 $u=\cos t$。取 $T=2$ 时，误差如下：

| 步长 $k$ | 误差 |
|---:|---:|
| 0.0002 | $1.98\times10^{-8}$ |
| 0.0004 | $3.96\times10^{-8}$ |
| 0.0008 | $7.92\times10^{-8}$ |
| 0.00095 | $3.21\times10^{-7}$ |
| 0.000976 | $5.88\times10^{35}$ |
| 0.001 | $1.45\times10^{76}$ |

小步长体现一阶收敛，而超过稳定阈值 $2/2100\approx0.00095238$ 后扰动受到放大。

**※【定义】** 12.39 绝对稳定性(absolute stability)

对标量测试方程

$u'=\lambda u$ (12.26)

Euler 法为 $U^{n+1}=(1+k\lambda)U^n$，放大因子为 $1+k\lambda$。固定参数 $z=k\lambda$ 时，数值解对任意初值随步数增加保持有界，当且仅当 $|1+z|\le1$。

若只讨论固定有限时间 $T$、$k\to0$ 的有界性，则允许 $|1+k\lambda|\le1+O(k)$ (12.27)，因为 $(1+Ck)^{T/k}\le e^{CT}$。两种口径不可混用。

**※【定义】** 12.40 绝对稳定区域(region of absolute stability, RAS)

在固定 $z=k\lambda$ 的通常定义下，前向 Euler 法的稳定区域为

$\mathcal R=\{z\in\mathbb C:|1+z|\le1\}$ (12.28)

即以 $-1$ 为圆心、半径为 $1$ 的闭圆盘。实负特征值要求 $0<k\le2/|\lambda|$。

**※【例题】** 12.41 后向 Euler 法

$U^{n+1}=U^n+k\lambda U^{n+1}$，故 $U^{n+1}=U^n/(1-k\lambda)$。其稳定区域是

$\mathcal R=\{z:|1-z|\ge1\}$ (12.29)

图12.2：前向 Euler 稳定区域为圆盘内部，后向 Euler 稳定区域为圆盘外部（含边界）。

**※【引理】** 12.42 可对角化线性系统的稳定性

设 $\mathbf u'=A\mathbf u$ (12.30)，$A$ 可对角化，特征值为 $\lambda_i$。前向 Euler 法绝对稳定当且仅当所有 $k\lambda_i$ 都属于其稳定区域。

**证明**

设 $A=R\Lambda R^{-1}$，令 $\mathbf V^n=R^{-1}\mathbf U^n$，则

$\mathbf V^{n+1}=(I+k\Lambda)\mathbf V^n$。

各分量独立按 $1+k\lambda_i$ 放大；全部有界等价于每个分量均有界。由于特征向量构成基，任一不稳定模态均可由相应初值激发。

**※【定义】** 12.43 质量作用定律(law of mass action)：对于基元反应，反应速率与各反应物浓度的幂之积成正比，幂为相应化学计量数。

**※【例题】** 12.44 反应 $\alpha A+\beta B\rightleftharpoons\sigma S+\tau T$ 的正反应速率为 $k_+[A]^\alpha[B]^\beta$，逆反应速率为 $k_-[S]^\sigma[T]^\tau$。

**※【例题】** 12.45 可逆反应 $A+B\rightleftharpoons AB$

设正、逆反应常数分别为 $c_1,c_2>0$，$\mathbf u=([A],[B],[AB])^\top$。则

$u_1'=u_2'=-c_1u_1u_2+c_2u_3$，$u_3'=c_1u_1u_2-c_2u_3$。

在固定状态 $\bar{\mathbf u}$ 附近令 $\mathbf v=\mathbf u-\bar{\mathbf u}$，Taylor 展开得到 $\mathbf v'\approx A\mathbf v+\mathbf f(\bar{\mathbf u})$，其中 Jacobian 矩阵为

$A=\begin{pmatrix}-c_1\bar u_2&-c_1\bar u_1&c_2\\-c_1\bar u_2&-c_1\bar u_1&c_2\\c_1\bar u_2&c_1\bar u_1&-c_2\end{pmatrix}$。

其特征值为 $-c_1(\bar u_1+\bar u_2)-c_2,0,0$。质量守恒量 $M_0=u_1(0)+u_2(0)+2u_3(0)$，浓度非负且 $u_1+u_2\le M_0$。故取 $k<2/(c_1M_0+c_2)$，可保证各冻结线性化系统满足前向 Euler 的绝对稳定条件；这不是一般非线性全局稳定性的充分证明。

**※【例题】** 12.46 可逆一级反应 $A\rightleftharpoons B$

$u_1'=-c_1u_1+c_2u_2$，$u_2'=c_1u_1-c_2u_2$。

这是常系数线性系统，特征值为 $0$ 和 $-(c_1+c_2)$。

**线性化、冻结系数与对角化（12.47）**

一般非线性 IVP 可在参考解 $\mathbf u^*(t)$ 附近进行局部稳定性分析：

1. 令 $\mathbf u=\mathbf u^*+\delta\mathbf u$，由 Taylor 展开得到 $(\delta\mathbf u)'\approx J(t)\delta\mathbf u$，其中 $J(t)=\partial\mathbf f/\partial\mathbf u$ 在参考解处取值。
2. 在关注时刻 $t^*$ 冻结系数，令 $A=J(t^*)$。
3. 若 $A=V\Lambda V^{-1}$，令 $\mathbf w=V^{-1}\delta\mathbf u$，则 $w_i'=\lambda_iw_i$。

这样，复杂系统的局部稳定性可借助标量测试方程分析。

## §12.3 线性多步法的一般形式

**※【定义】** 12.48 线性多步法(linear multistep method, LMM)

对 IVP，$s$ 步线性多步法的一般形式为

$\sum_{j=0}^s\alpha_j\mathbf U^{n+j}=k\sum_{j=0}^s\beta_j\mathbf f(\mathbf U^{n+j},t_{n+j})$ (12.31)

不失一般性，取 $\alpha_s=1$。计算第 $n+s$ 步所需的起始值为 $\mathbf U^0,\ldots,\mathbf U^{s-1}$。记 $\mathbf f^j=\mathbf f(\mathbf U^j,t_j)$。

**※【定义】** 12.49 显式法(explicit method)与隐式法(implicit method)：若 $\beta_s=0$，则为显式法，否则为隐式法。

**※【定义】** 12.50 Adams 公式(Adams formula)

$\mathbf U^{n+s}=\mathbf U^{n+s-1}+k\sum_{j=0}^s\beta_j\mathbf f^{n+j}$ (12.32)

通常选择系数使精度阶数尽量高。

**※【定义】** 12.51 Adams–Bashforth 公式(AB)是 $\beta_s=0$ 的显式 Adams 公式；Adams–Moulton 公式(AM)是 $\beta_s\ne0$ 的隐式 Adams 公式。

**※【例题】** 12.52 前向 Euler 法是一阶 AB 公式：$s=1$，$(\alpha_0,\alpha_1)=(-1,1)$，$(\beta_0,\beta_1)=(1,0)$。

**※【例题】** 12.53 梯形法是二阶一步 AM 公式：$s=1$，$(\alpha_0,\alpha_1)=(-1,1)$，$(\beta_0,\beta_1)=(1/2,1/2)$。后向 Euler 法也是一步 AM 公式，但仅有一阶精度。

**※【定义】** 12.54 Nyström 公式(Nyström formula)

$\mathbf U^{n+s}=\mathbf U^{n+s-2}+k\sum_{j=0}^{s-1}\beta_j\mathbf f^{n+j}$ (12.33)

其中 $s\ge2$，选择 $\beta_j$ 使精度至少为 $s$ 阶。

**※【例题】** 12.55 中点法是两步 Nyström 公式：$(\alpha_0,\alpha_1,\alpha_2)=(-1,0,1)$，$(\beta_0,\beta_1,\beta_2)=(0,2,0)$。

**※【定义】** 12.56 后向微分公式(backward differentiation formula, BDF)

$\mathbf U^{n+s}+\sum_{j=0}^{s-1}\alpha_j\mathbf U^{n+j}=k\beta_s\mathbf f^{n+s}$ (12.34)

选择系数使精度为 $s$ 阶。右端仅使用最新时刻的导数。

**※【例题】** 12.57 后向 Euler 法是一阶 BDF：$s=1$，$\alpha_0=-1$，$\alpha_1=\beta_1=1$。

图12.3：经典多步法的系数结构。Adams 法只使用相邻两个解值，Nyström 法使用相隔两个步长的解值；隐式广义 Milne–Simpson 型在 Nyström 型基础上还使用最新导数；BDF 只在最新时刻计算右端函数。

## §12.4 线性多步法的分析

### §12.4.1 相容性与精度

**※【定义】** 12.58 特征多项式(characteristic polynomial)或生成多项式(generating polynomial)

$\rho(z)=\sum_{j=0}^s\alpha_jz^j$，$\sigma(z)=\sum_{j=0}^s\beta_jz^j$ (12.35)

左端的解值系数由 $\rho$ 表示，右端的导数系数由 $\sigma$ 表示。

**※【例题】** 12.59 Euler 法的生成多项式

- 前向 Euler：$\rho(z)=z-1$，$\sigma(z)=1$ (12.36)。
- 后向 Euler：$\rho(z)=z-1$，$\sigma(z)=z$ (12.37)。

**※【例题】** 12.60 梯形法与中点法的生成多项式

- 梯形法：$\rho(z)=z-1$，$\sigma(z)=(z+1)/2$ (12.38)。
- 中点法：$\rho(z)=z^2-1$，$\sigma(z)=2z$ (12.39)。

定义时间平移算子(time-shift operator) $Z$：

$Z\mathbf U^n=\mathbf U^{n+1}$ (12.40)

$Z\mathbf u(t)=\mathbf u(t+k)$ (12.41)

**※【定义】** 12.61 差分算子(difference operator)

$\mathcal L=\rho(Z)-k\mathcal D\sigma(Z)$ (12.42)

其中 $\mathcal D=d/dt$。将其作用于精确解，得到 LMM 的单步残差。

**※【引理】** 12.62 单步误差的展开

若精确解足够光滑，则

$\mathcal L\mathbf u(t_n)=C_0\mathbf u(t_n)+C_1k\mathbf u'(t_n)+C_2k^2\mathbf u''(t_n)+\cdots$ (12.43)

其中

$C_0=\sum_{j=0}^s\alpha_j$，

$C_1=\sum_{j=0}^s(j\alpha_j-\beta_j)$，

$C_2=\sum_{j=0}^s(\frac12j^2\alpha_j-j\beta_j)$，

$C_q=\sum_{j=0}^s\left(\frac{j^q}{q!}\alpha_j-\frac{j^{q-1}}{(q-1)!}\beta_j\right),\quad q\ge1$ (12.44)

其中 $q=1,j=0$ 时取 $j^0=1$。

**证明**

利用 $\mathbf u'=\mathbf f(\mathbf u,t)$，有

$\mathcal L\mathbf u(t_n)=\sum_{j=0}^s\alpha_j\mathbf u(t_n+jk)-k\sum_{j=0}^s\beta_j\mathbf u'(t_n+jk)$。

分别在 $t_n$ 处展开：

$\mathbf u(t_n+jk)=\sum_{q\ge0}\frac{(jk)^q}{q!}\mathbf u^{(q)}(t_n)$，

$\mathbf u'(t_n+jk)=\sum_{q\ge1}\frac{(jk)^{q-1}}{(q-1)!}\mathbf u^{(q)}(t_n)$。

按 $k^q\mathbf u^{(q)}$ 合并系数得到 (12.44)。对于有限光滑性，应作有限阶 Taylor 展开并保留余项。

**※【定义】** 12.63 精度阶数(order of accuracy)

若 $C_0=C_1=\cdots=C_p=0$ 且 $C_{p+1}\ne0$，称 LMM 具有 $p$ 阶精度，$C_{p+1}$ 为误差常数(error constant)。

对于 $\mathbf u\in C^{p+1}$，

$\mathcal L\mathbf u(t_n)=O(k^{p+1})$ (12.45)

一般非零首项为 $C_{p+1}k^{p+1}\mathbf u^{(p+1)}(t_n)$；若相应导数为零，实际残差可能更小。不能对每个函数都断言残差恰为 $\Theta(k^{p+1})$。

**※【定义】** 12.64 预相容性(preconsistency)：$\rho(1)=0$，等价于 $\sum_{j=0}^s\alpha_j=0$。

**※【定义】** 12.65 相容性(consistency)：精度阶数 $p\ge1$。

**※【例题】** 12.66 前向 Euler 法的误差常数

代入 $\alpha=(-1,1)$、$\beta=(1,0)$，得 $C_0=C_1=0$、$C_2=1/2$、$C_3=1/6$，因此为一阶方法。

**※【例题】** 12.68 阶条件(order conditions)

达到一阶相容性需要 $C_0=C_1=0$，即

$\sum_{j=0}^s\alpha_j=0$，$\sum_{j=0}^s j\alpha_j=\sum_{j=0}^s\beta_j$ (12.46)

等价于

$\rho(1)=0$，$\rho'(1)=\sigma(1)$ (12.47)

二阶精度还要求 $\frac12\sum_j j^2\alpha_j=\sum_j j\beta_j$。一般地，至少 $p$ 阶要求 (12.46) 以及

$\sum_{j=0}^s\frac{j^q}{q!}\alpha_j=\sum_{j=0}^s\frac{j^{q-1}}{(q-1)!}\beta_j,\quad q=2,\ldots,p$ (12.48)

恰为 $p$ 阶还需 $C_{p+1}\ne0$。相容性只控制单步误差，要得到全局误差阶数还必须满足零稳定性。

**※【例题】** 12.71 推导二阶 Adams–Bashforth 公式

由积分恒等式 $\mathbf u(t_{n+2})-\mathbf u(t_{n+1})=\int_{t_{n+1}}^{t_{n+2}}\mathbf f(\mathbf u(t),t)\,dt$，利用已知时刻 $t_n,t_{n+1}$ 的函数值构造线性插值多项式

$q(t)=\mathbf f^{n+1}+\frac{t-t_{n+1}}k(\mathbf f^{n+1}-\mathbf f^n)$。

将其外推至下一步并积分，即得

$\mathbf U^{n+2}=\mathbf U^{n+1}+\frac{3k}{2}\mathbf f^{n+1}-\frac{k}{2}\mathbf f^n$。

**※【引理】** 12.72 精度阶数的指数形式判据

若 $\sigma(1)\ne0$，则 LMM 恰为 $p$ 阶，当且仅当

$\frac{\rho(e^\kappa)}{\sigma(e^\kappa)}=\kappa+\Theta(\kappa^{p+1}),\quad\kappa\to0$ (12.49)

这里 $\kappa=k\mathcal D$ 可视为形式微分算子；也可先对标量变量作解析展开，避免在一般连续函数空间中使用无界微分算子的算子范数。

**证明**

由 Taylor 展开，形式上 $Z=I+k\mathcal D+(k\mathcal D)^2/2!+\cdots=e^{k\mathcal D}$。于是

$\mathcal L=\rho(e^\kappa)-\kappa\sigma(e^\kappa)=\sum_{q\ge0}C_q\kappa^q$。

恰为 $p$ 阶等价于该表达式的首个非零项为 $C_{p+1}\kappa^{p+1}$。由于 $\sigma(e^\kappa)$ 在零点附近解析且 $\sigma(1)\ne0$，除以它不改变首项阶数，结论成立。

**※【定理】** 12.73 用对数函数刻画精度阶数

当 $\sigma(1)\ne0$ 时，LMM 恰为 $p$ 阶，当且仅当 $z\to1$ 时

$\frac{\rho(z)}{\sigma(z)}=\log z+\frac{C_{p+1}}{\sigma(1)}(z-1)^{p+1}+O((z-1)^{p+2})$ (12.50)

其中 $\log z=(z-1)-(z-1)^2/2+(z-1)^3/3-\cdots$，在 $z=1$ 邻域取解析对数。

**证明**

令 $z=e^\kappa$，则 $\kappa=\log z=(z-1)+O((z-1)^2)$。由引理 12.72，差值的首项为 $C_{p+1}\kappa^{p+1}/\sigma(1)$。变量替换不改变最低非零阶，得到结论。

**※【例题】** 12.74 梯形法的精度

$\frac{\rho(z)}{\sigma(z)}=\frac{2(z-1)}{z+1}=(z-1)-\frac12(z-1)^2+\frac14(z-1)^3+\cdots$。

与 $\log z$ 的展开比较，首个差异出现在三次项，系数为 $1/4-1/3=-1/12$。由于 $\sigma(1)=1$，梯形法为二阶，误差常数 $C_3=-1/12$。

### §12.4.2 零稳定性

**※【例题】** 12.77 相容但不稳定的 LMM

$\mathbf U^{n+2}-3\mathbf U^{n+1}+2\mathbf U^n=-k\mathbf f^n$ (12.51)

代入精确解作 Taylor 展开得 $\mathcal L\mathbf u(t_n)=\frac12k^2\mathbf u''(t_n)+O(k^3)$，因此具有一阶相容性。

对 $u'=0$、$u(0)=0$，精确解为零。数值递推变为

$U^{n+2}-U^{n+1}=2(U^{n+1}-U^n)$。

求和得 $U^n=2U^0-U^1+2^n(U^1-U^0)$。若取 $U^0=0$、$U^1=\epsilon$，则 $U^{T/k}=\epsilon(2^{T/k}-1)$。即使初始误差取 $\epsilon=k\to0$，解误差仍发散，说明局部相容性不足以保证收敛。

**※【定义】** 12.78 LMM 的零稳定性

若齐次递推

$\rho(Z)\mathbf U^n=\sum_{j=0}^s\alpha_j\mathbf U^{n+j}=0$ (12.52)

的所有解在 $n\to\infty$ 时均有界，则称该 LMM 零稳定。这里对应测试方程 $u'=0$，只考察 $\rho$，不考察 $\sigma$。

**※【定义】** 12.79 伴随矩阵(companion matrix)

首一多项式 $p(z)=z^s+\sum_{j=0}^{s-1}\alpha_jz^j$ 的伴随矩阵为

$M=\begin{pmatrix}0&1&&&0\\&0&1&&\\&&\ddots&\ddots&\\&&&0&1\\-\alpha_0&-\alpha_1&\cdots&-\alpha_{s-2}&-\alpha_{s-1}\end{pmatrix}$ (12.53)

**※【引理】** 12.80 首一多项式 $p(z)$ 恰为其伴随矩阵 $M$ 的特征多项式，即 $\det(zI-M)=p(z)$。

**证明**

$s=1$ 时直接成立。对一般 $s$，沿 $zI-M$ 的第一列作 Laplace 展开，得

$\det(zI-M)=z(z^{s-1}+\sum_{j=1}^{s-1}\alpha_jz^{j-1})+(-1)^{s+1}\alpha_0(-1)^{s-1}=p(z)$，

其中括号中的多项式由 $s-1$ 阶情形的归纳假设得到。

**※【定理】** 12.81 Dahlquist 根条件(Dahlquist root condition)

LMM 零稳定当且仅当：

- $\rho(z)$ 的所有根满足 $|z|\le1$；
- 位于单位圆上的根均为单根，即所有重根满足 $|z|<1$。

**证明**

考察标量递推（向量情形可逐分量处理）。令 $\mathbf V^n=(U^n,U^{n+1},\ldots,U^{n+s-1})^\top$，则

$\mathbf V^{n+1}=M\mathbf V^n$ (12.54)

故 $\mathbf V^n=M^n\mathbf V^0$。所有初值下序列有界等价于 $\sup_n\|M^n\|<\infty$。

由引理 12.80，$M$ 的特征值就是 $\rho$ 的根。作 Jordan 分解 $M=RJR^{-1}$。对于对应特征值 $\lambda_i$ 的 Jordan 块 $J_i=\lambda_i I+H_i$，其中 $H_i$ 仅在第一条上副对角线上为 $1$，且 $H_i^{m_i}=0$ (12.55)，有

$J_i^n=\sum_{r=0}^{\min(n,m_i-1)}\binom nr\lambda_i^{n-r}H_i^r$。

当 $|\lambda_i|<1$，指数衰减压过多项式增长，块的幂有界并趋于零；$|\lambda_i|>1$ 时对角元发散；$|\lambda_i|=1$ 时仅当块大小为 $1$ 才有界。

关键是伴随矩阵每个特征值的几何重数为 $1$：由前 $s-1$ 行特征向量方程，所有分量由第一分量唯一决定。因此每个特征值只对应一个 Jordan 块，其大小等于代数重数。故单位圆上的根必须为单根，结论成立。

### §12.4.3 绝对稳定性

**※【定义】** 12.83 稳定多项式(stability polynomial)

将 LMM 应用于 $u'=\lambda u$，记 $\kappa=k\lambda$，得

$\pi_\kappa(z)=\rho(z)-\kappa\sigma(z)=\sum_{j=0}^s(\alpha_j-\kappa\beta_j)z^j$ (12.56)

**※【定义】** 12.84 LMM 的绝对稳定性：对固定 $\kappa$，递推 $\pi_\kappa(Z)U^n=0$ 的所有解在 $n\to\infty$ 时保持有界。

**※【定理】** 12.85 绝对稳定性的根条件

对保持 $s$ 次的稳定多项式（即 $1-\kappa\beta_s\ne0$），固定 $\kappa$ 下的绝对稳定性等价于所有根满足 $|z|\le1$，且单位圆上的根均为单根。

**证明**

将递推的首项系数归一化，构造 $\pi_\kappa$ 的伴随矩阵，再应用 Dahlquist 根条件的同一 Jordan 分解论证。

若考察随 $k$ 变化的 $\kappa=k\lambda$，有限时间稳定性可允许简单根满足 $|z|\le1+O(k)$，重根应在单位圆内；此时还需注意根合并等造成的常数不一致问题。固定参数的 RAS 使用上述单位圆根条件，而非将 $O(k)$ 当作固定区域的半径。

**※【定义】** 12.86 绝对稳定区域：所有令 LMM 绝对稳定的 $\kappa\in\mathbb C$ 构成集合 $\mathcal R$。

**※【例题】** 12.87 前向 Euler 法

$\pi_\kappa(z)=z-(1+\kappa)$ (12.57)

唯一根为 $1+\kappa$，所以 $\mathcal R=\{\kappa:|1+\kappa|\le1\}$ (12.58)。

**※【例题】** 12.88 后向 Euler 法

$\pi_\kappa(z)=(1-\kappa)z-1$ (12.59)

唯一根为 $(1-\kappa)^{-1}$，所以 $\mathcal R=\{\kappa:|1-\kappa|\ge1\}$ (12.60)。

**※【例题】** 12.89 梯形法

$\pi_\kappa(z)=(1-\kappa/2)z-(1+\kappa/2)$ (12.61)

由 $|(2+\kappa)/(2-\kappa)|\le1$ 等价于 $\operatorname{Re}\kappa\le0$，故

$\mathcal R=\{\kappa:\operatorname{Re}\kappa\le0\}$ (12.62)

**※【例题】** 12.90 中点法

$\pi_\kappa(z)=z^2-2\kappa z-1$ (12.63)

两根乘积为 $-1$，所以若两根模长均不超过 $1$，必都在单位圆上。令 $z=e^{i\theta}$，由 $2\kappa=z-z^{-1}$ 得 $\kappa=i\sin\theta$。端点 $\kappa=\pm i$ 对应单位圆重根，必须排除。因此

$\mathcal R=\{i\alpha:\alpha\in\mathbb R,\ |\alpha|<1\}$ (12.64)

**※【定义】** 12.91 边界轨迹法(boundary locus method)

对于 $\sigma(e^{i\theta})\ne0$ 的 LMM：

1. 令稳定多项式的一个根位于单位圆，即 $z=e^{i\theta}$，求得边界候选曲线

   $\gamma(\theta)=\frac{\rho(e^{i\theta})}{\sigma(e^{i\theta})},\quad 0\le\theta\le2\pi$ (12.65)

2. 曲线将复平面分隔为若干区域。
3. 在每个连通区域取一点 $\kappa_p$，求 $\rho(z)-\kappa_p\sigma(z)=0$ 的全部根。若根都位于单位圆内，该区域属于稳定域；否则不属于。
4. 对边界单独检查单位圆重根，以及最高次系数为零等导致递推退化的特殊参数。

**※【例题】** 12.92 常见多步法的稳定区域

图12.4：一至四阶 AB 公式均有有界稳定域。

图12.5：三至五阶 AM 公式具有有界稳定域；一至四阶 BDF 具有无界稳定域，可覆盖较大负实部参数。

### §12.4.4 线性差分方程

**※【定义】** 12.94 线性差分方程组(linear difference equation system)

$X_n=A_nX_{n-1}+\phi_n$ (12.66)

其中 $X_n,\phi_n\in\mathbb C^s$，$A_n\in\mathbb C^{s\times s}$。若 $\phi_n=0$，称为齐次差分方程组。

**※【例题】** 12.95 高阶标量差分方程的一阶化

$y_n=\alpha_{n1}y_{n-1}+\cdots+\alpha_{ns}y_{n-s}+\psi_n$。

令 $X_{n-1}=(y_{n-1},\ldots,y_{n-s})^\top$，$\phi_n=(\psi_n,0,\ldots,0)^\top$，取

$A_n=\begin{pmatrix}\alpha_{n1}&\alpha_{n2}&\cdots&\alpha_{ns}\\1&0&\cdots&0\\&\ddots&\ddots&\vdots\\0&&1&0\end{pmatrix}$，

即可化为 (12.66)。

**※【定理】** 12.96 线性差分方程组的解

给定 $X_0$，(12.66) 的唯一解为

$X_n=A_n\cdots A_1X_0+\sum_{j=1}^n(A_n\cdots A_{j+1})\phi_j$ (12.67)

其中当 $j=n$ 时空矩阵乘积为单位矩阵 $I$；非交换矩阵的乘积顺序不能颠倒。

**证明**

$n=1$ 时即为原递推式。若对 $n-1$ 成立，代入 $X_n=A_nX_{n-1}+\phi_n$，便得到 $n$ 的公式。逐步递推同时说明解唯一。

**※【定理】** 12.97 常系数非齐次差分方程的解

设 $\theta_n$ 满足齐次递推

$\theta_{n+s}+\sum_{i=0}^{s-1}\alpha_i\theta_{n+i}=0$ (12.68)

且

$\theta_0=1$，$\theta_{-1}=\cdots=\theta_{-s+1}=0$ (12.69)

则非齐次差分方程

$y_{n+s}+\sum_{i=0}^{s-1}\alpha_iy_{n+i}=\psi_{n+s}$ (12.70)

在起始值 $y_0,\ldots,y_{s-1}$ 下的唯一解为

$y_n=\sum_{i=0}^{s-1}\theta_{n-i}\tilde y_i+\sum_{i=s}^n\theta_{n-i}\psi_i$ (12.71)

其中起始系数由三角方程组确定：

$\begin{pmatrix}\tilde y_{s-1}\\\tilde y_{s-2}\\\vdots\\\tilde y_0\end{pmatrix}=\begin{pmatrix}1&\theta_1&\cdots&\theta_{s-1}\\0&1&\cdots&\theta_{s-2}\\\vdots&&\ddots&\vdots\\0&\cdots&0&1\end{pmatrix}^{-1}\begin{pmatrix}y_{s-1}\\y_{s-2}\\\vdots\\y_0\end{pmatrix}$ (12.72)

第一项对应起始值传播，第二项对应非齐次扰动逐次叠加。若齐次递推零稳定，则 $\theta_n$ 一致有界，这一结论是数值误差传播分析的基础。

### §12.4.5 收敛性

**※【定义】** 12.99 LMM 的收敛性

对固定 $T>0$，给定任意起始值 $\mathbf U^i=\phi^i(\mathbf u(0),k)$，$i=0,\ldots,s-1$，若

$\lim_{k\to0}\|\mathbf U^i-\mathbf u(0)\|=0$ (12.73)

且对任意满足适定性条件的 IVP 均有

$\lim_{k\to0}\max_{0\le n\le T/k}\|\mathbf U^n-\mathbf u(t_n)\|=0$ (12.74)

则称该 LMM 收敛。由于固定的 $i$ 满足 $t_i=ik\to0$，起始条件也等价于 $\mathbf E^i\to0$。

**※【引理】** 12.100 收敛的 LMM 必然零稳定。

**证明**

考虑 $u'=0$、$u(0)=0$ (12.75)，精确解为零，数值解满足齐次递推 (12.52)。

若不零稳定，由根条件可知存在下列情形之一。

1. 存在根 $z_1$ 满足 $|z_1|>1$。由于 $\rho(z_1)=0$，序列 $z_1^n$ 满足齐次递推。取 $U^n=\sqrt k\,z_1^n$，则固定的前 $s$ 个起始值趋于零，但 $|U^{T/k}|=\sqrt k\,|z_1|^{T/k}\to\infty$。
2. 存在单位圆重根 $z_2$，满足 $\rho(z_2)=\rho'(z_2)=0$。对 $z^n\rho(z)$ 求导，在 $z_2$ 处得到 $\sum_j\alpha_j(n+j)z_2^{n+j-1}=0$，故 $nz_2^{n-1}$ 也满足递推。取 $U^n=\sqrt k\,nz_2^{n-1}$，起始值趋于零而 $|U^{T/k}|=T/\sqrt k\to\infty$。

若根非实，可取实部和虚部，至少其一不能保持收敛。两种情况均矛盾，因此必须零稳定。

**※【引理】** 12.101 收敛的 LMM 必然预相容。

**证明**

对 $u'=0$、$u(0)=1$，精确解恒为 $1$，数值解满足 $\sum_j\alpha_jU^{n+j}=0$。由收敛性，

$|\sum_j\alpha_j|=|\sum_j\alpha_j(1-U^{n+j})|\le\sum_j|\alpha_j|\max_j|1-U^{n+j}|\to0$。

故 $\rho(1)=\sum_j\alpha_j=0$。

**※【引理】** 12.102 收敛的 LMM 必然相容，即 $\rho(1)=0$ 且 $\rho'(1)=\sigma(1)$。

**※【引理】** 12.104 相容 LMM 的单步误差界

考虑自治 IVP $\mathbf u'=\mathbf f(\mathbf u)$，设 Lipschitz 常数为 $L$，$M=\sup_{0\le t\le T}\|\mathbf f(\mathbf u(t))\|$，则相容 LMM 满足

$\|\mathcal L\mathbf u(t_n)\|\le LMk^2\sum_{j=0}^{s-1}[\frac12(s-j)^2|\alpha_j|+(s-j)|\beta_j|]$ (12.77)

**证明**

由相容条件，

$\alpha_s=-\sum_{j=0}^{s-1}\alpha_j$，$\beta_s=\sum_{j=0}^{s-1}[(j-s)\alpha_j-\beta_j]$。

记 $a=t_{n+s}$、$b_j=t_{n+j}$，利用这些系数关系重排单步误差：

$\mathcal L\mathbf u(t_n)=\sum_{j=0}^{s-1}\alpha_j[\mathbf u(b_j)-\mathbf u(a)-(b_j-a)\mathbf u'(a)]+k\sum_{j=0}^{s-1}\beta_j[\mathbf u'(a)-\mathbf u'(b_j)]$。

由于 $\|\mathbf u(t)-\mathbf u(a)\|\le M|t-a|$，自治方程及 Lipschitz 条件给出

$\|\mathbf u'(t)-\mathbf u'(a)\|\le LM|t-a|$。

于是

$\|\mathbf u(b_j)-\mathbf u(a)-(b_j-a)\mathbf u'(a)\|\le\int_{b_j}^a LM(a-t)\,dt=\frac12 LM(s-j)^2k^2$，

$\|\mathbf u'(a)-\mathbf u'(b_j)\|\le LM(s-j)k$。

代回单步误差表达式并取范数即得。

**※【引理】** 12.105 误差递推不等式

对自治 IVP，若 LMM 相容并且 $0<k<k_0$、$k_0|\beta_s|L<1$，则存在与步长无关的正常数 $C,D$，使

$\|\mathbf E^{n+s}+\sum_{i=0}^{s-1}\alpha_i\mathbf E^{n+i}\|\le Ck\max_{0\le i\le s-1}\|\mathbf E^{n+i}\|+Dk^2$ (12.78)

**证明**

数值格式与精确格式相减：

$\mathbf E^{n+s}+\sum_{i=0}^{s-1}\alpha_i\mathbf E^{n+i}=k\sum_{i=0}^s\beta_i[\mathbf f(\mathbf U^{n+i})-\mathbf f(\mathbf u(t_{n+i}))]-\mathcal L\mathbf u(t_n)$。

记左端向量为 $\psi_{n+s}$。利用 Lipschitz 连续性，

$\|\psi_{n+s}\|\le\|\mathcal L\mathbf u(t_n)\|+kL|\beta_s|\|\mathbf E^{n+s}\|+kL\sum_{i=0}^{s-1}|\beta_i|\|\mathbf E^{n+i}\|$。

为消去未知的新时刻误差，使用

$\|\mathbf E^{n+s}\|\le\|\psi_{n+s}\|+\sum_{i=0}^{s-1}|\alpha_i|\|\mathbf E^{n+i}\|$。

因此

$(1-kL|\beta_s|)\|\psi_{n+s}\|\le kL\sum_{i=0}^{s-1}(|\alpha_i\beta_s|+|\beta_i|)\|\mathbf E^{n+i}\|+\|\mathcal L\mathbf u(t_n)\|$。

因 $1-kL|\beta_s|\ge1-k_0L|\beta_s|>0$，可除以该系数，并利用引理 12.104 的 $O(k^2)$ 界得到结论。

**※【定理】** 12.106 Dahlquist 等价定理(Dahlquist equivalence theorem)

LMM 收敛当且仅当其相容且零稳定。

**证明**

必要性由引理 12.100 与 12.102 得到。证明充分性时，先考察自治 IVP。

由引理 12.105，

$\mathbf E^{n+s}=-\sum_{i=0}^{s-1}\alpha_i\mathbf E^{n+i}+\psi_{n+s}$，

$\|\psi_{n+s}\|\le Ck\max_{0\le i<s}\|\mathbf E^{n+i}\|+Dk^2$。

由定理 12.97，

$\mathbf E^n=\sum_{i=0}^{s-1}\theta_{n-i}\tilde{\mathbf E}^i+\sum_{i=s}^n\theta_{n-i}\psi_i$，

其中 $\tilde{\mathbf E}^i$ 为初始误差的固定线性组合，零稳定性确保 $B=\sup_{j\ge0}|\theta_j|<\infty$。

因此

$\|\mathbf E^n\|\le B\sum_{i=0}^{s-1}\|\tilde{\mathbf E}^i\|+BCks\sum_{i=0}^{n-1}\|\mathbf E^i\|+BD(n-s+1)k^2$。

这里系数 $s$ 来自每个历史误差至多在 $s$ 个滑动窗口中出现。由于 $nk\le T$，最后一项不超过 $BDTk$。记初始误差界 $a_k$ 为 $B\sum_{i=0}^{s-1}\|\tilde{\mathbf E}^i\|$ 与各起始误差范数的最大值再加 $BDTk$，且 $b=BCs$。

则 $\|\mathbf E^n\|\le a_k+bk\sum_{i=0}^{n-1}\|\mathbf E^i\|$。构造上界序列 $v_0=a_k$，$v_n=a_k+bk\sum_{i=0}^{n-1}v_i$，相邻式相减得

$v_n=(1+bk)v_{n-1}=a_k(1+bk)^n\le a_ke^{bT}$。

由起始值条件 $a_k\to0$，遂得全局误差一致趋于零。

对于非自治 IVP，若右端仅关于时间连续、关于状态 Lipschitz 连续，精确解导数在紧区间上一致连续。相容性消去常数项与一次项，单步残差为一致的 $o(k)$（将引理 12.104 中的 $LM|t-a|$ 换为导数的连续模即可）；用同样的误差传播估计，将 $Dk^2$ 替换为 $o(k)$，累积扰动为 $o(1)$，仍可得收敛。

**※【定理】** 12.107 全局收敛阶数

设 $\mathbf f$ 关于 $t,\mathbf u$ 都具有 $p$ 阶连续导数。若 LMM 相容且零稳定、精度为 $p$ 阶，且起始值满足

$\|\mathbf U^i-\mathbf u(t_i)\|=O(k^p),\quad i=0,\ldots,s-1$，

则对所有网格时刻

$\|\mathbf U^{t/k}-\mathbf u(t)\|=O(k^p)$ (12.79)

**证明**

沿用定理 12.106 的估计，将单步误差界从 $O(k^2)$ 改为 $O(k^{p+1})$。在 $O(1/k)$ 步内累积为 $O(k^p)$，再结合 $O(k^p)$ 的起始误差和有界的传播因子，得到全局 $p$ 阶精度。

**※【定理】** 12.108 经典 LMM 的零稳定性

- $s$ 步 Adams 公式对所有 $s\ge1$ 零稳定。
- Nyström 公式对所有合法步数 $s\ge2$ 零稳定。
- $s$ 步 BDF 在 $1\le s\le6$ 时零稳定，在 $s\ge7$ 时不零稳定。

Adams 法的 $\rho(z)=z^{s-1}(z-1)$，Nyström 法的 $\rho(z)=z^{s-2}(z^2-1)$，均直接满足根条件。BDF 的一般结论参见 Hairer 等关于多步法的理论。

**※【定理】** 12.109 第一 Dahlquist 障碍(first Dahlquist barrier)

零稳定的 $s$ 步 LMM 的精度阶数满足

$p\le\begin{cases}s,&\text{显式 LMM},\\s+1,&\text{隐式且 }s\text{ 为奇数},\\s+2,&\text{隐式且 }s\text{ 为偶数}.\end{cases}$ (12.80)

这说明单纯增加阶条件而不考虑根条件，无法任意提高稳定多步法的精度。

## §12.5 刚性初值问题

**※【例题】** 12.110 线性非自治刚性问题

$u'=\lambda(u-\cos t)-\sin t$，$u(0)=\eta$ (12.81)

应用 Duhamel 原理得到

$u_\eta(t)=e^{\lambda t}\eta-\int_0^t e^{\lambda(t-\tau)}(\lambda\cos\tau+\sin\tau)\,d\tau$。

注意被积函数等于 $-\frac d{d\tau}[e^{\lambda(t-\tau)}\cos\tau]$，所以

$u_\eta(t)=\cos t+e^{\lambda t}(\eta-1)$。

当 $\eta=1$，解就是 $\cos t$；当 $\lambda<0$ 且绝对值很大时，初值扰动对应的瞬态项迅速衰减。

取 $\lambda=-100$，在 $T=1$ 时比较二阶 AB 法和二阶 BDF 的数值结果（精确值约为 $0.540302306$）：

| $k$ | AB2 | BDF2 |
|---:|---:|---:|
| 0.2 | 14.40 | 0.5404 |
| 0.1 | $-5.70\times10^4$ | 0.54033 |
| 0.05 | $-1.91\times10^9$ | 0.540309 |
| 0.02 | $-5.77\times10^{10}$ | 0.5403034 |
| 0.01 | 0.5403019 | 0.54030258 |
| 0.005 | 0.54030222 | 0.54030238 |

为达到 $4\times10^{-5}$ 的绝对误差，BDF2 可取 $k=0.1$，AB2 则须将步长减至约 $0.01$。虽然目标解本身变化缓慢，但显式方法必须抑制快速衰减模态的数值误差。

图12.6：不同初值下的解迅速接近 $\cos t$，有界稳定域方法受到快速模态的步长限制。

### §12.5.1 刚性的概念

**※【定义】** 12.111 刚性(stiffness)：若对某些初始条件，使用有界绝对稳定区域的数值方法时，为保持稳定不得不采用远小于精确解实际变化时间尺度的步长，则称该 IVP 在相应区间上具有刚性。

**※【定义】** 12.112 刚性比(stiffness ratio)

对于非奇异常矩阵 $A$ 所决定的线性 IVP

$\mathbf u'=A\mathbf u+\mathbf b(t)$ (12.82)

其刚性比定义为

$\frac{\max_{\lambda\in\Lambda(A)}|\operatorname{Re}\lambda|}{\min_{\lambda\in\Lambda(A)}|\operatorname{Re}\lambda|}$ (12.83)

其中 $\Lambda(A)$ 是特征值集合。该指标在实部均非零且为衰减模态时最便于解释；分母为零时该比值不再是有限指标。刚性比大通常意味着时间尺度相差很大。

**※【例题】** 12.113 双时间尺度线性系统

$\begin{pmatrix}u_1\\u_2\end{pmatrix}'=\begin{pmatrix}-1000&0\\0&-1\end{pmatrix}\begin{pmatrix}u_1\\u_2\end{pmatrix}$ (12.84)

设 $\mathbf u(0)=(1,1)^\top$，$t\in[0,1]$，则 $u_1=e^{-1000t}$、$u_2=e^{-t}$。刚性比为 $1000$。

若 $p$ 阶方法的全局误差要求为 $\epsilon$，仅考虑慢模态通常需要 $k=O(\epsilon^{1/p})$。但用前向 Euler 法时，快模态的稳定条件为 $|-1000k+1|\le1$，于是 $k\le0.002$。例如 $\epsilon=10^{-4}$、$p=4$ 时，慢模态的精度尺度约为 $0.1$，远大于稳定性要求的步长尺度。

**※【例题】** 12.114 非线性刚性问题

$\begin{pmatrix}u_1\\u_2\end{pmatrix}'=\begin{pmatrix}-u_1u_2\\\cos u_1-e^{u_2}\end{pmatrix}$ (12.85)

其 Jacobian 矩阵为

$J=-\begin{pmatrix}u_2&u_1\\\sin u_1&e^{u_2}\end{pmatrix}$。

在 $u_1=0$、$u_2\gg1$ 附近，矩阵接近具有特征值 $-u_2,-e^{u_2}$ 的对角矩阵；两个衰减时间尺度相差悬殊，局部可能具有刚性。

**※【例题】** 12.115 连续化学反应

反应 $A\xrightarrow{K_1}B\xrightarrow{K_2}C$，其中 $K_1,K_2>0$。设 $u_1,u_2,u_3$ 分别为浓度，则

$\mathbf u'=\begin{pmatrix}-K_1&0&0\\K_1&-K_2&0\\0&K_2&0\end{pmatrix}\mathbf u$ (12.86)

特征值为 $-K_1,-K_2,0$。当 $K_1\ne K_2$ 时，解各分量可以写作 $u_j(t)=c_{j1}e^{-K_1t}+c_{j2}e^{-K_2t}+c_{j3}$。

具体地，$u_1(t)=u_1(0)e^{-K_1t}$，

$u_2(t)=u_2(0)e^{-K_2t}+\frac{K_1u_1(0)}{K_2-K_1}(e^{-K_1t}-e^{-K_2t})$，

$u_3(t)=u_1(0)+u_2(0)+u_3(0)-u_1(t)-u_2(t)$。

因此 $u_1,u_2\to0$，$u_3$ 趋向初始总浓度；$u_2$ 初期可能上升。

取 $\mathbf u(0)=(3,4,2)^\top$，比较 $(K_1,K_2)=(3,1)$ 和 $(50,1)$。后者具有明显的快慢过程。在 $t=1$ 添加反应物 A 时，新加入的 A 快速转化为 B，而 B 继续缓慢转化为 C。

图12.7：不同反应速率下的浓度曲线，以及添加 A 后重新出现的快速瞬态。该系统为线性自治系统。

### §12.5.2 A 稳定性

**※【定义】** 12.116 A 稳定性(A-stability)

若 LMM 的绝对稳定区域包含整个复平面闭左半平面

$\mathbb C^-=\{z\in\mathbb C:\operatorname{Re}z\le0\}\subseteq\mathcal R$ (12.87)

则称其 A 稳定。对任何实部非正的特征值，任意正步长均满足绝对稳定要求；但实际步长仍受精度要求约束。

**※【例题】** 12.117 后向 Euler 法与梯形法均为 A 稳定方法。

后向 Euler 法的稳定区域为 $\{|1-\kappa|\ge1\}$，包含闭左半平面；梯形法的稳定区域恰为闭左半平面。

**※【定理】** 12.118 第二 Dahlquist 障碍(second Dahlquist barrier)

A 稳定的隐式 LMM 的精度不超过二阶，即 $p\le2$；显式 LMM 不可能 A 稳定。

**※【定义】** 12.119 扇形稳定性($A(\alpha)$-stability)

若

$\mathbb C^-_\alpha=\{0\}\cup\{z\ne0:\pi-\alpha\le\arg z\le\pi+\alpha\}\subseteq\mathcal R$ (12.88)

则称该方法为 $A(\alpha)$ 稳定，其中 $0<\alpha\le\pi/2$，辐角按 $[0,2\pi)$ 取值。若存在某个 $\alpha>0$ 使其成立，则称方法为 $A(\theta)$ 稳定。扇形以负实轴为中心；$\alpha=\pi/2$ 对应 A 稳定。

**※【例题】** 12.120 BDF 的扇形稳定角

| BDF 精度阶数 $p$ | 最大稳定半角 $\alpha$（近似） |
|---:|---:|
| 1 | $90^\circ$ |
| 2 | $90^\circ$ |
| 3 | $86^\circ$ |
| 4 | $73^\circ$ |
| 5 | $51^\circ$ |
| 6 | $17^\circ$ |

高阶 BDF 虽不再 A 稳定，但仍能覆盖负实轴附近的扇形；六阶相比五阶的稳定角显著缩小。

**生成多项式视角（12.121）**

LMM 的精度、零稳定性、绝对稳定性统一由 $\rho,\sigma$ 描述：

- 精度：当 $\sigma(1)\ne0$ 时，至少 $p$ 阶相容要求 $\rho(z)/\sigma(z)=\log z+O((z-1)^{p+1})$。
- 相容性：$\rho(1)=0$、$\rho'(1)=\sigma(1)$。$z=1$ 是 $\rho$ 的主根(principal root)，零稳定时必为单根，因此 $\sigma(1)\ne0$。
- 零稳定性：$\rho$ 满足单位圆根条件，控制初始误差传播。
- 绝对稳定性：对于 $\kappa=k\lambda$，检查 $\rho(z)-\kappa\sigma(z)$ 的根，控制给定步长下的模态放大。
- 对精确测试方程，单步放大因子 $z=e^\kappa$；$\operatorname{Re}\kappa<0$ 等价于 $|z|<1$。数值方法通过有理函数 $\rho(z)/\sigma(z)$ 逼近 $\log z$。

图12.8：生成多项式之商对对数函数的逼近，以及主根与稳定性的联系。

> 核对说明：固定参数的绝对稳定性采用单位圆根条件；与有限时间的 $1+O(k)$ 放大因子界分开。精度定义、Jordan 块在单位圆外的行为、Nyström 的合法步数、差分方程空乘积和化学反应系统的线性分类均按数学含义修正了明显不一致之处。无独立习题和编程作业。
