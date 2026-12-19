## §1 平稳时间序列与非平稳趋势

### §1.1 平稳时间序列

**※【定义】** 弱平稳性(weak stationarity)：序列 $\{y_t\}$ 满足以下条件：
-   均值不随时间变化：$E(y_t)=\mu$。
-   方差有限且不随时间变化：$\operatorname{Var}(y_t)=\gamma_0<\infty$。
-   自协方差仅依赖于滞后阶数：$\operatorname{Cov}(y_t,y_{t-k})=\gamma_k$。

当 $\gamma_0>0$ 时，自相关函数(autocorrelation function, ACF) 为 $\rho_k=\gamma_k/\gamma_0$。
通常的平稳 ARMA 过程具有均值回复(mean reversion) 特征，即序列围绕长期均值波动。

补充条件：弱平稳性本身不必然意味着冲击衰减或条件预测收敛至长期均值；所述均值回复主要针对通常的稳定、短记忆 ARMA 过程。

### §1.2 非平稳性与趋势

许多经济金融时间序列不满足平稳性假设，例如中国年度 GDP（1978–2018 年）、外汇汇率及资产价格。
随机趋势过程常表现为：
-   不存在能够回复的固定长期水平。
-   方差随时间变化，典型随机游走的方差随时间趋于无穷。
-   有限样本的 ACF 通常衰减缓慢，表现出很强的持续性(persistence)。

上述现象并非所有非平稳过程都同时具有。例如，确定性趋势可以使均值随时间变化，而方差保持不变。非平稳过程也不一定具有只依赖滞后阶数的理论 ACF。

**※【定义】** 确定性线性时间趋势(deterministic linear time trend)：
设 $\Delta y_t=y_t-y_{t-1}$，若 $\Delta y_t=\delta$，则 $y_t=y_0+\delta t$。
其中 $y_0$ 为确定性截距，$\delta$ 为每期固定的趋势变化量。

**※【定义】** 趋势平稳过程( **trend-stationary process** , TS)：
$y_t=y_0+\delta t+X_t$ (1)
其中 $y_0,\delta$ 为常数，$X_t$ 为零均值、平稳的 $\operatorname{ARMA}(p,q)$。

这里 $y_0$ 表示趋势截距，不一定等于含随机扰动的第零期实际观测值。

**※【性质】** 趋势平稳过程的矩：
记 $\gamma_X(k)=\operatorname{Cov}(X_t,X_{t-k})$，则 
$E(y_t)=y_0+\delta t$。$\operatorname{Var}(y_t)=\gamma_X(0)$。$\operatorname{Cov}(y_t,y_{t-k})=\gamma_X(k)$。
当 $\gamma_X(0)>0$ 时，$\operatorname{Corr}(y_t,y_{t-k})=\gamma_X(k)/\gamma_X(0)$。

## §2 确定性趋势的消除：去趋势

**※【定义】** 去趋势(detrending)：
将观测序列对确定性时间趋势进行回归，并使用回归残差作为去趋势后的序列。
对于线性趋势模型 (1)，估计回归 $y_t=c+\delta t+X_t$。
使用最小二乘法(ordinary least squares, OLS) 得到 $\hat c,\hat\delta$，构造 $\hat X_t=y_t-\hat c-\hat\delta t$。

若真实趋势为二次或更高次多项式，则将 $y_t$ 对常数项及相应的时间多项式回归，例如
$y_t=c+\delta_1t+\delta_2t^2+X_t$。
去趋势后的残差可进一步使用传统的 ARMA 方法建模。
严格而言，有限样本估计残差不等于真实平稳扰动；在趋势设定正确且估计适当时，用残差近似 $X_t$。

