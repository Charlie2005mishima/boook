> 从常微分方程初值问题出发，先由差分构造 Euler 法并证明其收敛性，再利用局部截断误差分析单步法，最后从数值求积构造 Runge–Kutta 法，并区分有限时间内的收敛性与固定步长下的绝对稳定性。

#数值分析 #ODE #Euler #Runge-Kutta #数值稳定性

## 常微分方程及其初值问题

**※【定义】** 常微分方程的初值问题(initial value problem, IVP)。
设未知函数 $u:[0,T]\to\mathbb R^d$，给定 $u_0\in\mathbb R^d$ 和函数 $f:\mathbb R^d\times[0,T]\to\mathbb R^d$，求满足
$\begin{cases}u'(t)=f(u(t),t),&0<t\leq T,\\u(0)=u_0\end{cases}$
的函数 $u$。也可以研究时间区间 $[0,+\infty)$ 上的初值问题。

这里 $t$ 是独立变量（通常表示时间），$u(t)$ 表示系统在时刻 $t$ 的状态。

### 时间离散化

将有限区间 $[0,T]$ 等分为 $N$ 个小区间：$t_n=nh,\quad n=0,1,\ldots,N,\quad h=\frac TN$.
相邻两个时间节点满足 $t_{n+1}-t_n=h$，称 $h$ 为时间步长(time step size)。
更一般地，对于起始时间 $t_0$，有 $t_n=t_0+nh$。

ODE 数值方法的目标是计算离散近似值 $U_n\approx u(t_n)$。由精确初值 $U_0=u(0)=u_0$ 出发，依次计算 $U_1,U_2,\ldots,U_N$，而不必先得到整个连续函数 $u(t)$ 的解析表达式。

## Euler 法及其收敛性

### 显式 Euler 法

**※【定义】** 显式 Euler 法(explicit Euler method)，又称前向 Euler 法(forward Euler method)。
在 $t_n$ 处用前向差商近似导数：$u'(t_n)\approx\frac{u(t_{n+1})-u(t_n)}h$.
将其代入 $u'(t_n)=f(u(t_n),t_n)$，并将精确解替换为数值解，得到
$\frac{U_{n+1}-U_n}{h}=f(U_n,t_n)$,
即 $U_{n+1}=U_n+hf(U_n,t_n),\, U_0=u_0$.
这里下一步 $U_{n+1}$ 完全由已知的 $U_n$ 计算，无须求解关于 $U_{n+1}$ 的方程，故称为显式方法。

### Euler 法的全局误差估计

**※【定义】** Lipschitz 条件(Lipschitz condition)
若存在与时间及步长无关的常数 $L\geq0$，使任意相关状态 $v,w$ 及时间 $t$ 满足
$\|f(v,t)-f(w,t)\|_2\leq L\|v-w\|_2$, 则称 $f$ 关于状态变量满足一致 Lipschitz 条件，$L$ 称为 Lipschitz 常数。

**※【定理】** 显式 Euler 法的一阶收敛性
设初值问题的精确解 $u\in C^2[0,T]$，$f$ 关于状态变量满足上述 Lipschitz 条件，且数值初值 $U_0=u_0$
若 $C\geq\frac12\max_{0\leq t\leq T}\|u''(t)\|_2$，则当 $L>0$ 时，
$\|U_n-u(t_n)\|_2\leq\frac{C}{L}(e^{Lt_n}-1)h\leq\frac{C}{L}(e^{LT}-1)h,\qquad 0\leq n\leq N$.
因此固定终止时间 $T$，当 $h\to0^+$ 时，显式 Euler 法的全局误差一致地满足
$\max_{0\leq n\leq N}\|U_n-u(t_n)\|_2=O(h)$.
当 $L=0$ 时，误差界为 $Ct_nh\leq CTh$，结论仍然成立。

