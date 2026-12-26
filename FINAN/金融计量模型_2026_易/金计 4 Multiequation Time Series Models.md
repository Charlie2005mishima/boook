> 结构 VAR 与简约式 VAR → 结构识别 → 多元弱平稳性与互相关 → VAR 的估计、预测与脉冲响应 → 阶数选择、Granger 因果检验及残差诊断 → GDP 增长率与期限利差实证。
>
> #金融计量 #时间序列 #VAR #Granger因果 #脉冲响应

## §2 向量自回归模型(Vector Autoregression, VAR)

### §2.1 结构 VAR 与简约式 VAR

**※【定义】** 结构向量自回归模型(structural vector autoregression, SVAR)

考虑两个内生变量 $y_t$ 与 $x_t$，一阶结构 VAR 为
$\begin{cases}y_t=c_{10}+b_{12}^{(0)}x_t+b_{11}^{(1)}y_{t-1}+b_{12}^{(1)}x_{t-1}+\epsilon_{yt},\\ x_t=c_{20}+b_{21}^{(0)}y_t+b_{21}^{(1)}y_{t-1}+b_{22}^{(1)}x_{t-1}+\epsilon_{xt},\\ \begin{pmatrix}\epsilon_{yt}\\\epsilon_{xt}\end{pmatrix}\overset{\mathrm{i.i.d.}}{\sim}N\left(\mathbf 0,\begin{pmatrix}\sigma_y^2&0\\0&\sigma_x^2\end{pmatrix}\right)\end{cases}$ (1)

其中 $c_{10},c_{20}$ 为常数项；$b_{ij}^{(0)}$ 表示同期影响，$b_{ij}^{(1)}$ 表示滞后一期的影响；
$\epsilon_{yt},\epsilon_{xt}$ 为结构冲击(structural shock)。

结构冲击相互不相关（在联合正态假设下也相互独立），
且与过去的内生变量不相关。
对于因果模型，通常假设结构冲击与历史信息集独立。

模型包含同期及跨期反馈：
- 若 $b_{12}^{(0)}\ne0$，冲击 $\epsilon_{xt}$ 可通过同期的 $x_t$ 间接影响 $y_t$。
- 若 $b_{21}^{(0)}\ne0$，冲击 $\epsilon_{yt}$ 可通过同期的 $y_t$ 间接影响 $x_t$。

由于方程右侧包含同期内生变量，通常不能直接逐方程使用普通最小二乘法一致地估计结构参数。例如，将 $x_t$ 对其他变量的结构方程代入 $y_t$ 的方程后，$x_t$ 通常包含 $\epsilon_{yt}$ 的信息，导致解释变量与误差项相关。若某方程的同期解释变量恰好外生，则该方程可以例外。

令 $z_t=\begin{pmatrix}y_t\\x_t\end{pmatrix},\quad c=\begin{pmatrix}c_{10}\\c_{20}\end{pmatrix},\quad \epsilon_t=\begin{pmatrix}\epsilon_{yt}\\\epsilon_{xt}\end{pmatrix}$，
$B_0=\begin{pmatrix}1&-b_{12}^{(0)}\\-b_{21}^{(0)}&1\end{pmatrix},\quad B_1=\begin{pmatrix}b_{11}^{(1)}&b_{12}^{(1)}\\b_{21}^{(1)}&b_{22}^{(1)}\end{pmatrix},\quad D=\begin{pmatrix}\sigma_y^2&0\\0&\sigma_x^2\end{pmatrix}$。
则 (1) 可以写为矩阵形式
$B_0z_t=c+B_1z_{t-1}+\epsilon_t,\quad \epsilon_t\overset{\mathrm{i.i.d.}}{\sim}N(\mathbf 0,D)$ (2)

**※【定义】** 简约式向量自回归模型(reduced-form VAR)
若 $\det(B_0)=1-b_{12}^{(0)}b_{21}^{(0)}\ne0$，则 $B_0$ 可逆。
左乘 $B_0^{-1}$，将同期内生变量移至方程左侧：
$z_t=B_0^{-1}c+B_0^{-1}B_1z_{t-1}+B_0^{-1}\epsilon_t$ (3)
其中
$B_0^{-1}=\frac{1}{1-b_{12}^{(0)}b_{21}^{(0)}}\begin{pmatrix}1&b_{12}^{(0)}\\b_{21}^{(0)}&1\end{pmatrix}$。