**※【例题】** 对趋势平稳序列进行一阶差分的后果。
设 $\epsilon_t$ 为零均值白噪声，模型为 $y_t=y_0+\delta t+\epsilon_t$。
对其作一阶差分：$\Delta y_t=\delta+\epsilon_t-\epsilon_{t-1}$。
定义滞后算子(lag operator) $L$，满足 $L\epsilon_t=\epsilon_{t-1}$，则 $\Delta y_t-\delta=(1-L)\epsilon_t$。
因此，差分后的扰动为 $\operatorname{MA}(1)$，其 MA 多项式为 $\theta(z)=1-z$，根为 $z=1$，位于单位圆上，不满足可逆性(invertibility) 条件。

结论：对 TS 过程进行差分虽然可以消除线性趋势造成的非平稳均值，但会引入不必要的不可逆 MA 结构，属于过度差分(over-differencing)。应优先采用去趋势方法。

## §3 随机趋势

### §3.1 随机游走

**※【定义】** 随机游走(random walk, RW)：
$\Delta y_t=\epsilon_t$，即 $y_t=y_{t-1}+\epsilon_t$。
逐期迭代得到 $y_t=y_0+\sum_{i=1}^t\epsilon_i$ (2)
其中 $y_0$ 为初始值，$\{\epsilon_t\}$ 为零均值白噪声(white noise)，方差为 $\sigma_\epsilon^2>0$。
累积项 $\sum_{i=1}^t\epsilon_i$ 称为随机趋势(stochastic trend)。
任意一期冲击 $\epsilon_j$ 都以系数 $1$ 进入其后所有时期的序列水平，因此冲击对水平具有永久影响。
若进一步假设扰动是关于历史信息集 $\mathcal F_t$ 的鞅差分序列(martingale difference sequence, MDS)，
则 $E(\epsilon_{t+h}\mid\mathcal F_t)=0$，从而 $E(y_{t+h}\mid\mathcal F_t)=y_t$，其中 $h\ge1$。

这说明当前冲击会永久改变未来的条件均值。仅有白噪声的二阶不相关性质时，上式应解释为基于历史的最佳线性预测，而非必然成立的条件期望。

**※【性质】** 随机游走的均值、方差与相关系数：
设初始值 $y_0$ 为常数，且 $t,s\ge1$，则 $E(y_t)=y_0$。$\operatorname{Var}(y_t)=t\sigma_\epsilon^2$。$\operatorname{Cov}(y_t,y_s)=\min(t,s)\sigma_\epsilon^2$。
特别地，对 $0<k<t$，$\operatorname{Corr}(y_t,y_{t-k})=\sqrt{(t-k)/t}$。

### §3.2 带漂移的随机游走

**※【定义】** 带漂移的随机游走(random walk with drift)：
$\Delta y_t=\delta+\epsilon_t$，即 $y_t=y_{t-1}+\delta+\epsilon_t$。
逐期迭代得到$y_t=y_0+\delta t+\sum_{i=1}^t\epsilon_i$ (3)
其中 $\delta$ 为漂移项(drift)，$\epsilon_t$ 为零均值、方差为 $\sigma_\epsilon^2>0$ 的白噪声。
当 $\delta>0$ 时，序列具有上升趋势；
当 $\delta<0$ 时，序列具有下降趋势。但随机冲击仍然具有永久影响。

**※【性质】** 带漂移随机游走的矩：
在 $y_0$ 为常数的条件下，$E(y_t)=y_0+\delta t$。$\operatorname{Var}(y_t)=t\sigma_\epsilon^2$。$\operatorname{Cov}(y_t,y_s)=\min(t,s)\sigma_\epsilon^2$。

### §3.3 随机趋势模型的推广

**※【定义】** 一般随机趋势模型：
$\Delta y_t=\delta+u_t$，即 $y_t=y_{t-1}+\delta+u_t$。其中 $u_t$ 是零均值、平稳的 $\operatorname{ARMA}(p,q)$ 过程。
迭代得到 $y_t=y_0+\delta t+\sum_{i=1}^t u_i$ (4)

式 (4) 包含以下特殊情形：
-   $\delta=p=q=0$：无漂移随机游走，即式 (2)。
-   $p=q=0$：带漂移随机游走，即式 (3)。