**证明**
记全局误差向量(global error)为 $E_n=U_n-u(t_n)$。
由 Euler 迭代式，$U_{n+1}=U_n+hf(U_n,t_n)$.
将精确解在 $t_n$ 处作 Taylor 展开，
得到 $u(t_{n+1})=u(t_n)+hu'(t_n)+R_n=u(t_n)+hf(u(t_n),t_n)+R_n$, 其中 $\|R_n\|_2\leq Ch^2$。
对于标量方程，可以写成 $R_n=\frac{h^2}{2}u''(\xi_n)$，$\xi_n\in(t_n,t_{n+1})$；
对于向量值函数，应使用积分型余项 $R_n=\int_{t_n}^{t_{n+1}}(t_{n+1}-s)u''(s)\,ds$.
若 $f$ 可微，由链式法则还可得到
$u''(t)=f_u(u(t),t)u'(t)+f_t(u(t),t)=f_u(u(t),t)f(u(t),t)+f_t(u(t),t)$,
其中 $f_u$ 表示关于状态变量的 Jacobian 矩阵，$f_t$ 表示对时间的偏导数。
适当的光滑性和有界性可保证 $\|u''(t)\|_2$ 有界。
数值更新式与精确解递推式相减：
$E_{n+1}=E_n+h[f(U_n,t_n)-f(u(t_n),t_n)]-R_n$.
取范数，应用三角不等式和 Lipschitz 条件，
$\begin{aligned}\|E_{n+1}\|_2&\leq\|E_n\|_2+h\|f(U_n,t_n)-f(u(t_n),t_n)\|_2+Ch^2\\&\leq(1+hL)\|E_n\|_2+Ch^2.\end{aligned}$

反复代入该误差递推式：
$\|E_n\|_2\leq(1+hL)^n\|E_0\|_2+Ch^2\sum_{j=0}^{n-1}(1+hL)^j$.

由 $U_0=u_0$ 可知 $E_0=0$。当 $L>0$ 时，利用等比数列求和公式得到
$\|E_n\|_2\leq Ch^2\frac{(1+hL)^n-1}{hL}=\frac{Ch}{L}[(1+hL)^n-1]$.
由于 $1+x\leq e^x$，并且 $nh=t_n\leq T$，$(1+hL)^n\leq e^{nhL}\leq e^{TL}$.
从而 $\|E_n\|_2\leq\frac{Ch}{L}(e^{TL}-1)=O(h)$.

当 $L=0$ 时，直接由 $\|E_{n+1}\|_2\leq\|E_n\|_2+Ch^2$ 迭代得 $\|E_n\|_2\leq nCh^2=Ct_nh$。证毕。

### 局部截断误差

**※【定义】** 局部截断误差(local truncation error, LTE)。
将精确解代入数值离散公式，得到精确解相对于数值公式的残差。
对显式 Euler 法，$\tau_n=h\left[\frac{u(t_{n+1})-u(t_n)}h-f(u(t_n),t_n)\right]$,
即 $\tau_n=u(t_{n+1})-u(t_n)-hf(u(t_n),t_n)$.

根据 Taylor 展开，$\tau_n=R_n,\,\|\tau_n\|_2=O(h^2)$. 这里采用**未除以步长的单步残差**作为 LTE。
另一种常见约定将 $\tau_n/h$ 称为局部截断误差，两者的阶数相差一阶，不应混淆。

对于显式 Euler 法，单步误差估计中的 $Ch^2$ 可以直接替换为 $\max_{0\leq j<N}\|\tau_j\|_2$。
重复以上误差递推过程，得到 $\|E_n\|_2\leq\frac{e^{LT}-1}{L}\frac{\max_{0\leq j<N}\|\tau_j\|_2}{h}$,
其中 $L=0$ 时将 $\frac{e^{LT}-1}{L}$ 解释为极限值 $T$。

这说明固定时间区间上，共需进行约 $T/h$ 次迭代；
每步产生 $O(h^2)$ 的截断误差，经过稳定的误差传播后，累积为 $O(h)$ 的全局误差。

## 单步法及其局部截断误差

### 单步法的一般形式

**※【定义】** 单步法(single-step method)。
对初值问题 $u'(t)=f(u(t),t),\, t_0\leq t\leq T,\, u(t_0)=u_0$,
令 $t_n=t_0+nh$，$U_n\approx u(t_n)$。
单步法可统一写成 $U_{n+1}=U_n+h\Phi(U_n,t_n,h)$ (∗)
其中 $\Phi$ 称为增量函数(increment function)，用于近似该时间步内的平均变化率。
对于隐式单步法，$\Phi$ 可由关于内部未知量或 $U_{n+1}$ 的方程隐式确定；此时必须保证相关方程存在唯一解。
单步法只需要上一步的状态 $U_n$，而多步法(multi-step method)使用多个已经计算出的时间层数据。
记全局误差的大小为 $\mathcal E_n=\|U_n-u(t_n)\|_2$，
对应的局部截断误差为 $\tau_n=u(t_{n+1})-u(t_n)-h\Phi(u(t_n),t_n,h)$.
即以精确值 $u(t_n)$ 作为当前步的输入，考察经过一次数值更新后与精确值 $u(t_{n+1})$ 的差。