定义简约式参数与创新项
$\Phi_0=B_0^{-1}c,\quad \Phi_1=B_0^{-1}B_1,\quad a_t=B_0^{-1}\epsilon_t,\quad \Sigma=B_0^{-1}DB_0^{-\top}$ (4)

得到简约式 VAR(1)：
$z_t=\Phi_0+\Phi_1z_{t-1}+a_t,\quad a_t\overset{\mathrm{i.i.d.}}{\sim}N(\mathbf 0,\Sigma)$ (5)
记 $\Phi_0=(\phi_{10},\phi_{20})^\top$，$\Phi_1=(\phi_{ij}^{(1)})_{2\times2}$，则 (5) 等价于
$\begin{cases}y_t=\phi_{10}+\phi_{11}^{(1)}y_{t-1}+\phi_{12}^{(1)}x_{t-1}+a_{1t},\\ x_t=\phi_{20}+\phi_{21}^{(1)}y_{t-1}+\phi_{22}^{(1)}x_{t-1}+a_{2t}\end{cases}$。

简约式方程不显式表示同期依赖，而是将其包含在参数及创新项的协方差矩阵中。其右侧只包含滞后变量，创新项与过去变量不相关，因此在适当正则条件下可使用 OLS 估计。

**※【性质】** 简约式创新项一般在同一期相关。
由 (4) 可得 $\operatorname{Cov}(a_{1t},a_{2t})=\frac{b_{21}^{(0)}\sigma_y^2+b_{12}^{(0)}\sigma_x^2}{(1-b_{12}^{(0)}b_{21}^{(0)})^2}$。
若 $b_{12}^{(0)}=b_{21}^{(0)}=0$，则同期创新项不相关。
反之，协方差为零并不必然说明两个同期结构系数均为零，因为可能发生抵消。

结构 VAR 用于分析经济结构、同时性及结构冲击的传导；
若目的仅为预测，通常直接估计简约式 VAR 即可。

### §2.2 结构 VAR 的识别

**※【定义】** 识别(identification)
若观测数据所确定的简约式参数能够唯一确定结构参数，则称结构模型被识别。
由 (4)：$c=B_0\Phi_0,\quad B_1=B_0\Phi_1,\quad D=B_0\Sigma B_0^\top$。
因此，一旦确定 $B_0$，就可以恢复其他结构参数。

**※【性质】** 无额外限制的二变量 SVAR(1) 通常不可识别。
**证明**
结构模型有 $2$ 个截距、$4$ 个滞后系数、$2$ 个同期系数及 $2$ 个结构冲击方差，共 $10$ 个未知参数。简约式模型有 $2$ 个截距、$4$ 个滞后系数及对称协方差矩阵 $\Sigma$ 的 $3$ 个独立元素，共 $9$ 个可识别参数。
等价地，$D$ 为对角矩阵要求 $(B_0\Sigma B_0^\top)_{12}=0$，只提供一个关于两个同期系数的限制。一般仍存在自由度，至少需要一个额外的独立识别限制。

**※【定义】** Sims 递归排序(recursive ordering)
根据经济理论对同期系数施加零约束。
例如令 $b_{12}^{(0)}=0$，则
$B_0=\begin{pmatrix}1&0\\-b_{21}^{(0)}&1\end{pmatrix},\quad B_0^{-1}=\begin{pmatrix}1&0\\b_{21}^{(0)}&1\end{pmatrix}$。
这意味着 $x_t$ 不能同期影响 $y_t$，但 $y_t$ 可以同期影响 $x_t$；跨期反馈仍可存在。

**※【性质】** 利用 Cholesky 分解(Cholesky decomposition) 识别递归结构 VAR。
若 $\Sigma$ 正定，则存在唯一的单位下三角矩阵 $L$ 和正对角矩阵 $G$，使得 $\Sigma=LGL^\top$
这里采用单位下三角的分解形式，即 $LDL^\top$ 分解；普通 Cholesky 因子为 $LG^{1/2}$

在上述递归约束下，比较 (4) 与分解结果：
$B_0^{-1}=L,\quad D=G,\quad c=L^{-1}\Phi_0,\quad B_1=L^{-1}\Phi_1$。
具体而言，若 $\Sigma=\begin{pmatrix}s_{11}&s_{12}\\s_{12}&s_{22}\end{pmatrix}$，则
$L=\begin{pmatrix}1&0\\s_{12}/s_{11}&1\end{pmatrix},\quad G=\begin{pmatrix}s_{11}&0\\0&s_{22}-s_{12}^2/s_{11}\end{pmatrix}$。
可得到 $b_{21}^{(0)}=s_{12}/s_{11}$、$\sigma_y^2=s_{11}$、$\sigma_x^2=s_{22}-s_{12}^2/s_{11}$。