与随机游走不同，该模型允许 $\Delta y_t$ 存在序列相关性。
例如，季度 GDP 对数可能具有正漂移，利率序列的漂移可能为零。

记 AR 多项式和 MA 多项式分别为
$\phi(L)=1-\phi_1L-\cdots-\phi_pL^p$。
$\theta(L)=1+\theta_1L+\cdots+\theta_qL^q$。
则 $u_t$ 满足 $\phi(L)u_t=\theta(L)\epsilon_t$。其中 $\epsilon_t$ 为白噪声，$\phi(z)=0$ 的所有根均位于单位圆外。

**※【性质】** 平稳 ARMA 过程的累积和通常为一阶单整过程。
令 $X_t=\sum_{i=1}^t u_i$，则 $\Delta X_t=(1-L)X_t=u_t$。
代入 ARMA 方程得到 $\phi(L)(1-L)X_t=\theta(L)\epsilon_t$。

因此 $X_t$ 为 $\operatorname{ARIMA}(p,1,q)$。其 AR 多项式含有因子 $1-L$，对应单位根(unit root) $z=1$，而 $\Delta X_t$ 是平稳的 $\operatorname{ARMA}(p,q)$ 过程。

补充条件：上述一阶单整结论要求单位根不被 MA 多项式抵消，即 $\theta(1)\ne0$。例如，若 $u_t=\epsilon_t-\epsilon_{t-1}$，则其累积和为 $\epsilon_t-\epsilon_0$，不会产生通常意义上的一阶随机趋势。

## §4 随机趋势的消除：差分

**※【定义】** 差分平稳过程( **difference-stationary process** , DS)：
通过适当次数的差分消除随机趋势后得到平稳过程的序列。
对于式 (4)，作一阶差分：$\Delta y_t=\delta+u_t$。
应用 AR 多项式：$\phi(L)\Delta y_t=\phi(1)\delta+\theta(L)\epsilon_t$。
其中 $\phi(1)=1-\sum_{j=1}^p\phi_j$。这是因为对常数 $\delta$ 有 $L^j\delta=\delta$。

在单位根未被抵消的条件下，$y_t$ 是 $\operatorname{ARIMA}(p,1,q)$ 过程，差分一次即可得到平稳 ARMA 过程（均值为 $\delta$）。

**※【性质】** 去趋势与差分的适用范围不同。

| 比较       | 趋势平稳过程 TS            | 差分平稳过程 （含一个单位根）                     |
| -------- | -------------------- | ----------------------------------- |
| 典型形式     | $y_t=c+\delta t+X_t$ | $y_t=y_0+\delta t+\sum_{i=1}^t u_i$ |
| 非平稳来源    | 确定性趋势                | 随机趋势，可同时含漂移                         |
| 随机冲击     | 对稳定 ARMA 扰动而言逐渐衰减    | 对水平通常具有永久影响                         |
| 消除非平稳的方法 | 回归去趋势                | 一阶差分                                |
| 错误处理     | 差分可能引入不可逆 MA 结构      | 去趋势无法消除随机趋势                         |

## §5 ARIMA 过程与单整阶数

**※【定义】** 自回归单整移动平均过程 $\operatorname{ARIMA}(p,d,q)$：
设 $y_t=y_0+\delta t+X_t$。$(1-L)^d\phi(L)X_t=\theta(L)\epsilon_t$。
其中 $d$ 为非负整数，$\phi(z)=0$ 的所有根均在单位圆外，$\epsilon_t$ 为白噪声。
对于具有恰好 $d$ 个单位根的最简表示，还要求 $\theta(1)\ne0$，并排除 AR 与 MA 多项式的公共因子。

**※【定义】** $d$ 阶单整(integrated of order d)：
若序列需要恰好 $d$ 次差分才能成为平稳过程，则称其为 $d$ 阶单整，记作 $y_t\sim I(d)$。
在通常的随机单整定义下，应先适当处理确定性项，并要求不存在单位根抵消。
若 $y_t\sim I(d)$，则 $\Delta^d y_t\sim I(0)$；其中 $I(0)$ 表示不含随机单位根的平稳过程。