**※【性质】** 单步法的全局误差与局部截断误差的关系
若增量函数关于状态变量满足一致的 Lipschitz 条件，
即存在常数 $L_\Phi\geq0$，与 $h$ 无关，使 $\|\Phi(v,t,h)-\Phi(w,t,h)\|_2\leq L_\Phi\|v-w\|_2$,
且初始误差为零，则在固定时间区间上 $\mathcal E_n\leq\frac{e^{L_\Phi(T-t_0)}-1}{L_\Phi}\frac{\max_{0\leq j<N}\|\tau_j\|_2}{h}$.
当 $L_\Phi=0$ 时，系数取其极限 $T-t_0$。
估计依据与显式 Euler 法完全相同：由数值更新式和 LTE 的定义相减得到
$E_{n+1}=E_n+h[\Phi(U_n,t_n,h)-\Phi(u(t_n),t_n,h)]-\tau_n$,
再取范数，递推不等式 $\mathcal E_{n+1}\leq(1+hL_\Phi)\mathcal E_n+\|\tau_n\|_2$，使用等比数列求和及指数函数上界即可。

**※【定义】** 相容性(consistency)。
若当 $h\to0^+$ 时，未除以步长的 LTE 一致满足 $\max_{0\leq n<N}\frac{\|\tau_n\|_2}{h}\to0$,
即 $\tau_n=o(h)$ 一致成立，则称单步法相容。

若增量函数在精确解轨道及 $h=0$ 的邻域内联合连续，等价的局部形式为 $\Phi(u(t),t,0)=f(u(t),t)$；若要求方法对所有光滑初值问题相容，则应在相关状态与时间区域上满足 $\Phi(v,t,0)=f(v,t)$。

**※【定义】** 数值方法的收敛阶(order of convergence)。
若固定终止时间 $T$，全局误差满足 $\max_n\|U_n-u(t_n)\|_2=O(h^p)$，则称方法至少具有 $p$ 阶收敛精度。
在统一采用未除以 $h$ 的 LTE 时，若存在整数 $p\geq1$，使局部截断误差满足 $\max_n\|\tau_n\|_2=O(h^{p+1})$，并且满足上述一致 Lipschitz 条件，则全局误差满足 $\max_n\|U_n-u(t_n)\|_2=O(h^p)$.
此时可称该方法至少为 $p$ 阶收敛；要断言恰为 $p$ 阶，还需方法对一般问题不能达到更高阶。
显式 Euler 法的局部截断误差为 $O(h^2)$，因此其全局精度为一阶。

### 隐式 Euler 法
**※【定义】** 隐式 Euler 法(implicit Euler method)，又称后向 Euler 法(backward Euler method)。
$U_{n+1}=U_n+hf(U_{n+1},t_{n+1})$.

与显式 Euler 法不同，右端的 $f$ 包含尚未求得的 $U_{n+1}$，因此每一步通常需要求解非线性方程。
若 $f$ 关于状态的 Lipschitz 常数为 $L$，且 $hL<1$，在全空间 Lipschitz 假设下，右端作为关于 $U_{n+1}$ 的映射是压缩映射，从而保证该步的唯一可解性。

**※【性质】** 隐式 Euler 法的局部截断误差为 $O(h^2)$；在足够光滑、步长充分小并满足稳定误差传播条件时，全局精度为一阶。

**证明**
将精确解代入隐式 Euler 公式：$\tau_n=u(t_{n+1})-u(t_n)-hf(u(t_{n+1}),t_{n+1})$.
与显式 Euler 法不同，此处应在右端节点 $t_{n+1}$ 处反向进行 Taylor 展开：
$u(t_n)=u(t_{n+1})-hu'(t_{n+1})+O(h^2)$.

在标量情形，Taylor 余项可写为 $\frac{h^2}{2}u''(\xi_n)$，故
$\begin{aligned}\tau_n&=hu'(t_{n+1})-\frac{h^2}{2}u''(\xi_n)-hf(u(t_{n+1}),t_{n+1})=-\frac{h^2}{2}u''(\xi_n)=O(h^2).\end{aligned}$

对向量值函数，同样可用有界二阶导数的积分型余项得到 $\|\tau_n\|_2=O(h^2)$。
显式 Euler 与隐式 Euler 的 LTE 同阶，但标量 Taylor 余项的符号不同。符号并不决定收敛阶。

补充说明：若 $f$ 满足 Lipschitz 条件，隐式 Euler 的误差满足 $(1-hL)\mathcal E_{n+1}\leq\mathcal E_n+\|\tau_n\|_2$.
取 $hL$ 充分小，可得到固定时间区间上的一阶全局误差界。这里不能不加条件地将显式 Euler 的增量函数 Lipschitz 常数直接用于隐式 Euler。