改变变量排序会改变同期识别约束，从而可能改变结构参数及结构脉冲响应。递归排序必须具有经济解释，不能将 Cholesky 分解本身视为对因果关系的证明。

VAR 是单变量 AR 模型向多变量动态时间序列的自然推广，适于研究金融经济变量之间的动态联系和联合预测。其预测表现取决于变量选择、模型设定及样本量。

### §2.3 多元弱平稳性与互协方差矩阵

**※【定义】** 多元弱平稳性(multivariate weak stationarity)
设 $z_t=(y_t,x_t)^\top$。若其均值向量与所有滞后阶数的协方差矩阵均不依赖于具体时间 $t$，且二阶矩有限，则称 $z_t$ 弱平稳。
均值向量为 $E(z_t)=\begin{pmatrix}E(y_t)\\E(x_t)\end{pmatrix}=\mu$ (6)
同期协方差矩阵为 $\operatorname{Var}(z_t)=\begin{pmatrix}\operatorname{Var}(y_t)&\operatorname{Cov}(y_t,x_t)\\\operatorname{Cov}(x_t,y_t)&\operatorname{Var}(x_t)\end{pmatrix}=\Gamma_0$ (7)

注意：各分量分别弱平稳，还不必然保证向量联合弱平稳；必须进一步要求各分量之间的跨期协方差仅依赖于滞后阶数。

**※【定义】** 滞后 $k$ 阶互协方差矩阵(cross-covariance matrix)

$\Gamma_k=E[(z_t-\mu)(z_{t-k}-\mu)^\top]=\begin{pmatrix}\Gamma_{11}(k)&\Gamma_{12}(k)\\\Gamma_{21}(k)&\Gamma_{22}(k)\end{pmatrix}=\begin{pmatrix}\operatorname{Cov}(y_t,y_{t-k})&\operatorname{Cov}(y_t,x_{t-k})\\\operatorname{Cov}(x_t,y_{t-k})&\operatorname{Cov}(x_t,x_{t-k})\end{pmatrix}$ (8)

对于弱平稳向量序列，$\Gamma_k$ 不依赖于 $t$。

**※【性质】** $\Gamma_0$ 为对称半正定矩阵，但 $k\ne0$ 时，$\Gamma_k$ 一般不对称。
由协方差的转置性质及平稳性，$\Gamma_{-k}=\Gamma_k^\top$。

### §2.4 领先—滞后关系与互相关矩阵

**※【定义】** 滞后 $k$ 阶互相关矩阵(cross-correlation matrix, CCM)
设各分量的方差均为正，定义
$\rho_k=\begin{pmatrix}\rho_{11}(k)&\rho_{12}(k)\\\rho_{21}(k)&\rho_{22}(k)\end{pmatrix}=\begin{pmatrix}\operatorname{Corr}(y_t,y_{t-k})&\operatorname{Corr}(y_t,x_{t-k})\\\operatorname{Corr}(x_t,y_{t-k})&\operatorname{Corr}(x_t,x_{t-k})\end{pmatrix}$ (9)

若记 $S=\operatorname{diag}(\sqrt{\Gamma_{11}(0)},\sqrt{\Gamma_{22}(0)})$，则 $\rho_k=S^{-1}\Gamma_kS^{-1}$。

**※【性质】** 互相关矩阵可描述领先—滞后关系(lead-lag relationship)。
- 当 $k>0$ 且 $\rho_{12}(k)\ne0$ 时，称 $x_t$ 在滞后 $k$ 阶意义下领先 $y_t$。
- 当 $k>0$ 且 $\rho_{21}(k)\ne0$ 时，称 $y_t$ 领先 $x_t$。
- 两个方向都存在领先关系时，称两序列具有反馈。
- $\rho_{11}(k)$ 与 $\rho_{22}(k)$ 分别为两个序列的自相关函数。

互相关非零只说明边际线性相关，不代表控制其他历史变量后仍有预测增量，更不代表结构因果关系。