**※【性质】** 对 $\operatorname{ARIMA}(p,d,q)$ 过程作 $d$ 次差分，可得到平稳的 $\operatorname{ARMA}(p,q)$ 过程，允许包含常数均值项。
由 $\Delta=1-L$，有 $\Delta^d y_t=\Delta^d(y_0+\delta t)+\Delta^d X_t$。
当 $d=1$ 时，$\phi(L)\Delta y_t=\phi(1)\delta+\theta(L)\epsilon_t$。
当 $d\ge2$ 时，线性确定性趋势被完全消除，因此 $\phi(L)\Delta^d y_t=\theta(L)\epsilon_t$。
当 $d=0$ 时，$X_t$ 已平稳；若 $\delta\ne0$，$y_t$ 仍含确定性趋势，需要去趋势。

## §6 为什么需要单位根检验

考虑线性回归模型 $y_t=a_0+a_1z_t+e_t$。其中 $y_t$ 为被解释变量，$z_t$ 为解释变量，$e_t$ 为回归误差。

| 单整性质                              | 含义                   | 回归结果        |
| --------------------------------- | -------------------- | ----------- |
| $y_t,z_t\sim I(0)$                | 平稳回归，可在适当条件下使用常规推断   | 一致收敛，误差正态   |
| $y_t,z_t,e_t\sim I(1)$            | 可能出现伪回归，通常考虑一阶差分     | 不一致收敛，误差非正态 |
| $y_t,z_t\sim I(1)$，$e_t\sim I(0)$ | 两变量协整                | 一致收敛，误差非正态  |
| $y_t,z_t$ 单整阶数不同                  | 不能直接解释为同阶单整变量之间的协整关系 |             |

补充说明：不同单整阶数不意味着任何模型都无意义，而是通常不能直接对原始水平序列建立非退化的标准同阶协整关系；需重新设定模型或变换变量。

### §6.1 情形一：两个序列均平稳

经典时间序列回归条件：
-   $y_t$ 与 $z_t$ 均为平稳序列。
-   误差具有零条件均值和有限方差。
-   误差可能存在序列相关性。

在正则条件下，OLS 估计量可具有渐近正态分布。
若误差存在异方差或序列相关性，通常需要使用异方差与自相关一致的协方差估计(heteroskedasticity and autocorrelation consistent covariance estimation, HAC) 等适当方法。不能仅由平稳性推出常规 OLS 标准误有效。

**※【例题】** 平稳 AR(1) 模型的蒙特卡洛模拟(Monte Carlo simulation)。
真实数据生成过程为 $y_t=0.5y_{t-1}+\epsilon_t$，其中 $\epsilon_t\overset{\mathrm{i.i.d.}}{\sim}N(0,1)$。
每次模拟的样本量为 $T=1000$，重复模拟 $10000$ 次。
每次将 $y_t$ 对常数项与 $y_{t-1}$ 回归，估计 AR 系数 $a_1$，其真值为 $0.5$，考察 $\hat a_1-a_1$ 的抽样分布。
由于 $|0.5|<1$，该 AR(1) 存在因果平稳解；在平稳初始化或初始影响可忽略的情况下，模拟表明估计误差的抽样分布可以很好地用正态分布近似，常规渐近 $t$ 检验与 $F$ 检验适用。


### §6.2 情形二：伪回归

**※【定义】** 伪回归(spurious regression)：
对不存在相应真实关系的非平稳变量进行水平回归，可能得到较高的决定系数 $R^2$ 和表面显著的 $t$ 统计量，但这些结果不能按通常的回归理论解释。