### 隐式中点法

**※【定义】** 隐式中点法(implicit midpoint method)。
记时间中点为 $t_{n+\frac12}=\frac{t_n+t_{n+1}}2=t_n+\frac h2$。隐式中点法为 $U_{n+1}=U_n+hf\left(\frac{U_n+U_{n+1}}2,t_{n+\frac12}\right)$.
它用两个端点状态的平均值近似时间中点处的状态，因此通常仍需要求解关于 $U_{n+1}$ 的隐式方程。

**※【性质】** 若精确解 $u\in C^3$，且 $f$ 关于状态变量满足 Lipschitz 条件，则隐式中点法的 LTE 为 $O(h^3)$，即该方法具有二阶全局精度（在步长充分小且隐式方程可解的条件下）。

**证明**
将精确解代入离散公式：$\tau_n=u(t_{n+1})-u(t_n)-hf\left(\frac{u(t_{n+1})+u(t_n)}2,t_{n+\frac12}\right)$.
令 $t_m=t_{n+\frac12}$。分别在同一个时间中点展开精确解：
$u(t_{n+1})=u(t_m)+\frac h2 u'(t_m)+\frac{h^2}{8}u''(t_m)+O(h^3)$,
$u(t_n)=u(t_m)-\frac h2 u'(t_m)+\frac{h^2}{8}u''(t_m)+O(h^3)$.
两式相减，一阶项相加、二阶项抵消，得到
$u(t_{n+1})-u(t_n)=hu'(t_m)+O(h^3)=hf(u(t_m),t_m)+O(h^3)$.
两式相加再除以 $2$，得到
$\frac{u(t_{n+1})+u(t_n)}2=u(t_m)+\frac{h^2}{8}u''(t_m)+O(h^3)=u(t_m)+O(h^2)$.

因此 $\tau_n=h\left[f(u(t_m),t_m)-f\left(\frac{u(t_{n+1})+u(t_n)}2,t_m\right)\right]+O(h^3)$.
由 Lipschitz 条件，
$\left\|f(u(t_m),t_m)-f\left(\frac{u(t_{n+1})+u(t_n)}2,t_m\right)\right\|_2\leq L\left\|u(t_m)-\frac{u(t_{n+1})+u(t_n)}2\right\|_2=O(h^2)$.
乘以 $h$ 后可得 $\|\tau_n\|_2=O(h^3)$.
相应的误差传播不等式为 $(1-\frac{hL}{2})\mathcal E_{n+1}\leq(1+\frac{hL}{2})\mathcal E_n+\|\tau_n\|_2$.
对充分小的步长，可按前述误差估计推得全局误差 $O(h^2)$。

注意两个端点的精确解平均值并不恒等于中点的精确解，但两者相差 $O(h^2)$，恰好足以使乘以 $h$ 后的误差达到 $O(h^3)$。这也是隐式中点法二阶精度的关键。

### 显式中点法

隐式中点法需要未知的端点 $U_{n+1}$。
为避免隐式求解，可先用显式 Euler 公式预测该端点：$U_{n+1}^{\mathrm{pred}}=U_n+hf(U_n,t_n)$.
将预测值代入中点平均式：$\frac{U_n+U_{n+1}^{\mathrm{pred}}}2=U_n+\frac h2f(U_n,t_n)$.

**※【定义】** 显式中点法(explicit midpoint method): $U_{n+1}=U_n+hf\left(U_n+\frac h2 f(U_n,t_n),t_n+\frac h2\right)$.
等价地，先计算半步状态，再利用中点斜率完成整步更新：
$\begin{cases}U_{n+\frac12}^{\mathrm{pred}}=U_n+\frac h2f(U_n,t_n),\\U_{n+1}=U_n+hf(U_{n+\frac12}^{\mathrm{pred}},t_n+\frac h2).\end{cases}$
其中 $U_{n+\frac12}^{\mathrm{pred}}$ 仅为本步的阶段近似值，并非通过二阶方法独立计算出的新时间层数值解。尽管第一步只是 Euler 预测，整步方法仍可达到二阶精度。

### 自治方程与非自治方程

**※【定义】** 自治常微分方程(autonomous)与非自治常微分方程(non-autonomous)。
- 自治方程：$u'(t)=f(u(t))$，右端不显含时间。
- 非自治方程：$u'(t)=f(u(t),t)$，右端显式依赖时间。