**※【性质】** 互协方差和互相关矩阵可以由对应的样本矩估计。
设样本为 $z_1,\ldots,z_T$，样本均值为 $\bar z=T^{-1}\sum_{t=1}^Tz_t$。
对于 $k\ge0$，一种常用估计为 $\hat\Gamma_k=\frac1T\sum_{t=k+1}^T(z_t-\bar z)(z_{t-k}-\bar z)^\top$。

记 $\hat S$ 为由 $\hat\Gamma_0$ 的对角元素开方组成的对角矩阵，则 $\hat\rho_k=\hat S^{-1}\hat\Gamma_k\hat S^{-1}$。也可采用按有效样本数归一化的样本协方差约定。
### §2.5 VAR(1) 的平稳性条件

**※【定理】** VAR(1) 的因果弱平稳解存在条件
考虑 $z_t=\Phi_0+\Phi_1z_{t-1}+a_t$，其中 $a_t$ 为零均值向量白噪声，具有正定的有限协方差矩阵 $\Sigma$，并且与过去的 $z_t$ 正交。以下条件等价：
1. 特征方程 $\det(I-\Phi_1\lambda)=0$ 的所有根均位于单位圆外。
2. AR 特征多项式的逆根均在单位圆内。
3. 矩阵 $\Phi_1$ 的所有特征值的模均小于 $1$，即谱半径 $\rho(\Phi_1)<1$。

在这些条件下，存在唯一的因果弱平稳解。

对于二元 VAR(1)，
$\det(I-\Phi_1\lambda)=(1-\phi_{11}^{(1)}\lambda)(1-\phi_{22}^{(1)}\lambda)-\phi_{12}^{(1)}\phi_{21}^{(1)}\lambda^2$。
平稳性不仅取决于各变量自身的 AR 系数，也取决于交叉项。若 $\phi_{12}^{(1)}=0$ 或 $\phi_{21}^{(1)}=0$，矩阵为三角矩阵，此时条件简化为 $|\phi_{11}^{(1)}|<1$ 且 $|\phi_{22}^{(1)}|<1$。

### §2.6 估计与预测

简约式 VAR 的每个方程都只以过去的内生变量为解释变量，可以分别使用 OLS，也可采用似不相关回归(seemingly unrelated regression, SUR) 联合估计。

当各方程具有完全相同的解释变量且不存在跨方程约束时，标准 SUR 与逐方程 OLS 的系数估计相同，即使同期误差相关；不同方程采用不同的限制时，SUR 可能提高估计效率。

**※【性质】** VAR(1) 的多步预测
设 $E_t(\cdot)=E(\cdot\mid\mathcal F_t)$ 为基于时刻 $t$ 信息的条件期望。假设 $E(a_{t+j}\mid\mathcal F_t)=0$，其中 $j\ge1$，在已知参数的条件下：
- 一步预测：$E_t(z_{t+1})=\Phi_0+\Phi_1z_t$。
- 两步预测：$E_t(z_{t+2})=\Phi_0+\Phi_1E_t(z_{t+1})=\Phi_0+\Phi_1\Phi_0+\Phi_1^2z_t$。
- $h$ 步预测：$E_t(z_{t+h})=\Phi_0+\Phi_1E_t(z_{t+h-1})$。
递推可得 $E_t(z_{t+h})=\sum_{j=0}^{h-1}\Phi_1^j\Phi_0+\Phi_1^hz_t$。
对于稳定 VAR(1)，
利用 $\mu=\Phi_0+\Phi_1\mu$，得到 $E_t(z_{t+h})=\mu+\Phi_1^h(z_t-\mu)$。
由于 $\Phi_1^h\to0$，长期预测趋于无条件均值 $\mu$。如果只假设白噪声的跨期不相关性，而不假设条件均值为零，上述递推应解释为最佳线性预测。

### §2.7 向量移动平均表示与脉冲响应函数

**※【性质】** 平稳 VAR(1) 的无限阶向量移动平均表示(vector moving average, VMA)
设 $z_t=\Phi_0+\Phi_1z_{t-1}+a_t$，且 $\rho(\Phi_1)<1$。记 $\mu=(I-\Phi_1)^{-1}\Phi_0$，
则 $z_t=\mu+\sum_{s=0}^{\infty}\Psi_sa_{t-s},\quad \Psi_s=\Phi_1^s,\quad \Psi_0=I$。