**※【例题】** 两个相互独立的随机游走之间的回归。
$y_t=y_{t-1}+\epsilon_{yt}$，其中 $\epsilon_{yt}\overset{\mathrm{i.i.d.}}{\sim}N(0,1)$。
$z_t=z_{t-1}+\epsilon_{zt}$，其中 $\epsilon_{zt}\overset{\mathrm{i.i.d.}}{\sim}N(0,1)$。
两组扰动相互独立，样本量 $T=1000$；在初始值固定，或初始值彼此独立且独立于两组扰动时，两序列也相互独立。将 $y_t$ 对常数项与 $z_t$ 回归，得到 $\hat y_t=23.94+0.905z_t$，$R^2=0.4069$。
回归结果：

| 变量   |     系数 |   标准误 | $t$ 统计量 | 软件显示的 $p$ 值 |
|--------|---------:|---------:|-----------:|------------------:|
| 常数项 | 23.94305 | 1.108512 |   21.59928 |            0.0000 |
| $z_t$  | 0.905289 | 0.034597 |   26.16634 |            0.0000 |

其他结果：$R^2=0.406898$，调整后 $R^2=0.406303$，$F=684.6775$，Durbin–Watson 统计量为 $0.027262$。

尽管斜率估计看似高度显著，但两个随机游走相互独立，且回归残差非平稳，因此这是伪回归。OLS 斜率不能按通常的平稳回归一致性理论解释，常规 $t$、$F$ 统计量的参考分布也不再有效。表中的软件 $p$ 值不代表有效的显著性证据。

对于这一情形，建议考虑一阶差分回归：$\Delta y_t=b_0+b_1\Delta z_t+\eta_t$。
本例中 $\Delta y_t=\epsilon_{yt}$、$\Delta z_t=\epsilon_{zt}$，两者平稳且相互独立，不存在由随机趋势造成的伪相关。

### §6.3 情形三：协整

**※【定义】** 协整(cointegration)：
若两个序列均为 $I(1)$，但存在非退化的线性组合使其成为 $I(0)$，则称两个序列协整。
对于回归 $y_t=a_0+a_1z_t+e_t$，若 $y_t,z_t\sim I(1)$，而 $e_t=y_t-a_0-a_1z_t\sim I(0)$，则两变量存在长期均衡关系。

**※【例题】** 协整回归的蒙特卡洛模拟。
真实模型为 $y_t=z_t+e_t$，其中 $e_t\overset{\mathrm{i.i.d.}}{\sim}N(0,1)$，$y_t,z_t\sim I(1)$。
每次模拟样本量为 $T=1000$，重复模拟 $10000$ 次。将 $y_t$ 对常数项与 $z_t$ 回归，估计斜率 $a_1$，真值为 $1$。
由于 $y_t-z_t=e_t\sim I(0)$，两变量协整。
指出，实际数据中的 $e_t$ 通常可能与 $z_t$ 相关。
模拟得到的 $\hat a_1-a_1$ 抽样分布左偏，难以用正态分布近似，常规 $t$、$F$ 推断不适用。

补充说明：协整回归与伪回归不同，适当条件下 OLS 可以一致甚至超一致(super-consistent)，但常规统计推断一般仍需处理内生性、序列相关性及非标准极限分布等问题。

### §6.4 单位根检验的作用

单位根决定了序列的持续性、方差性质及回归估计量的渐近分布。两个互不相关的随机趋势序列也可能得到较高的 $R^2$。

因此，在对经济金融序列建立回归模型前，应判断变量的平稳性和单整阶数；若变量均为 $I(1)$，还应区分伪回归与协整关系。不能直接使用平稳回归的常规 $t$、$F$ 临界值对非平稳水平回归作推断。

## §7 Dickey–Fuller 单位根检验

**※【定义】** Dickey–Fuller 检验(Dickey–Fuller test, DF)：
通过检验自回归多项式是否在 $z=1$ 处具有单位根，判断序列是否含正单位根。
设 $\epsilon_t$ 独立同分布，均值为零，方差为 $\sigma^2>0$。定义 $\tilde\rho=\rho-1$。

