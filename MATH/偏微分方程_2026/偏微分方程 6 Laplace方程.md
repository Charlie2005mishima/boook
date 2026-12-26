  
> 要点：Laplace/Poisson 方程及边值问题；Euler–Lagrange 方程与 Dirichlet 原理；Green 恒等式、平均值性质和极值原理；Green 函数与镜像法；Poisson 公式、Harnack 定理、强极值原理及唯一性。
>
> #PDE #Laplace方程 #变分法 #Green函数 #调和函数

## §1 方程的导出及定解条件的提法

**※【定义】** Laplace 方程(Laplace equation)与 Poisson 方程(Poisson equation)
对 $u=u(x_1,\ldots,x_n)$，定义 Laplace 算子(Laplacian)为 $\Delta u=\sum_{i=1}^n\partial^2_{x_i}u$。
Laplace 方程 $\Delta u=0$ (1.1)
Poisson 方程 $\Delta u=f(x_1,\ldots,x_n)$ (1.2)

其中 $f$ 为已知函数；两者都是典型的椭圆型偏微分方程。

### §1.1 方程的导出

**实例一：静电场的电势。** 
真空中静电场 $\mathbf E$ 满足 Gauss 定律和无旋条件：
$\nabla\cdot\mathbf E=\rho/\varepsilon_0$ (1.3)
$\nabla\times\mathbf E=0$ (1.4)
其中 $\rho$ 是电荷密度，$\varepsilon_0$ 是真空介电常数。
在单连通区域内可写 $\mathbf E=-\nabla u$ (1.5)，从而 $\Delta u=-\rho/\varepsilon_0$ (1.6)
无电荷区域 $\rho=0$ 时退化为 $\Delta u=0$ (1.7)。

**实例二：静态引力场的引力势。** 
对位于 $P_0$ 的质量 $m$，取 $r=|P-P_0|$；
在略去引力常数的单位制下，引力场及其势为
$\mathbf F(P)=-\dfrac{m}{r^3}(P-P_0)$ (1.8)
$u(P)=\dfrac mr,\, \mathbf F=\nabla u$ (1.9)

若质量密度为 $\rho$、分布于有界区域 $\Omega$，叠加得$u(P)=\displaystyle\iiint_\Omega\dfrac{\rho(Q)}{|P-Q|}\,dV_Q$ (1.10)
在 $\overline\Omega$ 外有 $\Delta u=0$ (1.11)；若密度满足适当 Hölder 连续性，则在 $\Omega$ 内有 $\Delta u=-4\pi\rho$ (1.12)。
其中两种情形分别描述无源区与有源区；在边界上需另讨论正则性。

**※【定义】** 调和函数(harmonic function)
若 $u\in C^2(\Omega)$ 且在 $\Omega$ 内满足 $\Delta u=0$，则称 $u$ 为调和函数。

### §1.2 定解条件

椭圆方程通常配以空间边界条件，而非时间初值条件。

**※【定义】** 第一边值问题(Dirichlet problem)
在区域 $\Omega$ 内求解 $\Delta u=0$ 或 $\Delta u=f$，给定边界值 $u|_{\partial\Omega}=g$ (1.16)
要求 $u\in C^2(\Omega)\cap C(\overline\Omega)$。
该条件称 Dirichlet 边界条件(Dirichlet boundary condition)。

**※【定义】** 第二边值问题(Neumann problem)
在 $\Omega$ 内求解相应方程，边界上给定单位外法向导数 $\partial_nu|_{\partial\Omega}=g,\, \partial_nu=\nabla u\cdot\mathbf n$ (1.17)
该条件称 Neumann 边界条件(Neumann boundary condition)，要求法向导数在边界上具有意义。

**※【定义】** 第三类边界条件(Robin boundary condition)
$\partial_nu+\sigma u=g$，其中 $\sigma$ 为给定边界函数。

**※【定义】** 外边值问题(exterior boundary-value problem)
当求解区域为有界物体外的无界区域 $Q$ 时，称为外问题；
通常还须在无穷远处附加条件。
三维 Laplace 方程常考虑 $u(P)\to0\,(|P|\to\infty)$ (1.18)

Dirichlet 外问题：$\Gamma$ 外部区域 $Q$ 内满足 Laplace 方程；在 $Q\cup\Gamma$ 上连续；衰减条件 $\lim_{ r \to \infty }u(x,y,z)=0$；给定 $u|_\Gamma=g$ (1.19)
Neumann 外问题：$\Gamma$ 外部区域 $Q$ 内满足 Laplace 方程；在 $Q\cup\Gamma$ 上连续；衰减条件 $\lim_{ r \to \infty }u(x,y,z)=0$；给定 $\partial_{\widetilde n}u|_\Gamma=g$ (1.20)
其中 $\widetilde n$ 为外部求解区域的单位外法向，故在物体表面上指向物体内部。

**※【例题】** 单位球外 Dirichlet 问题的非唯一性
在 $\{|P|>1\}\subset\mathbb R^3$ 中，$u_1(P)=1$ 和 $u_2(P)=1/|P|$ 均满足 $\Delta u=0$ 与 $u|_{|P|=1}=1$，但两者不同。若附加 (1.18)，则排除 $u_1$。因此无界区域的边界值本身不保证唯一性。

**※【性质】** Poisson 方程的叠加化简
若 $v$ 是 $\Delta v=f$ 的一个特解，令 $u=v+w$，则 $\Delta w=0$，相应边值转为 $w$ 的边值。
特解构造所需的正则性须另外保证。

## §2 变分法

### §2.1 变分问题与 Euler–Lagrange 方程