**证明**
由中心化模型 $z_t-\mu=\Phi_1(z_{t-1}-\mu)+a_t$，
迭代 $n$ 次：$z_t-\mu=\Phi_1^n(z_{t-n}-\mu)+\sum_{s=0}^{n-1}\Phi_1^sa_{t-s}$。
由于平稳解二阶矩有限且 $\Phi_1^n\to0$，第一项在均方意义下趋于零，从而得到 VMA 表示。

**※【定义】** 脉冲响应函数(impulse response function, IRF)
IRF 描述某一时期的单位冲击对当前与未来各变量的影响。
在二元 VAR(1) 中，记 $\Psi_s=\begin{pmatrix}\psi_{11}(s)&\psi_{12}(s)\\\psi_{21}(s)&\psi_{22}(s)\end{pmatrix}$。
则 $\psi_{11}(s)=\frac{\partial y_t}{\partial a_{1,t-s}},\, \psi_{12}(s)=\frac{\partial y_t}{\partial a_{2,t-s}}$，$\psi_{21}(s)=\frac{\partial x_t}{\partial a_{1,t-s}},\, \psi_{22}(s)=\frac{\partial x_t}{\partial a_{2,t-s}}$。

**※【性质】** 结构冲击的脉冲响应函数
若能够识别 $a_t=B_0^{-1}\epsilon_t$，则 $z_t=\mu+\sum_{s=0}^{\infty}\Phi_1^sB_0^{-1}\epsilon_{t-s}$ (10)
定义结构响应矩阵
$\Pi_s=\Phi_1^sB_0^{-1}=\begin{pmatrix}\pi_{11}(s)&\pi_{12}(s)\\\pi_{21}(s)&\pi_{22}(s)\end{pmatrix}$。

相应元素为 $\pi_{11}(s)=\frac{\partial y_t}{\partial\epsilon_{y,t-s}},\quad \pi_{12}(s)=\frac{\partial y_t}{\partial\epsilon_{x,t-s}}$，$\pi_{21}(s)=\frac{\partial x_t}{\partial\epsilon_{y,t-s}},\quad \pi_{22}(s)=\frac{\partial x_t}{\partial\epsilon_{x,t-s}}$。

特别地，$\Pi_0=B_0^{-1}$，直接表示结构冲击的同期影响；$\Pi_s=\Phi_1^s\Pi_0$ 表示这些同期影响在简约式动态系统中的后续传播。

## §3 假设检验(Hypothesis Tests)

### §3.1 多元 VAR(p) 与模型选择

**※【定义】** $k$ 维 $p$ 阶向量自回归模型
$z_t=\Phi_0+\Phi_1z_{t-1}+\cdots+\Phi_pz_{t-p}+a_t,\quad p\ge1$ (11)
其中 $z_t,\Phi_0,a_t\in\mathbb R^k$，$\Phi_j\in\mathbb R^{k\times k}$；$a_t$ 为均值零、协方差矩阵为 $\Sigma$、跨期不相关的向量创新序列。
每个方程包含 $kp$ 个滞后系数与一个截距；整个系统共有 $k^2p+k$ 个回归系数，另有协方差矩阵的 $k(k+1)/2$ 个独立元素。

**※【性质】** VAR(p) 的因果平稳条件
矩阵特征多项式 $\Phi(z)=I_k-\Phi_1z-\cdots-\Phi_pz^p$.
满足 $\det\Phi(z)=0$ 的全部有限根均在单位圆外，等价于伴随矩阵(companion matrix)

$A=\begin{pmatrix}\Phi_1&\Phi_2&\cdots&\Phi_{p-1}&\Phi_p\\I_k&0&\cdots&0&0\\0&I_k&\cdots&0&0\\\vdots&\vdots&\ddots&\vdots&\vdots\\0&0&\cdots&I_k&0\end{pmatrix}$

的所有特征值模小于 $1$。在非退化白噪声及标准因果模型条件下，这就是存在因果弱平稳解的充要条件。

将 $p$ 阶模型改写为关于状态向量 $(z_t^\top,\ldots,z_{t-p+1}^\top)^\top$ 的一阶递推，即可使用 VAR(1) 的稳定性结论；创新通过伴随结构的第一块进入，且可在 $p$ 期内传至全部状态分量。对应的创新输入矩阵 $B=(I_k,0,\ldots,0)^\top$ 满足 $[B,AB,\ldots,A^{p-1}B]$ 为块上三角矩阵且对角块为 $I_k$，所以满秩。任何非零左特征向量 $w^*$ 均有 $w^*B\ne0$，从而可以使用 §2.5 中的协方差方程证明必要性。