### §7.1 三种回归设定

**情形 I：无常数项、无时间趋势**

$y_t=\rho y_{t-1}+\epsilon_t$。
等价地，$\Delta y_t=\tilde\rho y_{t-1}+\epsilon_t$。
$H_{0}:\rho=1$ random walk
$H_{1}:\rho<1$ 平稳的 AR(1)，均值为 0

**情形 II：含常数项、无时间趋势**

$y_t=\alpha+\rho y_{t-1}+\epsilon_t$。
等价地，$\Delta y_t=\alpha+\tilde\rho y_{t-1}+\epsilon_t$。
$H_{0}:\rho=1,\alpha=0$ random walk
$H_{1}:\rho<1,\alpha \neq 0$ 平稳的 AR(1)，均值非零


**情形 III：含常数项与线性时间趋势**

$y_t=\alpha+\beta t+\rho y_{t-1}+\epsilon_t$。
等价地，$\Delta y_t=\alpha+\beta t+\tilde\rho y_{t-1}+\epsilon_t$。
$H_{0}:\rho=1,\beta=0$ random walk
$H_{1}:\rho<1,\beta \neq 0$ 平稳的 AR(1)，均值非零

三种情形均检验 $H_0:\rho=1$，$H_1:\rho<1$。
等价地，$H_0:\tilde\rho=0$，$H_1:\tilde\rho<0$。

补充条件：将备择解释为稳定 AR(1) 时，需排除负单位根和负向爆炸根，即通常限制 $-1<\rho<1$。DF 检验针对正单位根，而不是所有可能的非平稳形式。

不同确定性项的经济含义：

| 设定 | 正单位根下的模型                                                           | 稳定备择下的模型       |
|------------------------|------------------------|------------------------|
| I    | 无漂移随机游走                                                             | 零均值平稳 AR(1)       |
| II   | 可带漂移的随机游走                                                         | 围绕常数均值波动       |
| III  | 若 $\beta=0$，为可带漂移随机游走；若 $\beta\ne0$，还会累积出二次确定性趋势 | 围绕线性确定性趋势波动 |

### §7.2 检验统计量与非标准分布

**※【性质】** 在通常的 DF 单位根原假设及其确定性项设定下，DF 回归的单位根系数估计量及其 $t$ 统计量具有 **非标准极限分布**，不能直接使用通常的 Student $t$ 分布临界值。

估计差分形式的回归后，计算 $\tau_{\mathrm{DF}}=\hat{\tilde\rho}/\operatorname{SE}(\hat{\tilde\rho})=(\hat\rho-1)/\operatorname{SE}(\hat\rho)$。
这是左尾检验：若 $\tau_{\mathrm{DF}}$ 小于相应 DF 临界值，则拒绝正单位根原假设；否则不能拒绝。

强调单位根下常规正态近似失效。更准确地说，这里主要针对单位根系数及相关检验统计量，而非断言回归中所有参数在所有条件下都不存在正态极限。

还列出两类联合假设检验：
-   情形 II：$H_0:\alpha=0,\rho=1$，即无漂移的正单位根。
-   情形 III：$H_0:\beta=0,\rho=1$，即无额外时间趋势项的正单位根。

可构造 OLS 的 $F$ 型联合检验统计量，但其原假设下的极限分布不是常规 $F$ 分布，应使用对应的 DF 联合检验临界值。

## §8 增广 Dickey–Fuller 单位根检验（ADF）

### §8.1 存在序列相关性的单位根过程

普通 DF 检验假设回归扰动独立同分布。但这往往是不合理的。
更一般的随机趋势模型为 $y_t=\delta+y_{t-1}+u_t$。其中 $u_t$ 为平稳的 $\operatorname{ARMA}(p,q)$ 过程。

若 $\Delta y_t$ 存在未被建模的序列相关性，则简单 DF 回归的误差可能自相关，原有 DF 检验的分布条件不再满足。