**※【性质】** 任意非自治 ODE 均可通过增广状态改写为自治 ODE。
令 $v(t)=t$，满足 $v'(t)=1$，$v(t_0)=t_0$。构造增广状态 $\widetilde u(t)=\begin{pmatrix}u(t)\\v(t)\end{pmatrix}$,
则原方程等价于 $\begin{cases}u'(t)=f(u(t),v(t)),\\v'(t)=1,\end{cases}$
即 $\widetilde u'(t)=\widetilde f(\widetilde u(t)),\, \widetilde f(\widetilde u)=\begin{pmatrix}f(u,v)\\1\end{pmatrix}$.

因此分析数值方法的构造和精度时，可以先研究自治方程，再通过增广状态推广至非自治方程。

**※【性质】** 显式中点法的局部截断误差为 $O(h^3)$。

**证明**
考虑自治方程 $u'=f(u)$。设 $f$ 足够光滑，例如 $f\in C^2$，且精确解 $u\in C^3$，相关导数有界。
显式中点法化为 $U_{n+1}=U_n+hf\left(U_n+\frac h2f(U_n)\right)$.
将精确解代入离散公式：$\tau_n=u(t_{n+1})-u(t_n)-hf\left(u(t_n)+\frac h2f(u(t_n))\right)$.
精确解的 Taylor 展开为 $u(t_{n+1})=u(t_n)+hu'(t_n)+\frac{h^2}{2}u''(t_n)+O(h^3)$.

将 $f$ 在状态 $u(t_n)$ 处作一阶 Taylor 展开：
$f\left(u(t_n)+\frac h2f(u(t_n))\right)=f(u(t_n))+\frac h2 f_u(u(t_n))f(u(t_n))+O(h^2)$.