稳定 VAR(p) 的均值向量为 $\mu=(I_k-\sum_{j=1}^p\Phi_j)^{-1}\Phi_0$，其 VMA 响应系数可以递推得到：
$\Psi_0=I_k,\quad \Psi_s=\sum_{j=1}^{\min(p,s)}\Phi_j\Psi_{s-j},\quad s\ge1$。

VAR(1) 的平稳性、互相关、预测和脉冲响应等概念可以推广到 VAR(p)。
变量选择应结合经济金融理论，选择可能相互提供预测信息的变量，并控制变量数量 $k$。阶数 $p$ 过小可能遗漏有用的动态信息；阶数过大会使参数数量上升、自由度减少及估计不确定性增大。

**※【定义】** 信息准则与最优滞后阶数
在候选阶数 $p=0,1,\ldots,p_{\max}$ 中分别拟合模型，比较AIC与BIC。
设 $\hat a_t(p)$ 为 VAR(p) 的残差，$n$ 为实际用于估计的有效观测数，定义 $\hat\Sigma_p=\frac1n\sum_{t}\hat a_t(p)\hat a_t(p)^\top$。
信息准则为
$AIC(p)=\log|\hat\Sigma_p|+\frac{2(k^2p+k)}{n}$，
$BIC(p)=\log|\hat\Sigma_p|+\frac{(k^2p+k)\log n}{n}$。

### §3.2 Granger 因果检验

**※【定义】** Granger 因果关系(Granger causality)
如果加入变量 $z_2$ 的历史信息能够改善变量 $z_1$ 的预测，则称 $z_2$ Granger 导致 $z_1$；
如果不能改善，则称 $z_2$ 不 Granger 导致 $z_1$。

其本质是相对于指定信息集的预测增量，并不等价于真正的结构因果关系。

**※【性质】** 二元 VAR(p) 中的 Granger 非因果约束
设 $z_t=(z_{1t},z_{2t})^\top$，$\Phi_j=(\phi_{ab}^{(j)})_{2\times2}$。
在正确设定、非退化且线性的 VAR(p) 中，$z_2$ 不 Granger 导致 $z_1$ 等价于
所有滞后系数矩阵均为下三角矩阵：
$\Phi_j=\begin{pmatrix}\phi_{11}^{(j)}&0\\\phi_{21}^{(j)}&\phi_{22}^{(j)}\end{pmatrix},\quad j=1,\ldots,p$。

若反向的 Granger 非因果关系也成立，则所有 $\Phi_j$ 均为对角矩阵，两个均值方程可分别建立单变量 AR 模型。但两方程的同期创新仍可能相关。

**※【定义】** Granger 因果检验(Granger causality test)
考虑方程 $z_{1t}=\phi_{10}+\sum_{j=1}^p\phi_{11}^{(j)}z_{1,t-j}+\sum_{j=1}^p\phi_{12}^{(j)}z_{2,t-j}+a_{1t}$。
检验 $H_0:\phi_{12}^{(1)}=\cdots=\phi_{12}^{(p)}=0$.
可以使用联合 $F$ 检验或 Wald 检验。

令 $SSR_R$ 为受限模型残差平方和，$SSR_U$ 为非受限模型残差平方和，$n$ 为有效样本量，$d_U=2p+1$ 为非受限方程的参数数目。统计量为 $F=\frac{(SSR_R-SSR_U)/p}{SSR_U/(n-d_U)}$。

对于一般线性限制 $R\theta=r$，Wald 统计量为 $W=(R\hat\theta-r)^\top[R\widehat{\operatorname{Cov}}(\hat\theta)R^\top]^{-1}(R\hat\theta-r)$。
在平稳性、参数可识别及适当渐近正则条件下，$W\xrightarrow{d}\chi^2(q)$，其中 $q$ 为独立限制的个数。本例 $q=p$。对于含滞后因变量的动态回归，常规 $F$ 检验通常是渐近近似，并非自动具有有限样本精确 $F$ 分布。
若 $p$ 值低于显著性水平，则拒绝 Granger 非因果原假设。反向检验需要交换两个变量的角色。若模型存在单位根、异方差或其他非标准情形，需采用与该设定相适应的推断方法，不能机械套用常规临界值。

### §3.3 块外生性检验

**※【定义】** 块外生性检验(block exogeneity test)
Granger 因果检验向多变量、多个方程的联合推广，用于检验一组变量的滞后信息对另一组变量是否具有增量预测能力。