**※【定义】** 增广 Dickey–Fuller 检验(augmented Dickey–Fuller test, ADF)：
在 DF 回归中加入被解释变量的滞后差分项，以控制误差中的序列相关性。

### §8.2 从 AR(p) 到 ADF 回归

设真实过程为 $(1-\phi_1L-\phi_2L^2-\cdots-\phi_pL^p)y_t=\alpha+\epsilon_t$。
其中 $\epsilon_t$ 独立同分布，均值为零，方差为 $\sigma^2>0$，且具有有限四阶矩。

**※【命题】** AR(p) 的差分重参数化：
定义 $\rho=\sum_{i=1}^p\phi_i$。$\eta_j=-\sum_{i=j+1}^p\phi_i$，其中 $j=1,\ldots,p-1$。$\tilde\rho=\rho-1$。
则原模型可等价地写为 $y_t=\alpha+\rho y_{t-1}+\sum_{j=1}^{p-1}\eta_j\Delta y_{t-j}+\epsilon_t$。
进一步得到 $\Delta y_t=\alpha+\tilde\rho y_{t-1}+\sum_{j=1}^{p-1}\eta_j\Delta y_{t-j}+\epsilon_t$。

**※【命题】** 正单位根条件等价于 $\rho=1$，也即 $\tilde\rho=0$。

ADF 回归只需要检验滞后水平项的系数，而无须分别检验所有原 AR 系数。将拒绝正单位根解释为平稳时，仍需假设其余 AR 根在单位圆外，并排除更高阶单位根等情形。

### §8.3 三种 ADF 回归设定

记 $m=p-1$ 为差分项的滞后阶数。对于一般 ARMA 误差，也可选取适当的 $m$ 进行有限阶 AR 近似。

情形 I：无常数项、无时间趋势。$\Delta y_t=\tilde\rho y_{t-1}+\sum_{j=1}^m\eta_j\Delta y_{t-j}+\epsilon_t$。
情形 II：含常数项、无时间趋势。$\Delta y_t=\alpha+\tilde\rho y_{t-1}+\sum_{j=1}^m\eta_j\Delta y_{t-j}+\epsilon_t$。
情形 III：含常数项与线性时间趋势。$\Delta y_t=\alpha+\beta t+\tilde\rho y_{t-1}+\sum_{j=1}^m\eta_j\Delta y_{t-j}+\epsilon_t$。

三种情形的单位根检验均为 $H_0:\tilde\rho=0$，$H_1:\tilde\rho<0$。

### §8.4 ADF 统计量及其分布

**※【性质】** 若增广回归的滞后阶数足以控制序列相关性，并满足相应的正则条件，则 $\tau_{\mathrm{ADF}}=\hat{\tilde\rho}/\operatorname{SE}(\hat{\tilde\rho})$

在单位根原假设下具有与对应确定性项设定的 DF 检验相同的渐近分布，不需要再对已由滞后差分项处理的序列相关性作额外调整。

情形 II 的联合假设 $H_0:\alpha=0,\rho=1$ 
情形 III 的联合假设 $H_0:\beta=0,\rho=1$
也可构造相应的 $F$ 型统计量，其渐近分布与对应 DF 联合检验一致，而不是通常的 $F$ 分布。
当 $m=0$ 时，ADF 退化为普通 DF 检验。

### §8.5 滞后阶数选择

给出两类方法：
-   信息准则：AIC，BIC。
-   显著性检验：对高阶滞后差分项进行 $t$ 检验或对若干滞后项进行联合 $F$ 检验。

实际步骤：
1.  确定常数项、趋势项等确定性成分，以及候选最大滞后阶数 $m_{\max}$。
2.  估计不同 $m$ 对应的 ADF 回归，使用信息准则或逐步显著性检验选择滞后阶数。
3.  检查残差是否仍有明显序列相关性。
4.  计算 $\tau_{\mathrm{ADF}}$，使用与确定性项设定相匹配的单位根临界值或 $p$ 值作判断。