代入 LTE 得 $\begin{aligned}\tau_n={}&h[u'(t_n)-f(u(t_n))]+\frac{h^2}{2}[u''(t_n)-f_u(u(t_n))f(u(t_n))]+O(h^3).\end{aligned}$
由自治 ODE 本身及链式法则，
$u'(t_n)=f(u(t_n))$,
$u''(t_n)=f_u(u(t_n))u'(t_n)=f_u(u(t_n))f(u(t_n))$.

因此一阶、二阶项均消去，得到 $\tau_n=O(h^3)$。
在增量函数一致 Lipschitz 的条件下，显式中点法具有 $O(h^2)$ 的全局误差，即为二阶方法。

对于非自治方程，可使用上面的增广状态进行同样的证明；也可直接计算 $u''=f_uf+f_t$，同时在状态和时间方向展开 $f$，结论相同。

## Runge–Kutta 法

### 从数值求积构造单步法

考虑自治方程 $u'(t)=f(u(t))$。
在一个时间步内积分：$u(t_{n+1})-u(t_n)=\int_{t_n}^{t_{n+1}}f(u(t))\,dt$.
作变量代换 $t=t_n+hs$，$s\in[0,1]$，得到 $u(t_{n+1})=u(t_n)+h\int_0^1 f(u(t_n+hs))\,ds$.
对右端积分采用具有 $m$ 个节点的数值求积公式：
$\int_0^1 f(u(t_n+hs))\,ds\approx\sum_{i=1}^m w_i f(u(t_n+hx_i))$.
其中 $x_i$ 是求积节点(node)，$w_i$ 是求积权重(weight)。
因此自然得到近似更新形式 $U_{n+1}=U_n+h\sum_{i=1}^m w_i f(U_n^{(i)})$,
其中 $U_n^{(i)}\approx u(t_n+hx_i)$，这些中间时刻的状态通常尚未知晓，需要进一步构造近似公式。

这里的困难与普通数值积分不同：求积函数 $f(u(t))$ 本身依赖待求的解 $u(t)$，不能直接计算所有节点处的函数值。

**※【例题】** 单节点中点求积与隐式中点法
在 $[0,1]$ 上取中点求积，$m=1$，$x_1=\frac12$，$w_1=1$，
则 $u(t_{n+1})\approx u(t_n)+hf(u(t_n+\frac h2))$.
若用 $U_n^{(1)}=\frac{U_n+U_{n+1}}2$ 近似中点状态，即得到 $U_{n+1}=U_n+hf\left(\frac{U_n+U_{n+1}}2\right)$,
这正是自治方程的隐式中点法。

**※【例题】** 利用 Simpson 求积尝试构造隐式单步法
在 $[0,1]$ 上取 Simpson 求积节点 $x_1=0$、$x_2=\frac12$、$x_3=1$，
权重分别为 $w_1=\frac16$、$w_2=\frac23$、$w_3=\frac16$。
若仍采用端点平均值近似中点状态，即 $U_n^{(1)}=U_n,\, U_n^{(2)}=\frac{U_n+U_{n+1}}2,\, U_n^{(3)}=U_{n+1}$,
则得到候选公式 $U_{n+1}=U_n+h\left[\frac16 f(U_n)+\frac23 f\left(\frac{U_n+U_{n+1}}2\right)+\frac16 f(U_{n+1})\right]$.

但此处不能仅因为 Simpson 求积具有四阶积分精度，就断言该 ODE 方法具有四阶精度。中间状态的近似误差也会影响最终结果。端点平均值对精确中点状态仅有 $O(h^2)$ 的近似精度，乘以 $h$ 后通常产生 $O(h^3)$ 的 LTE。

**※【例题】** 检验上述 Simpson 型单步公式的精度。
对于 $u'=u$，上式恰好化为 $U_{n+1}=U_n+\frac h2(U_n+U_{n+1})$，即隐式梯形公式，其一般全局收敛阶为二阶。这说明若希望充分利用高精度求积公式，必须共同设计中间阶段状态。

### Runge–Kutta 法的一般形式

**※【定义】** Runge–Kutta 法(Runge–Kutta method, RK)。

除对整步区间 $[0,1]$ 进行求积外，还对每个中间节点 $x_i$ 对应的子区间 $[0,x_i]$ 进行求积。
由积分形式，$u(t_n+hx_i)=u(t_n)+\int_{t_n}^{t_n+hx_i}f(u(t))\,dt$.
作相同的变量代换：$u(t_n+hx_i)=u(t_n)+h\int_0^{x_i}f(u(t_n+hs))\,ds$.
利用共同的节点 $x_j$ 对该积分进行求积：$\int_0^{x_i}f(u(t_n+hs))\,ds\approx\sum_{j=1}^m a_{ij} f(u(t_n+hx_j))$.
系数 $a_{ij}$ 是第 $i$ 个阶段的部分区间求积权重。

将 $U_n^{(i)}$ 称为第 $i$ 个阶段未知量(stage unknown)，令 $U_n^{(i)}=U_n+h\sum_{j=1}^m a_{ij}f(U_n^{(j)}),\, i=1,\ldots,m$.
整步更新公式为 $U_{n+1}=U_n+h\sum_{i=1}^m w_i f(U_n^{(i)})$.
这就是自治方程的 $m$ 阶段 RK 法。这里的 $m$ 表示阶段数(number of stages)，不是收敛阶。

对非自治方程，在各阶段加入对应的时间 $t_n+hx_j$ 即可：
$\begin{cases}U_n^{(i)}=U_n+h\displaystyle\sum_{j=1}^m a_{ij} f(U_n^{(j)},t_n+hx_j),&i=1,\ldots,m,\\U_{n+1}=U_n+h\displaystyle\sum_{i=1}^m w_i f(U_n^{(i)},t_n+hx_i).\end{cases}$

若记阶段斜率 $K_i=f(U_n^{(i)},t_n+hx_i)$，
也可写为 $K_i=f\left(U_n+h\sum_{j=1}^m a_{ij}K_j,t_n+hx_i\right),\, U_{n+1}=U_n+h\sum_{i=1}^m w_iK_i$.
注意阶段状态 $U_n^{(i)}$ 与阶段斜率 $K_i$ 是不同的量。

### Butcher 表

**※【定义】** Butcher 表(Butcher tableau)。
RK 方法的全部系数可用下表表示：
$\begin{array}{c|cccc}x_1&a_{11}&a_{12}&\cdots&a_{1m}\\x_2&a_{21}&a_{22}&\cdots&a_{2m}\\\vdots&\vdots&\vdots&\ddots&\vdots\\x_m&a_{m1}&a_{m2}&\cdots&a_{mm}\\\hline&w_1&w_2&\cdots&w_m\end{array}$.
将系数记为 $A=(a_{ij})_{m\times m}$、$\boldsymbol w=(w_1,\ldots,w_m)^T$、$\boldsymbol x=(x_1,\ldots,x_m)^T$。

对于上述由求积构造且对常数函数精确的公式，有 $\sum_iw_i=1$ 以及 $\sum_ja_{ij}=x_i$；即 $\boldsymbol w^T\boldsymbol 1=1$、$A\boldsymbol 1=\boldsymbol x$。Butcher 表中也常用 $b_i,c_i$ 分别表示这里的 $w_i,x_i$。

**※【例题】** 隐式中点法的 Butcher 表。
取 $m=1$，$a_{11}=\frac12$、$w_1=1$、$x_1=\frac12$，则
$\begin{array}{c|c}\frac12&\frac12\\\hline&1\end{array}$.
对应的自治方程更新式为
$\begin{cases}U_n^{(1)}=U_n+\frac h2 f(U_n^{(1)}),\\U_{n+1}=U_n+hf(U_n^{(1)}).\end{cases}$
利用第二式代入第一式，可得 $U_n^{(1)}=\frac{U_n+U_{n+1}}2$，从而还原隐式中点法。

**※【例题】** 显式 Euler 法的 Butcher 表。
$\begin{array}{c|c}0&0\\\hline&1\end{array}$.
此时 $U_n^{(1)}=U_n$，因此 $U_{n+1}=U_n+hf(U_n)$。

**※【例题】** 隐式 Euler 法的 Butcher 表。
$\begin{array}{c|c}1&1\\\hline&1\end{array}$.
此时 $U_n^{(1)}=U_n+hf(U_n^{(1)})$，整步更新为 $U_{n+1}=U_n+hf(U_n^{(1)})$，故 $U_n^{(1)}=U_{n+1}$，从而还原隐式 Euler 法。

**※【例题】** 两阶段 Gauss–Legendre 方法(Gauss–Legendre Runge–Kutta method)。
将两点 Gauss–Legendre 求积从 $[-1,1]$ 映射至 $[0,1]$，得到节点
$x_1=\frac12-\frac{\sqrt3}{6},\qquad x_2=\frac12+\frac{\sqrt3}{6}$, 以及权重 $w_1=w_2=\frac12$。
对两个节点的 Lagrange 基函数 $\ell_j$ 在部分区间上积分可得到阶段权重 $a_{ij}=\int_0^{x_i}\ell_j(s)\,ds$。
具体地，两个 Lagrange 基函数为 $\ell_1(s)=\frac{x_2-s}{x_2-x_1}$、$\ell_2(s)=\frac{s-x_1}{x_2-x_1}$，故
$a_{i1}=\frac{x_2x_i-x_i^2/2}{x_2-x_1},\qquad a_{i2}=\frac{x_i^2/2-x_1x_i}{x_2-x_1}$.
将 $i=1,2$ 代入后，其 Butcher 表为
$\begin{array}{c|cc}\frac12-\frac{\sqrt3}{6}&\frac14&\frac14-\frac{\sqrt3}{6}\\\frac12+\frac{\sqrt3}{6}&\frac14+\frac{\sqrt3}{6}&\frac14\\\hline&\frac12&\frac12\end{array}$.

系数满足每行之和等于对应节点。自治方程的具体计算公式为
$\begin{cases}U_n^{(1)}=U_n+h a_{11}f(U_n^{(1)})+h a_{12}f(U_n^{(2)}),\\U_n^{(2)}=U_n+h a_{21}f(U_n^{(1)})+h a_{22}f(U_n^{(2)}),\\U_{n+1}=U_n+\frac h2[f(U_n^{(1)})+f(U_n^{(2)})].\end{cases}$

两个阶段状态相互依赖，因此这是隐式 RK 方法，需要联立求解阶段方程。

**※【性质】** 两阶段 Gauss–Legendre RK 方法具有四阶全局精度。
在解及右端函数具有充分光滑性、阶段方程可解且步长充分小时，其未除以步长的局部截断误差为 $O(h^5)$，对应的全局误差为 $O(h^4)$。

系数与阶数核对：这里的 Gauss 节点及非对角元素中的根式项必须是 $\sqrt3/6$，不是 $\sqrt3/2$；后者甚至会使节点离开 $[0,1]$。此外，若把除以步长后的残差称为 LTE，才有 LTE 为 $O(h^4)$。本笔记采用未除以步长的定义，因此使用 $O(h^5)$；四阶结论不在此展开证明。

### 显式与隐式 Runge–Kutta 法

**※【定义】** 显式 Runge–Kutta 法(explicit Runge–Kutta method, ERK)。
若 Butcher 表中的阶段系数矩阵 $A$ 为严格下三角矩阵，
即 $a_{ij}=0$ 对所有 $j\geq i$ 成立，则 $U_n^{(i)}=U_n+h\sum_{j=1}^{i-1}a_{ij} f(U_n^{(j)},t_n+hx_j)$.
此时可依次求出各个阶段，无需求解耦合方程。

Butcher 表具有如下形式：
$\begin{array}{c|ccccc}x_1&0&0&0&\cdots&0\\x_2&a_{21}&0&0&\cdots&0\\x_3&a_{31}&a_{32}&0&\cdots&0\\\vdots&\vdots&\vdots&\ddots&\ddots&\vdots\\x_m&a_{m1}&a_{m2}&a_{m3}&\cdots&0\\\hline&w_1&w_2&w_3&\cdots&w_m\end{array}$.
在对常数精确的情形，第一个阶段的行和为零，故 $x_1=0$。

若 $A$ 不满足严格下三角结构，则一般需要求解关于阶段未知量的隐式方程，称为隐式 Runge–Kutta 法(implicit Runge–Kutta method, IRK)。

作为前面方法与 RK 表示的对应关系，显式中点法为两阶段显式 RK 法，其 Butcher 表是

$\begin{array}{c|cc}0&0&0\\\frac12&\frac12&0\\\hline&0&1\end{array}$.

它先计算起点斜率，再使用半步预测状态计算中点斜率，最终只用中点斜率进行整步更新。

## 固定步长下的绝对稳定性

前面的收敛性分析固定终止时间 $T$，考察 $h\to0^+$ 时的误差。
现在固定步长 $h>0$，考察 $T\to+\infty$时，初值或舍入误差是否被不断放大。

**※【例题】** 分析显式 Euler 法求解下列方程时的扰动传播：
$u'(t)=-2100(u(t)-\cos t)-\sin t,\, u(0)=u_0$.
取 $t_n=nh$，显式 Euler 离散式为 $\frac{U_{n+1}-U_n}{h}=-2100(U_n-\cos t_n)-\sin t_n$,
即 $U_{n+1}=(1-2100h)U_n+h(2100\cos t_n-\sin t_n),\, U_0=u_0$.
考虑带初始扰动 $\varepsilon$ 的另一组数值解 $\widehat U_n$。

其中 $\varepsilon$ 可代表初始数据误差或一次机器舍入误差(machine round-off error)。它满足
$\widehat U_{n+1}=(1-2100h)\widehat U_n+h(2100\cos t_n-\sin t_n),\, \widehat U_0=u_0+\varepsilon$.
记两组数值解之差为 $\delta U_n=\widehat U_n-U_n$，注意它不同于数值解与精确解之间的全局误差 $E_n$。

两式相减，非齐次项完全抵消：$\delta U_{n+1}=(1-2100h)\delta U_n,\, \delta U_0=\varepsilon$.
因此 $\delta U_n=(1-2100h)^n\varepsilon$.
若要求固定步长下该扰动随 $n$ 增大而不被放大，则必须满足 $|1-2100h|\leq1$.
由 $h>0$ 得 $-1\leq1-2100h\leq1\,\Longleftrightarrow\,0<h\leq\frac2{2100}=\frac1{1050}\approx0.000952381$.

所以在该步长范围内，初始扰动保持有界；若 $0<h<1/1050$，扰动还将逐渐衰减至零；
若 $h=1/1050$，放大因子为 $-1$，扰动幅值不变但符号交替；
若 $h>1/1050$，非零扰动幅值随迭代步数指数增长。

比较：原微分方程的精确解为 $u(t)=\cos t+(u_0-1)e^{-2100t}$。初值扰动在连续系统中按 $e^{-2100t}$ 衰减，而显式 Euler 的离散放大因子是 $1-2100h$。步长过大时，数值方法可能产生原连续系统并不存在的扰动增长。

**※【定义】** 绝对稳定性(absolute stability)
在固定步长的线性试验方程 $u'=\lambda u$（通常研究 $\operatorname{Re}\lambda<0$ 的衰减问题）中，若数值迭代可写为 $U_{n+1}=R(h\lambda)U_n$，则 $R(h\lambda)$ 称为稳定函数(stability function)的值或单步放大因子。
- 若 $|R(h\lambda)|<1$，扰动随迭代衰减。
- 若 $|R(h\lambda)|=1$，单次初值扰动保持有界，但一般不衰减。
- 若 $|R(h\lambda)|>1$，扰动被反复放大。

按扰动有界的约定，绝对稳定区域为 $\{z\in\mathbb C:|R(z)|\leq1\}$；若将绝对稳定专门定义为渐近衰减，则应取严格不等式 $|R(z)|<1$。

显式 Euler 法满足 $U_{n+1}=(1+h\lambda)U_n$，所以其稳定函数为 $R(z)=1+z$，稳定区域是 $\{z:|1+z|\leq1\}$。对前面的例题，$\lambda=-2100$，因而得到步长限制 $h\leq2/2100$。

注意：该稳定性分析只考察初始扰动或一次扰动的传播；如果每一步都产生新的舍入扰动，其累计影响还需进一步分析，尤其是稳定区域边界处。

固定 $T$ 时的收敛阶与固定 $h$ 时的绝对稳定性是不同的概念。即使方法在有限时间区间上具有较高精度，也不能保证在任意固定步长下进行长期积分时保持稳定。