**※【例题】** 三变量 VAR(p) 中的块外生性检验。
设 $z_t=(y_t,x_t,w_t)^\top$。
- 判断 $w_t$ 是否 Granger 导致 $y_t$ 或 $x_t$：同时检验两个方程中所有 $w_{t-j}$ 的系数为零，即 $H_0:\phi_{13}^{(j)}=\phi_{23}^{(j)}=0$，$j=1,\ldots,p$，共 $2p$ 个限制。
- 判断 $w_t$ 与 $x_t$ 是否联合 Granger 导致 $y_t$：检验 $y_t$ 方程中这两组变量的所有滞后系数为零，即 $H_0:\phi_{12}^{(j)}=\phi_{13}^{(j)}=0$，$j=1,\ldots,p$，共 $2p$ 个限制。

可使用 Wald 检验或似然比检验。若受限模型与非受限模型的最大对数似然分别为 $\ell_R,\ell_U$，则 $LR=2(\ell_U-\ell_R)$；在适当正则条件下，原假设下渐近服从自由度为独立限制个数的卡方分布。

### §3.4 滞后排除检验

**※【定义】** 滞后排除检验(lag exclusion test)
检验某一个特定滞后阶数的全部变量是否应从单个方程或整个 VAR 系统中排除。
对于 $k$ 维 VAR(p)，给定 $j\in\{1,\ldots,p\}$：
- 对第 $i$ 个方程：检验 $H_0:\phi_{i1}^{(j)}=\cdots=\phi_{ik}^{(j)}=0$，共 $k$ 个限制。
- 对整个系统：检验 $H_0:\Phi_j=0_{k\times k}$，共 $k^2$ 个限制。

**※【例题】** 二元 VAR(5) 的滞后排除检验。
对于 $y_t,x_t$ 两个变量，依次检验滞后一期、二期、直至五期的两个变量是否可从某个方程中同时剔除（每个方程的自由度为 $2$），或从整个系统中剔除（自由度为 $4$）。

与 Granger 因果检验不同，滞后排除检验固定滞后阶数、检验各变量；
Granger 因果检验固定某个解释变量，联合检验其各阶滞后。

### §3.5 序列相关性检验和模型诊断

**※【定义】** 多元总体相关检验(multivariate portmanteau test)
检验向量序列前 $m$ 阶互相关是否均为零：$H_0:\rho_1=\cdots=\rho_m=0_{k\times k}$.
对具有正定同期协方差的 $k$ 维向量序列，记样本滞后 $l$ 阶互协方差矩阵为 $\hat\Gamma_l$。
多元 Ljung–Box 型修正统计量为 $Q_k(m)=T^2\sum_{l=1}^m\frac{1}{T-l}\operatorname{tr}(\hat\Gamma_l^\top\hat\Gamma_0^{-1}\hat\Gamma_l\hat\Gamma_0^{-1})$。
其中 $T$ 为有效样本量，$\operatorname{tr}$ 为矩阵的迹。

**※【性质】** 在原假设与适当的矩条件、独立性或其他保证极限分布成立的正则条件下，对未进行参数拟合的向量白噪声，$Q_k(m)\xrightarrow{d}\chi^2(k^2m)$。

对于 $k=1$，统计量退化为单变量 Ljung–Box 统计量 $Q(m)=T(T+2)\sum_{l=1}^m\hat\rho_l^2/(T-l)$ 的渐近等价形式（多元公式中的 $T^2$ 与单元修正系数 $T(T+2)$ 仅有低阶差别）。

**※【性质】** VAR 残差的总体相关检验
将检验应用于拟合 VAR(p) 的残差，检查是否还存在遗漏的跨期自相关或交叉相关。注意这里检验的是非零滞后阶数，而不是要求同期残差协方差为零。

在常用渐近近似下，考虑估计参数后，$Q_k(m)\overset{a}{\sim}\chi^2(k^2m-g)$，
其中 $g$ 为估计的滞后系数矩阵中的自由参数数目（不含截距）；非受限 VAR(p) 中 $g=k^2p$，故自由度为 $k^2(m-p)$。通常要求 $m>p$；对于有系数约束的 VAR，应按有效自由参数调整自由度，并满足相应检验条件。

若拒绝原假设，说明模型可能未充分捕捉动态相关性，应考虑调整阶数、变量、约束或模型结构。