滞后阶数过小可能无法充分消除残差相关性，过大则会损失自由度并降低检验功效。

## §9 爆炸性过程

**※【定义】** 爆炸性过程(explosive process)：
在AR(1) 语境下，指 $\rho>1$ 的自回归过程。
设 $y_t=\rho y_{t-1}+\epsilon_t$。
迭代可得 $y_t=\rho^t y_0+\sum_{i=1}^t\rho^{t-i}\epsilon_i$。
冲击 $\epsilon_i$ 对 $y_{i+h}$ 的影响为 $\rho^h\epsilon_i$。当 $\rho>1$ 时，冲击不仅不会消失，反而会随时间不断放大。

对比稳定 AR(1) 与正单位根：

| 参数条件             | 冲击的传导系数 | 冲击的长期影响 |
|----------------------|----------------|----------------|
| $\lvert\rho\rvert<1$ | $\rho^h$       | 趋于零         |
| $\rho=1$             | $1$            | 永久保留       |
| $\rho>1$             | $\rho^h$       | 持续放大       |

主要研究正单位根而非爆炸性过程，因为持续爆炸的动态不适合描述许多通常的经济金融序列，且冲击不断放大的性质不符合这些模型的常规长期设定。

## §10 高阶单整的检验

仅检验原序列是否含正单位根，并不能区分 $I(1)$ 与 $I(2)$ 等更高阶单整过程。
先对 $y_t$ 建立 DF 回归 $\Delta y_t=\tilde\rho y_{t-1}+\epsilon_t$。

检验 $H_0:\tilde\rho=0$，$H_1:\tilde\rho<0$。若拒绝原假设，在其余根稳定且确定性项正确设定的前提下，可认为不存在所检验的正单位根。

若不能拒绝，则继续检验 $\Delta y_t$ 是否含单位根：$\Delta^2 y_t=\tilde\rho\Delta y_{t-1}+\epsilon_t$。
若存在序列相关性，则加入 $\Delta^2 y_t$ 的滞后项，并按需要纳入确定性项。
此时检验的是 $\Delta y_t$ 是否含单位根；
在候选单整阶数为 1 或 2 时，可写为 $H_0:y_t\sim I(2)$，$H_1:y_t\sim I(1)$。
若仍不能拒绝，则进一步对二阶差分进行单位根检验。

**※【性质】** 逐阶差分检验的基本判断逻辑：
记 $w_t^{(j)}=\Delta^j y_t$，其中 $j=0,1,2,\ldots$。对各阶差分序列依次进行单位根检验：
-   原序列拒绝单位根：支持 $I(0)$（若含确定性趋势，则应解释为相应的趋势平稳备择）。
-   原序列不拒绝，而一阶差分拒绝：支持 $I(1)$。
-   原序列与一阶差分均不拒绝，而二阶差分拒绝：支持 $I(2)$。
-   若更高阶差分仍不拒绝，则继续检验。

不能拒绝原假设不等于证明单位根存在；以上为在适当模型设定下的实证判断流程，而非对单整阶数的逻辑证明。对于可能存在多个单位根的序列，标准 DF/ADF 渐近分布的适用条件也需谨慎处理。

![[3_1 高阶单整.png|500]]
## §11 其他单位根检验方法

-   Phillips–Perron 检验(Phillips–Perron test, PP)：Phillips 与 Perron（1988），Testing for a Unit Root in Time Series Regression。
-   广义最小二乘去趋势 DF 检验(Dickey–Fuller generalized least squares test, DF-GLS)：Elliott、Rothenberg 与 Stock（1996），Efficient Tests for an Autoregressive Unit Root。
-   季节单位根检验：Hylleberg、Engle、Granger 与 Yoo（1990），Seasonal Integration and Cointegration；针对季节性单整问题。
-   面板单位根检验(panel unit root test)：Im、Pesaran 与 Shin（2003），Testing for Unit Roots in Heterogeneous Panels。