**※【定义】** 泛函(functional)与变分(variation)
泛函以函数为自变量，例如 $I[y]=\int_a^b F(x,y(x),y'(x))\,dx$ (2.3)。
在端点固定条件 $y(a)=y_*,\ y(b)=y^*$ (2.4) 下，取扰动 $y+\varepsilon\eta$，其中 $\eta(a)=\eta(b)=0$；
一阶变分为 $\delta I[y;\eta]=\left.\dfrac{d}{d\varepsilon}I[y+\varepsilon\eta]\right|_{\varepsilon=0}=\displaystyle\int_a^b(F_y\eta+F_{y'}\eta')\,dx$ (2.5)

准确地说，以上等式描述一阶变分，不是有限增量的精确等式。

#### 一、一元函数情形

**※【引理】** 一元 Euler–Lagrange 方程(Euler–Lagrange equation, E–L equation)（引理 6.1）
设 $F$ 足够光滑，$y$ 为固定端点约束下泛函 $I[y]$ 的光滑局部极值函数，
则 $F_y-\dfrac{d}{dx}F_{y'}=0$ (2.6)

**证明** 
令 $\delta y=\varepsilon\eta$ (2.7)，其中 $\eta(a)=\eta(b)=0$ (2.8)。
极值条件给出 $\delta I[y;\eta]=0$，即 $\displaystyle\int_a^b(F_y\eta+F_{y'}\eta')\,dx=0$ (2.10)
分部积分并消去端点项，得 $\int_a^b[F_y-(d/dx)F_{y'}]\eta\,dx=0$。
由变分基本引理及 $\eta$ 的任意性得到 (2.6)。

#### 二、多元函数情形

设 $u=u(x_1,\ldots,x_n)$，$\Omega\subset\mathbb R^n$，定义 $I[u]=\displaystyle\int_\Omega F(x,u,\nabla u)\,dx$ (2.11)
并固定 $u|_{\partial\Omega}=g$ (2.12)。

**※【引理】** 多元 Euler–Lagrange 方程（引理 6.2）
若光滑函数 $u$ 使 (2.11) 在固定边界值约束下取得局部极值，
则 $F_u-\displaystyle\sum_{i=1}^n\partial_{x_i}(F_{u_{x_i}})=0$ (2.13)

**证明** 
取 $u+\varepsilon\eta$，$\eta|_{\partial\Omega}=0$ (2.14)。一阶变分为 $0=\displaystyle\int_\Omega\left(F_u\eta+\sum_iF_{u_{x_i}}\eta_{x_i}\right)dx$ (2.15)
用散度定理分部积分，边界项因 $\eta=0$ 消失，得到 $0=\displaystyle\int_\Omega\eta\left[F_u-\sum_i\partial_{x_i}(F_{u_{x_i}})\right]dx$ (2.16)

由 $\eta$ 任意得 (2.13)。对 $F=\tfrac12|\nabla u|^2$，相应 E–L 方程即 $\Delta u=0$。
多个未知函数或含高阶导数的泛函，也可类似建立方程组或高阶 E–L 方程。

#### 三、端点值可变的情形

**※【定义】** 自然边界条件(natural boundary condition)
若 $y(a)=y_0$ 固定，而 $y(b)$ 自由 (2.18)，则令 $\eta(a)=0$ 而允许 $\eta(b)$ 任意。
对一阶变分分部积分：$0=\left[F_{y'}\eta\right]_a^b+\displaystyle\int_a^b\left(F_y-\dfrac{d}{dx}F_{y'}\right)\eta\,dx$ (2.20)

由内部 E–L 方程和 $\eta(b)$ 的任意性，得到 $F_{y'}(b)=0$ (2.21)

**※【引理】** 含边界积分的自然边界条件（引理 6.3）

在二维光滑区域 $\Omega$ 上，令边界按正向以弧长 $s$ 参数化，
考虑 $I[u]=\displaystyle\iint_\Omega F(x,y,u,u_x,u_y)\,dx\,dy+\int_{\partial\Omega}G(s,u,u_s)\,ds$ (2.22)
若边界上的 $u$ 自由变化，并且边界是闭合光滑曲线，则局部极值函数在内部满足 $F_u-\partial_xF_{u_x}-\partial_yF_{u_y}=0$ (2.23)

且边界上满足 $F_{u_x}\dfrac{dy}{ds}-F_{u_y}\dfrac{dx}{ds}+G_u-\dfrac{d}{ds}G_{u_s}=0$ (2.24)

**推导依据** 内部变分分部积分给出边界项 $\int_{\partial\Omega}(F_{u_x}n_x+F_{u_y}n_y)\eta\,ds$；因正向曲线的外法向为 $(dy/ds,-dx/ds)$，再对 $G_{u_s}\eta_s$ 沿闭曲线分部积分，即得到 (2.24)。

**※【例题】** 由能量泛函导出第三类边界条件
取 $F=u_x^2+u_y^2$、$G=\sigma u^2$ (2.25)，其中 $\sigma$ 在边界上已知，则内部 E–L 方程为 $\Delta u=0$ (2.26)
自然边界条件为 $\partial_nu+\sigma u=0$ (2.27) 其中 $\partial_nu=u_x\,dy/ds-u_y\,dx/ds$。

## §3 调和函数

### §3.1 Green 公式

**※【定理】** Gauss 散度公式(Gauss divergence theorem)
设 $\Omega\subset\mathbb R^3$ 为有界区域，边界 $\Gamma=\partial\Omega$ 分片光滑并取外法向 $\mathbf n=(n_x,n_y,n_z)$；
若 $\mathbf F=(P,Q,R)$ 足够光滑，则 $\displaystyle\iiint_\Omega(P_x+Q_y+R_z)\,dV=\iint_\Gamma(Pn_x+Qn_y+Rn_z)\,dS$ (3.1)
其中 $\mathbf n=(\cos(n,x),\cos(n,y),\cos(n,z))$ (3.2)。

**※【定理】** Green 第一恒等式(Green's first identity)
若 $u,v$ 有足够的内部二阶正则性和边界迹，则 $\displaystyle\int_\Omega u\Delta v\,dV=\int_\Gamma u\partial_nv\,dS-\int_\Omega\nabla u\cdot\nabla v\,dV$ (3.3)

**证明** 将 $\mathbf F=u\nabla v$ 代入 (3.1)，由 $\nabla\cdot(u\nabla v)=\nabla u\cdot\nabla v+u\Delta v$ 得出。

**※【定理】** Green 第二恒等式(Green's second identity)
在 Green 第一恒等式中交换 $u,v$ 并作差，得到 $\displaystyle\int_\Omega(u\Delta v-v\Delta u)\,dV=\int_\Gamma(u\partial_nv-v\partial_nu)\,dS$ (3.5)

### §3.2 基本积分公式

设 $P_0\in\Omega\subset\mathbb R^3$，$r=|P-P_0|$。
函数 $1/r$ 在 $P\ne P_0$ 时满足 $\Delta_P(1/r)=0$，称为三维 Laplace 方程的基本解(fundamental solution)的未归一化形式；按 $-\Delta$ 的归一化基本解为 $1/(4\pi r)$。

**※【定理】** 三维调和函数的基本积分公式
若 $u$ 在 $\Omega$ 内调和、在 $\overline\Omega$ 上具有适当的一阶正则性，且 $\Gamma=\partial\Omega$ 充分光滑，则对 $P_0\in\Omega$，

$u(P_0)=-\dfrac1{4\pi}\displaystyle\iint_\Gamma\left[u(P)\partial_n\left(\dfrac1{|P-P_0|}\right)-\dfrac1{|P-P_0|}\partial_nu(P)\right]dS_P$ (3.12)

**证明** 
$v=\frac{1}{r_{P_{0}P}}=((x-x_{0})^{2}+(y-y_{0})^{2}+(z-z_{0})^{2})^{-1/2}$.
$\iiint_{\Omega\setminus B_{\varepsilon}}\left( u\triangle\left( \frac{1}{r} \right) -\frac{1}{r}\triangle u\right)dV=\iint_{\Gamma \cup \partial B_{\varepsilon}}\left[ u\frac{ \partial (1/r) }{ \partial n }-\frac{1}{r}\frac{ \partial u }{ \partial n } \right]dS$.
$0=\iiint_{\Omega\setminus B_{\varepsilon}}\left( u\triangle\left( \frac{1}{r} \right) -\frac{1}{r}\triangle u\right)dV=\iint_{\Gamma}\left[ u\frac{ \partial (1/r) }{ \partial n }-\frac{1}{r}\frac{ \partial u }{ \partial n } \right]dS+\iint_{\partial B_{\varepsilon}}\left[ u\frac{ \partial (1/r) }{ \partial n }-\frac{1}{r}\frac{ \partial u }{ \partial n } \right]dS$.
在穿孔区域 $\Omega_\varepsilon=\Omega\setminus\overline{B_\varepsilon(P_0)}$ 对 $u$ 和 $v=1/r$ 应用 Green 第二恒等式。
两者在该区域均调和，故体积分为零。
内球面外法向指向球心，于是 $\partial_n(1/r)=1/\varepsilon^2\,\text{于 }\partial B_\varepsilon(P_0)$。
由球面积 $4\pi\varepsilon^2$ 和 $u$ 的连续性，$\displaystyle\int_{\partial B_\varepsilon}u\,\partial_n(1/r)\,dS\longrightarrow4\pi u(P_0)$ (3.10)
同时 $\left|\int_{\partial B_\varepsilon}(1/r)\partial_nu\,dS\right|\le4\pi\varepsilon\sup|\nabla u|\to0$ (3.11)。令 $\varepsilon\to0$，移项得到 (3.12)。


**※【性质】** 基本积分公式的点位关系
当 $P_0$ 位于外部、光滑边界、内部时，边界积分依次为
$\displaystyle\iint_\Gamma\left[u\partial_n(1/r)-(1/r)\partial_nu\right]dS=\begin{cases}0,&P_0\notin\overline\Omega,\\-2\pi u(P_0),&P_0\in\Gamma,\\-4\pi u(P_0),&P_0\in\Omega.\end{cases}$ (3.13)

边界系数 $-2\pi$ 需要边界在 $P_0$ 光滑及适当的极限解释；
一般棱角点的系数与立体角有关，不能直接套用。

**※【性质】** Poisson 方程的基本积分公式
若 $\Delta u=f$ 且满足相应正则性，则
$u(P_0)=-\dfrac1{4\pi}\displaystyle\iint_\Gamma\left[u\partial_n(1/r)-(1/r)\partial_nu\right]dS-\dfrac1{4\pi}\iiint_\Omega\dfrac{f(P)}{|P-P_0|}\,dV_P$ (3.15)

因此，若 $f$ 足够正则，$v(P_0)=-\dfrac1{4\pi}\displaystyle\iiint_\Omega\dfrac{f(P)}{|P-P_0|}\,dV_P$ (3.16) 是 $\Delta v=f$ 的一个特解。


### §3.3 基本性质

**※【定理】** 调和函数的零总法向通量（定理 6.2）
设 $u$ 在有界区域 $\Omega$ 内调和、在边界具有适当正则性，则 $\displaystyle\iint_\Gamma\partial_nu\,dS=0$ (3.17)

**证明** 
由 Gauss 公式，左端等于 $\int_\Omega\Delta u\,dV=0$；也可在 Green 第二恒等式中取一个函数为 $1$。

**※【推论】** Neumann 内问题可解的必要条件（推论 6.1）
若 $\Delta u=0$ 于 $\Omega$，$\partial_nu|_\Gamma=f$，则必须满足 $\displaystyle\iint_\Gamma f\,dS=0$。
注意这是必要条件，不在此处直接断言充分性。对一般 $\Delta u=h$，相容条件为 $\int_\Gamma f\,dS=\int_\Omega h\,dV$。

**※【定理】** 调和函数的球面平均值公式(mean-value property)（定理 6.3）
设 $u$ 在三维区域 $\Omega$ 内调和，且闭球 $\overline{B_a(P_0)}\subset\Omega$，则
$u(P_0)=\dfrac1{4\pi a^2}\displaystyle\iint_{\partial B_a(P_0)}u(P)\,dS_P$ (3.18)

**证明** 
把$u(P_0)=-\dfrac1{4\pi}\displaystyle\iint_\Gamma[u(P)\partial_n\left(\dfrac1{|P-P_0|}\right)-\dfrac1{|P-P_0|}\partial_nu(P)]dS_P$  (3.12) 应用于 $B_a(P_0)$：在球面上 $r=a$，$\partial_n(1/r)=-1/a^2$；由 (3.17)，$\int_{\partial B_a}\partial_nu\,dS=0$，故 (3.12) 化为 (3.18)。若闭球与原区域边界相切但 $u$ 连续到该球面，可先对半径小于 $a$ 的球使用公式，再令半径趋向 $a$。

### §3.4 极值原理

**※【定理】** 调和函数的极值原理(maximum principle)（定理 6.4）
若 $\Omega$ 连通，$u$ 在 $\Omega$ 内调和且非恒定，则 $u$ 不可能在 $\Omega$ 内的点达到整个区域上的上确界或下确界。若 $\Omega$ 有界且 $u\in C(\overline\Omega)$，则最大值和最小值在边界上取得。

**证明** 
设 $u(P_0)=m=\sup_\Omega u$。任取 $\overline{B_r(P_0)}\subset\Omega$，由球面平均值公式，$m=\dfrac1{4\pi r^2}\displaystyle\int_{\partial B_r(P_0)}u\,dS$。
由于球面上 $u\le m$，平均值等于 $m$ 迫使每一点均为 $m$；
对所有更小半径亦如此，因此 $u=m$ 在一整个小球上成立。
再由连通区域内的有限重叠球链，将常值性质传播到任意点，得 $u\equiv m$，矛盾。
对最小值应用于 $-u$ 即可。

**※【推论】** 有界区域的边界取极值（推论 6.2）
若 $u\in C(\overline\Omega)$、在有界 $\Omega$ 内调和，则 $\max_{\overline\Omega}u=\max_{\partial\Omega}u$，$\min_{\overline\Omega}u=\min_{\partial\Omega}u$。

**※【推论】** 比较原理(comparison principle)（推论 6.3）
若 $u,v\in C(\overline\Omega)$ 均在有界 $\Omega$ 内调和，且 $u\le v$ 于 $\partial\Omega$，则 $u\le v$ 于 $\Omega$；
若 $\Omega$ 连通，且某内点处 $u=v$，则 $u\equiv v$。

### §3.5 Laplace 方程第一边值问题解的唯一性和稳定性

**※【定理】** Dirichlet 内问题的唯一性与稳定性（定理 6.5）
设 $\Omega$ 为有界区域，$u\in C^2(\Omega)\cap C(\overline\Omega)$ 满足 $\Delta u=0\, x\in\Omega,\, u|_{\partial\Omega}=g$ (3.23) 
如果解存在，则唯一；对应两组边界数据 $g_1,g_2$ 的解 $u_1,u_2$ 满足 $\|u_1-u_2\|_{L^\infty(\overline\Omega)}\le\|g_1-g_2\|_{L^\infty(\partial\Omega)}$ (3.25)，即存在稳定依赖性。

**证明** 
两解差 $w=u_1-u_2$ 调和；相同边界数据给出 $w=0$ 于边界，极值原理推出 $w=0$。
对不同边界数据，由极值原理用于 $w$ 与 $-w$，得 $\sup_\Omega|w|\le\sup_{\partial\Omega}|g_1-g_2|$，从而得到稳定性。

**※【定理】** 三维 Dirichlet 外问题的唯一性与稳定性（定理 6.6）
设 $\Omega$ 是有界障碍物外的连通区域，$\Delta u=0,\,u|_{\partial\Omega}=g,\,u(P)\to0$（$|P|\to\infty$） (3.26)。
如解存在，则唯一；两解之差满足与内问题相应的边界数据最大范数控制。

**证明** 
设 $w=u_1-u_2$，相同边值时 $w=0$ 于物体表面且 $w\to0$ 于无穷远。
在半径 $R$ 的截断外区域应用极值原理：$\sup|w|$ 不超过物体表面的 $0$ 和外球面上的 $\sup|w|$。
令 $R\to\infty$ 即得 $w=0$。对不同边值同理得到稳定性。

## §4 Green 函数

### §4.1 引进 Green 函数的动机及其基本性质

对于三维 Dirichlet 问题 $\Delta u=0$ 于 $\Omega$、$u|_\Gamma=f$ (4.2)–(4.3)，基本积分公式 (3.12) 同时涉及未知的 $\partial_nu$，无法直接利用已知边值求解。引入 Green 函数以消去这一未知项。

**※【定义】** Dirichlet Green 函数(Green function)
固定 $P_0\in\Omega$，设 $g(P,P_0)$ 关于 $P$ 在 $\Omega$ 内调和，且 $g(P,P_0)|_\Gamma=\dfrac1{4\pi|P-P_0|}$ (4.4)
定义 $G(P,P_0)=\dfrac1{4\pi|P-P_0|}-g(P,P_0)$ (4.6)
于是 $G|_\Gamma=0$，且对 $P\ne P_0$ 有 $\Delta_PG=0$；在分布意义下满足 $-\Delta_PG(P,P_0)=\delta_{P_0}(P)$。

**※【定理】** Green 函数的边界积分表示
在 Green 函数存在且满足相应正则性的条件下，对调和函数 $u$，
$u(P_0)=\displaystyle\iint_\Gamma\left[G(P,P_0)\partial_nu(P)-u(P)\partial_nG(P,P_0)\right]dS_P$ (4.5)
从 $G|_\Gamma=0$ 得到 $u(P_0)=-\displaystyle\iint_\Gamma f(P)\partial_{n_P}G(P,P_0)\,dS_P$ (4.7)

**证明** 
设 $g$ 为上述调和修正项，则由 Green 第二恒等式 $\int_\Gamma(g\partial_nu-u\partial_ng)dS=0$。
将该恒等式与 (3.12) 组合，并以 $G=(4\pi r)^{-1}-g$ 代入即得 (4.5)。边界上 $G=0$，故得 (4.7)。

**※【性质】** Green 函数的基本性质（性质 6.1–6.5）
对于三维有界连通、边界足够规则且 Dirichlet Green 函数存在的区域：
1. **奇性：** 除 $P=P_0$ 外 $G$ 关于 $P$ 调和；当 $P\to P_0$ 时，其主奇性为 $1/(4\pi|P-P_0|)$（性质 6.1）。
2. **边值：** $G(P,P_0)=0$，$P\in\Gamma$（性质 6.2）。
3. **正性及上界：** $0<G(P,P_0)<1/(4\pi|P-P_0|)$，$P\in\Omega\setminus\{P_0\}$（性质 6.3）。
4. **对称性：** $G(P_1,P_2)=G(P_2,P_1)$（性质 6.4）。
5. **边界通量：** $\displaystyle\iint_\Gamma\partial_{n_P}G(P,P_0)\,dS_P=-1$（性质 6.5）。

总之，我们其实是要求 $\begin{cases}-\triangle_{P}G(P,P_{0})=\delta_{P_{0}}P & P\in B_{R} \\  G(P,P_{0})=0 & P\in \partial B_{R}\end{cases}$.

### §x 补充
#### x.1 Green 函数的引入

**1. Dirichlet 边值问题**
设 $\Omega\subset\mathbb R^3$ 为有界区域，$\Gamma=\partial\Omega$，求解 $\begin{cases}\Delta u=0,&P\in\Omega,\\  u|_\Gamma=f.  \end{cases}$
目标是仅利用已知边界数据 $f$，确定任意内点 $P_0\in\Omega$ 处的 $u(P_0)$。

**2. 利用 Green 第二公式确定对 $G$ 的要求**
Green 第二公式为 $\int_\Omega(u\Delta G-G\Delta u),dV  =\int_\Gamma(u\partial_nG-G\partial_nu),dS.$
为了提取 $u(P_0)$，同时消去未知的边界导数 $\partial_nu$，要求
$\begin{cases}  -\Delta_PG(P,P_0)=\delta_{P_0}(P),&P\in\Omega,\\  G(P,P_0)|_\Gamma=0.  \end{cases}$.
其中第一个条件用于提取 $u(P_0)$，第二个条件用于消去 $\partial_nu$。
由 Green 第二公式（严格推导需避开 $P_0$ 处的奇点）得到
$u(P_0)=-\int_\Gamma f(P)\partial_{n_P}G(P,P_0),dS_P$.

因此，**只要求出 Green 函数，就能将原 PDE 边值问题转化为积分问题。**

**3. 利用基本解构造 Green 函数**

三维 Laplace 算子的基本解为 $\Phi(P,P_0)=\frac1{4\pi|P-P_0|},$
满足$-\Delta_P\Phi=\delta_{P_0},$ 但通常不满足 $\Phi|_\Gamma=0$。

因此构造 $G(P,P_0)=\Phi(P,P_0)-g(P,P_0),$
要求修正函数 $g$ 满足 $\begin{cases}\Delta_Pg=0,&P\in\Omega,\\g|_\Gamma=\Phi|_\Gamma.\end{cases}$
这样既保留基本解的点源奇性，又满足零边界条件。

#### x.2 镜像法：球上的 Green 函数

**1. 构造的合理性**
考虑球形区域 $\Omega=B_R(0)$，真实源点 $P_0\in B_R(0)$，记 $r_0=|P_0|\ne0$。
因为 $\Delta_P\frac1{|P-P_1|}=0,\, P\ne P_1$, 
所以只要将镜像点 $P_1$ 放在球外，函数 $g(P,P_0)=\frac{k}{4\pi|P-P_1|}$ 就自动满足 $\Delta_Pg=0$。

剩余任务是确定 $P_1,k$，使其满足边界条件 $g(Q,P_0)=\Phi(Q,P_0),\, |Q|=R$.
即 $|Q-P_1|=k|Q-P_0|,\,\forall Q\in\partial B_R$.

**2. 确定镜像点及其强度**

利用球面的对称性，设 $P_1=\lambda P_0$。

由距离平方公式，
$|Q-\lambda P_0|^2  =R^2-2\lambda Q\cdot P_0+\lambda^2r_0^2$,
$k^2|Q-P_0|^2  =k^2(R^2-2Q\cdot P_0+r_0^2)$.

由于等式对所有 $|Q|=R$ 成立，比较系数得到 $\lambda=k^2,\,(\lambda-1)(\lambda r_0^2-R^2)=0$.
排除 $\lambda=1$，得到 $P_1=\frac{R^2}{r_0^2}P_0,\,k=\frac R{r_0}$.

此时 $|P_1|=R^2/r_0>R$，镜像点确实位于球外。

**3. 得到 Green 函数**

由此构造 $G(P,P_0)=\frac1{4\pi}  \left(  \frac1{|P-P_0|}  -\frac R{r_0}\frac1{|P-P_1|}  \right)$.

该函数满足：
- $-\Delta_PG=\delta_{P_0}$：镜像源位于区域外，不引入新的内部奇点；
- $G|_{\partial B_R}=0$：球面反演保证两项势在边界上完全抵消。
由 Dirichlet 问题的唯一性，构造出的 $g$ 就是所需的调和修正函数。

特别地，当 $P_0=0$ 时，取极限得到 $G(P,0)=\frac1{4\pi}(\frac1{|P|}-\frac1R)$。

### §4.2 镜像法

**※【定义】** 镜像法(method of images)
利用边界的对称性，在求解区域外设置虚拟源，使其势与真实源的势在 Dirichlet 边界上相互抵消，从而直接构造 Green 函数。

#### 一、球上的 Green 函数与 Poisson 公式

设 $B_R=\{P\in\mathbb R^3:|P|<R\}$，固定源点 $P_0\in B_R\setminus\{0\}$，$r_0=|P_0|$。
其关于球面的反演点(inversion point)为 $P_1=(R^2/r_0^2)P_0$，于是 $|P_0||P_1|=R^2$ (4.9)

对任意 $Q\in\partial B_R$，相似三角形给出 $|Q-P_1|=\dfrac R{r_0}|Q-P_0|$ (4.10)
因此取镜像电荷强度 $-R/r_0$，
得到 Green 函数 $G(P,P_0)=\dfrac1{4\pi}\left(\dfrac1{|P-P_0|}-\dfrac R{r_0}\dfrac1{|P-P_1|}\right)$ (4.11)

当 $P_0=0$ 时按极限理解，$G(P,0)=(4\pi)^{-1}(1/|P|-1/R)$。

令 $u|_{\partial B_R}=f$ (4.12)。
在 $P\in\partial B_R$ 上，记 $r_0=|P_0|$、$\cos\gamma=P\cdot P_0/(Rr_0)$（$r_0>0$），直接对 (4.11) 求外法向导数，得到 $\partial_{n_P}G(P,P_0)=-\dfrac1{4\pi R}\dfrac{R^2-r_0^2}{|P-P_0|^3}$。

由 (4.7) 导出球上的 Poisson 公式：$u(P_0)=\dfrac1{4\pi R}\displaystyle\iint_{\partial B_R}\dfrac{R^2-|P_0|^2}{|P-P_0|^3}f(P)\,dS_P$ (4.13)

若用球坐标 $P_0=(r_0,\theta_0,\varphi_0)$、$P=(R,\theta,\varphi)$，则
$u(r_0,\theta_0,\varphi_0)=\dfrac R{4\pi}\displaystyle\int_0^\pi\int_0^{2\pi}\dfrac{(R^2-r_0^2)f(R,\theta,\varphi)\sin\theta}{(R^2+r_0^2-2Rr_0\cos\gamma)^{3/2}}\,d\varphi\,d\theta$ (4.14)
其中 $\cos\gamma=\cos\theta\cos\theta_0+\sin\theta\sin\theta_0\cos(\varphi-\varphi_0)$。

#### 二、半空间上的 Green 函数与 Poisson 公式

在上半空间 $H=\{(x,y,z):z>0\}$，给定边值 $u(x,y,0)=f(x,y)$。
固定 $P_0=(x_0,y_0,z_0)$，$z_0>0$，其关于平面 $z=0$ 的镜像点为 $P_0^*=(x_0,y_0,-z_0)$。

Green 函数为 $G(P,P_0)=\dfrac1{4\pi}\left(\dfrac1{|P-P_0|}-\dfrac1{|P-P_0^*|}\right)$ (4.15)

因为 $H$ 在 $z=0$ 的外法向为 $-\mathbf e_z$，故 $\partial_n=-\partial_z$。
在足以使无穷远截断边界项消失的增长或衰减条件下，得到
$u(x_0,y_0,z_0)=\dfrac{z_0}{2\pi}\displaystyle\iint_{\mathbb R^2}\dfrac{f(x,y)}{[(x-x_0)^2+(y-y_0)^2+z_0^2]^{3/2}}\,dx\,dy$ (4.16)

#### 三、圆上的 Green 函数与 Poisson 公式

考虑圆盘 $D_R=\{(x,y):x^2+y^2<R^2\}$ 上的二维问题 $\Delta u=0\quad x\in D_R,\, u|_{\partial D_R}=f(\theta)$ (4.17)–(4.18)

二维基本解为 $\Phi(P,P_0)=(2\pi)^{-1}\ln(1/|P-P_0|)$。
若 $r_0=|P_0|>0$，令 $P_1=(R^2/r_0^2)P_0$，则 Green 函数为
$G(P,P_0)=\dfrac1{2\pi}\left(\ln\dfrac1{|P-P_0|}-\ln\dfrac R{r_0|P-P_1|}\right)$。

在圆周 $r=R$ 求外法向导数，得到 $\partial_nG=-\dfrac1{2\pi R}\dfrac{R^2-r_0^2}{R^2+r_0^2-2Rr_0\cos(\theta-\theta_0)}$。

因此圆盘上的 Poisson 公式为
$u(r_0,\theta_0)=\dfrac1{2\pi}\displaystyle\int_0^{2\pi}\dfrac{(R^2-r_0^2)f(\theta)}{R^2+r_0^2-2Rr_0\cos(\theta-\theta_0)}\,d\theta$ (4.19)

源点位于圆心时按极限理解，$u(0)=\frac1{2\pi}\int_0^{2\pi}f(\theta)d\theta$。

### §4.3 解的验证

**※【定理】** 圆盘 Poisson 公式满足 Dirichlet 问题
若 $f$ 是圆周上的连续 $2\pi$-周期函数，则 (4.19) 定义的 $u$ 在圆盘内调和，并且连续延拓到边界时满足 $u(R,\theta)=f(\theta)$。

**证明** 
对每个固定的边界角 $\theta$，Poisson 核关于内部点 $(r_0,\theta_0)$ 调和；在圆盘任意紧子集上一致光滑，因此可将 Laplace 算子移入积分，得到 $\Delta u=0$。

为证边值，令 $\varphi=\theta-\theta_0$，并记 $K_{r_0}(\varphi)=\dfrac{R^2-r_0^2}{R^2-2Rr_0\cos\varphi+r_0^2}\ge0$。
利用核的归一化性质 $\frac1{2\pi}\int_{-\pi}^\pi K_{r_0}(\varphi)d\varphi=1$，可将误差写为
$u(r_0,\theta_0)-f(\theta_*)=\dfrac1{2\pi}\displaystyle\int_{-\pi}^\pi K_{r_0}(\varphi)[f(\varphi+\theta_0)-f(\theta_*)]\,d\varphi$ (4.21)
其中 $(r_0,\theta_0)\to(R,\theta_*)$。

任取 $\varepsilon>0$，由 $f$ 的一致连续性，选 $\delta>0$ 使得 $|\varphi|<\delta$、$\theta_0$ 接近 $\theta_*$ 时，括号绝对值小于 $\varepsilon/2$。
内段 $|\varphi|<\delta$ 的积分误差因核非负、总积分为 $1$ 而不超过 $\varepsilon/2$。
外段 $\delta\le|\varphi|\le\pi$ 上，$R^2-2Rr_0\cos\varphi+r_0^2\ge4Rr_0\sin^2(\delta/2)$，而分子 $R^2-r_0^2\to0$；故两段外侧积分均趋于零。
因此 $u(r_0,\theta_0)\to f(\theta_*)$，完成验证。

## §5 调和函数

**※【定理】** 调和函数的可去奇点定理(removable singularity theorem)（定理 6.7）
设 $u$ 在三维点 $Q$ 的某邻域内除 $Q$ 外调和，且 $\lim_{P\to Q}|P-Q|u(P)=0$ (5.1)
则可在 $Q$ 处重新定义 $u(Q)$，使其在整个邻域中调和。

**证明** 
取 $\overline{B_R(Q)}$ 包含于该邻域，以 $u|_{\partial B_R}$ 为边界数据，利用球的 Poisson 公式构造调和函数 $\widetilde u$。
令 $v=u-\widetilde u$，则 $v=0$ 于 $\partial B_R$，且 $|P-Q|v(P)\to0$ (5.2)。

对任意 $\varepsilon>0$ 构造 $v_\varepsilon(P)=\varepsilon\left(\dfrac1{|P-Q|}-\dfrac1R\right)$ (5.4)

它在穿孔球内调和，外球面上为零。
由 $r|v|\to0$，可选足够小的 $\delta$，使得在内球面 $\partial B_\delta$ 上 $|v|\le v_\varepsilon$；在外球面亦成立。

![[Pasted image 20261223135546.png|300]]

对球壳应用极值原理于 $v-v_\varepsilon$ 和 $-v-v_\varepsilon$，得到 $|v(P)|\le v_\varepsilon(P)$ (5.5)
对固定 $P\ne Q$ 令 $\varepsilon\to0$，得 $v(P)=0$。于是 $u=\widetilde u$ 于穿孔球，令 $u(Q)=\widetilde u(Q)$ 即可。


**※【定理】** 调和函数的解析性(analyticity)（定理 6.8）
若 $u$ 在 $\Omega$ 内调和，则 $u$ 关于所有空间变量在 $\Omega$ 内是实解析函数(real-analytic function)。
（在 $\Omega$ 中是关于对所有变量的解析函数）

**证明** 
任取 $P_*\in\Omega$，以它为中心取闭球 $\overline{B_R(P_*)}\subset\Omega$。
由球 Poisson 公式，内部点 $P_0$ 处 $u(P_0)=\dfrac1{4\pi R}\displaystyle\int_{\partial B_R(P_*)}\dfrac{R^2-|P_0-P_*|^2}{|P-P_0|^3}u(P)\,dS_P$ (5.6)
平移令 $P_*=0$。
当 $P_0$ 在原点充分小的邻域时，分母 $|P-P_0|^{-3}$ 可通过二项式级数展开为 $P_0$ 坐标的幂级数；
在该邻域内对所有 $P\in\partial B_R$ 一致收敛。
故可以逐项积分，得到 $u(P_0)$ 在 $P_0=0$ 处的收敛幂级数。
由于中心任意，$u$ 在 $\Omega$ 内实解析。

**※【定理】** Harnack 第一定理(Harnack's first theorem)：调和函数序列的一致收敛（定理 6.9）
设 $\Omega$ 为有界区域，每个 $u_k$ 在 $\Omega$ 内调和且在 $\overline\Omega$ 上连续。
如果 $u_k|_{\partial\Omega}$ 在边界上一致收敛，则 $u_k$ 在 $\overline\Omega$ 上一致收敛，并且极限函数在 $\Omega$ 内调和。

**证明** 
对 $u_n-u_m$ 应用极值原理：$\displaystyle\sup_{\overline\Omega}|u_n-u_m|\le\sup_{\partial\Omega}|u_n-u_m|$。
边界一致收敛使右边趋于零，故 $\{u_k\}$ 在闭包上一致 Cauchy，极限为连续函数 $u$。
任取闭球 $\overline B\subset\Omega$，每个 $u_k$ 在球内由 Poisson 公式表示；
利用边界上一致收敛，可以在 Poisson 积分中取极限，得到 $u$ 同样由 Poisson 核表示，所以 $u$ 在球内调和。
球任意，故极限 $u$ 在整个 $\Omega$ 内调和。

**※【性质】** Harnack 不等式(Harnack inequality)(5.11)
设 $u\ge0$ 在三维球 $B_R(P)$ 内调和，$Q\in B_R(P)$ 且 $r=|Q-P|<R$，
则 $\dfrac{R(R-r)}{(R+r)^2}u(P)\le u(Q)\le\dfrac{R(R+r)}{(R-r)^2}u(P)$ (5.11)

**推导依据** 
球 Poisson 核中的距离满足 $R-r\le|Q-M|\le R+r$，
因此 $\dfrac{R^2-r^2}{(R+r)^3}\le\dfrac{R^2-r^2}{|Q-M|^3}\le\dfrac{R^2-r^2}{(R-r)^3}$。

对非负的 $u(M)$ 积分，并以平均值公式 $\int_{\partial B_R}u\,dS=4\pi R^2u(P)$ 代入，即得 (5.11)。

**※【定理】** Harnack 第二定理(Harnack's second theorem)：单调调和函数列（定理 6.10）
设 $\Omega$ 为连通区域，$\{u_k\}$ 是在 $\Omega$ 上单调不减的调和函数序列。
若该序列在 $\Omega$ 某一点 $P$ 处收敛到有限值，则它在整个 $\Omega$ 上收敛于调和函数 $u$，且在 $\Omega$ 的每个紧子集上一致收敛。

**证明** 
记 $v_k=u_k-u_{k-1}\ge0$（$k\ge2$），仍为调和函数。
取 $\overline{B_R(P)}\subset\Omega$，由 (5.11)，当 $Q\in\overline{B_{R/2}(P)}$ 时有统一常数 $C_R$，使 $0\le v_k(Q)\le C_Rv_k(P)$。
于是对 $n>m$，$0\le u_n(Q)-u_m(Q)=\displaystyle\sum_{k=m+1}^nv_k(Q)\le C_R[u_n(P)-u_m(P)]$。

因 $u_k(P)$ 收敛，右端一致趋零，故 $u_k$ 在 $\overline{B_{R/2}(P)}$ 一致收敛。
由 Harnack 第一定理的局部版本，其极限调和。
利用连通区域内的有限重叠球链，将这一结论传到任意点；再通过紧集的有限球覆盖得到局部一致收敛。
原文在此处写 $|u_k(Q)|$ 的一致收敛，应理解为序列 $u_k(Q)$ 的一致收敛，而非绝对值序列。

**※【定理】** 正调和函数的紧集上下界比较（定理 6.11）
设 $u\ge0$ 在连通区域 $\Omega$ 内调和。对任意非空紧集 $K\Subset\Omega$，
存在仅依赖 $K$ 与 $\Omega$ 的常数 $C>0$，使 $\max_Ku\le C\min_Ku$ (5.13)

**证明** 
设 $d=\operatorname{dist}(K,\partial\Omega)>0$（无界或无边界情形可改为选定有限的局部半径）。
在任意包含于 $\Omega$ 的球 $B_R(P)$ 上，若 $|Q-P|\le R/2$，由 (5.11)，$\dfrac29u(P)\le u(Q)\le6u(P)$ (5.14)

从而同一半径 $R/2$ 子球内任意两点的函数值之比至多为 $27$ (5.15)。由于 $\Omega$ 连通，任意连接 $K$ 上两点的路径可通过有限条重叠小球链连接；将局部比较沿链相乘，得到 $u(X)\le Cu(Y)$。对 $X$ 为最大值点、$Y$ 为最小值点即得结论。
原文简单写为 $C=27^m$，严格证明还需确保相关覆盖球之间可以组成相交的连接链，不能只根据“有限覆盖”直接推出。

## §6 强极值原理

### §6.1 强极值原理

**※【定理6.12】** 边界点强极值原理 (Hopf 边界点引理的球域形式)
设 $u\in C(\overline{B_R})\cap C^2(B_R)$ 在开球中调和，
$P_0\in\partial B_R$，且每个球内点 $P$ 均满足 $u(P)>u(P_0)$ (6.1)。
若在 $P_0$ 处沿一个与内法向成锐角的方向 $\gamma$ 的单侧方向导数存在，则 $\partial_\gamma u(P_0)>0$ (6.2)

**证明** 
令球心为原点，构造障碍函数 $v(P)=e^{-a|P|^2}-e^{-aR^2},\, a>6/R^2$ (6.3)
在球壳 $A=\{R/2<|P|<R\}$ 内，$\Delta v=(-6a+4a^2|P|^2)e^{-a|P|^2}>0$。
球面 $|P|=R$ 上 $v=0$，且 $v$ 沿任何向内并与内法向成锐角的方向有正方向导数。
取充分小的 $\varepsilon>0$，令 $w=u-u(P_0)-\varepsilon v$ (6.5)
由于球内 $u>u(P_0)$，内球面 $|P|=R/2$ 上可使 $w>0$；外球面上 $w=u-u(P_0)\ge0$。
又 $\Delta w=-\varepsilon\Delta v<0$，故由极小值原理 $w\ge0$ 于球壳。
特别在 $P_0$ 有 $w(P_0)=0$；沿向内方向的单侧导数满足 $\partial_\gamma w(P_0)\ge0$。
因此 $\partial_\gamma u(P_0)\ge\varepsilon\partial_\gamma v(P_0)>0$。

**※【定理】** 一般区域的边界点法向导数符号（定理 6.13）
设连通区域 $\Omega$ 满足内切球条件：每个边界点处有完全置于 $\Omega$ 的切球。
若非恒定调和函数 $u$ 连续到边界，并于 $P_0\in\partial\Omega$ 取得整个 $\overline\Omega$ 上的最小值且外法向导数存在，
则 $\partial_nu(P_0)<0$。若在 $P_0$ 取得最大值，则 $\partial_nu(P_0)>0$。

**证明** 
取以 $P_0$ 为切点的内部球。由调和函数的极值原理，球的每个内点严格高于边界全局最小值；在该球应用定理 6.12，内法向导数严格为正，故外法向导数严格为负。最大值情形对 $-u$ 使用相同论证。

### §6.2 应用：Laplace 方程第二边值问题解的唯一性

**※【定理】** Neumann 内问题解的唯一性模常数（定理 6.14）
在连通有界区域 $\Omega$ 上，考虑 $\Delta u=0\,\text{于 }\Omega,\,\partial_nu|_{\partial\Omega}=g$ (6.7)
若边界满足定理 6.13 的内切球条件，并且解具有相应正则性，则任意两个解只相差一个常数。

**证明** 
设 $u_1,u_2$ 是两解，令 $w=u_1-u_2$；则 $\Delta w=0$ 且 $\partial_nw=0$。
若 $w$ 非常数，由极值原理它在某边界点达到最小值，定理 6.13 给出该点 $\partial_nw<0$，与零 Neumann 条件矛盾。因此 $w$ 为常数。

**※【定理】** Neumann 外问题的唯一性（定理 6.15）
设三维有界障碍物外部 $Q=\mathbb R^3\setminus\overline\Omega$ 连通，且边界每点都有位于 $Q$ 内的外切于障碍物的球。
考虑 $\Delta u=0\,\text{于 }Q,\,\partial_\nu u|_{\partial\Omega}=g,\, u(P)\to0\ (|P|\to\infty)$ (6.8)
其中 $\nu$ 为外部区域 $Q$ 在障碍物表面的单位外法向。若解存在并足够正则，则唯一。

**证明** 
两解差 $w$ 调和，$\partial_\nu w=0$ 于障碍物表面，且 $w\to0$ 于无穷远。任取 $\varepsilon>0$，取大球 $B_R$ 使外球面上 $|w|\le\varepsilon$。在截断区域 $Q\cap B_R$ 内，非恒定调和函数不能在内部达到最大或最小值；根据定理 6.13，也不能在障碍物边界达到严格的最大或最小值，否则会与 $\partial_\nu w=0$ 矛盾。故极值受外球面约束，$|w|\le\varepsilon$。令 $\varepsilon\to0$，得 $w\equiv0$。

**※【性质】** 能量积分法证明两类问题的唯一性
在连通有界区域 $\Omega$ 上，
若 $\Delta w=0$ 且 $w$ 足够光滑，由 Green 第一恒等式，$E(w)=\dfrac12\displaystyle\int_\Omega|\nabla w|^2\,dx=\dfrac12\int_{\partial\Omega}w\partial_nw\,dS$。

对同一 Poisson 方程两解之差，若满足齐次 Dirichlet 条件 $w|_{\partial\Omega}=0$，或齐次 Neumann 条件 $\partial_nw|_{\partial\Omega}=0$，均有 $E(w)=0$，故 $\nabla w=0$、$w$ 为常数。Dirichlet 情形再由边界值确定常数为零；Neumann 情形则仅能确定到一个加法常数。
