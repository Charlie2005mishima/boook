
> 核心问题：PCA 通过中心化与奇异值分解寻找重构误差最小的仿射子空间，但不保证每对样本的距离都得到保留；随机投影改以高概率同时保持有限点集的两两距离，Johnson–Lindenstrauss 引理给出所需维数与误差、失败概率的关系。
>
> #PCA #SVD #低秩近似 #随机投影 #JohnsonLindenstrauss #集中不等式

## §1 主成分分析

### §1.1 回顾：最佳线性子空间近似

**※【定义】** 最佳 $k$ 维线性子空间拟合
设数据矩阵 $A\in\mathbb R^{n\times d}$，第 $i$ 行为 $a_i^T$。
取 $W=[w_1,\ldots,w_k]\in\mathbb R^{d\times k}$，满足 $W^TW=I_k$，其列空间为 $\mathcal B=\operatorname{span}(w_1,\ldots,w_k)$。

对数据点 $a_i$，低维坐标、正交投影和整个数据矩阵的重构分别为：
$z_i=W^Ta_i,\, \pi_{\mathcal B}(a_i)=WW^Ta_i,\, \widehat A=AWW^T$.

平方误差和(sum of squared errors, SSE)为：
$\operatorname{SSE}(A,\mathcal B)=\sum_{i=1}^n\|a_i-\pi_{\mathcal B}(a_i)\|_2^2=\|A-AWW^T\|_{\mathrm F}^2$.

**※【定理】** 最佳线性子空间由前 $k$ 个右奇异向量张成
设 $A=USV^T$ 为奇异值分解(singular value decomposition, SVD)，奇异值按 $\sigma_1\geq\sigma_2\geq\cdots\geq0$ 排序，$V_k=[v_1,\ldots,v_k]$。
则：$\min_{W^TW=I_k}\|A-AWW^T\|_{\mathrm F}^2=\sum_{j>k}\sigma_j^2$.

取 $W=V_k$ 可达到最小值，对应最优子空间 $\mathcal B_*=\operatorname{span}(v_1,\ldots,v_k)$。但线性子空间必须经过原点，可能无法刻画数据实际变化的方向。

### §1.2 从线性子空间拟合到 PCA

**※【例题】** 经过原点的最优直线可能丢失全部样本间变化
考虑位于水平直线上的三个点：
$A=\begin{pmatrix}-1&3\\0&3\\1&3\end{pmatrix},\, A^TA=\begin{pmatrix}2&0\\0&27\end{pmatrix}$.
取 $k=1$，最大特征值为 $27$，对应右奇异向量 $e_2=(0,1)^T$。因此最优线性子空间是纵轴，投影后：$Ae_2=(3,3,3)^T$.
三个样本的一维坐标完全相同；重构点均为 $(0,3)$，平方误差和为：$\operatorname{SSE}(A,\operatorname{span}(e_2))=(-1)^2+0^2+1^2=2$.
尽管这是**经过原点的直线**中最优的，它却丢失了三个点沿水平方向的全部变化。问题在于拟合直线被限制为经过原点。

### §1.3 为什么 PCA 需要中心化

主成分分析(principal component analysis, PCA)先将样本均值平移到原点，再求最佳线性子空间，最后平移回去；因此它拟合的是**仿射子空间**(affine subspace)，不要求经过原点。

继续上例，均值与中心化矩阵为：$\mu=\begin{pmatrix}0\\3\end{pmatrix},\, \widetilde A=A-\mathbf1\mu^T=\begin{pmatrix}-1&0\\0&0\\1&0\end{pmatrix}$
此时：$\widetilde A^T\widetilde A=\begin{pmatrix}2&0\\0&0\end{pmatrix}$.
第一主方向变为 $v_1=e_1=(1,0)^T$，一维坐标为 $-1,0,1$。
将投影平移回去：$\widehat a_i=\mu+e_1e_1^T(a_i-\mu)=a_i$.
所以：$\operatorname{SSE}(A,\mu+\operatorname{span}(e_1))=0$.
PCA 恢复了三个点的全部变化；最佳拟合直线为 $y=3$。

### §1.4 中心化矩阵

**※【定义】** 中心化矩阵(centering matrix)
令 $\mathbf1\in\mathbb R^n$ 为全 $1$ 向量，样本均值为 $\mu=A^T\mathbf1/n\in\mathbb R^d$。
定义：$C_n=I_n-\frac1n\mathbf1\mathbf1^T$.
则中心化数据可写成：$\widetilde A=A-\mathbf1\mu^T=C_nA$.

**※【性质】** 中心化矩阵是正交投影矩阵
$C_n^T=C_n,\, C_n^2=C_n,\, C_n\mathbf1=0$.

因此 $C_n$ 将 $\mathbb R^n$ 投影到 $\mathbf1^\perp$。中心化后每个特征列的元素和为零：$\mathbf1^T\widetilde A=0,\, \widetilde A_{i,:}=(a_i-\mu)^T$.
中心化不改变原始样本的两两差向量：$(a_i-\mu)-(a_j-\mu)=a_i-a_j$.

注意：这里说的是**中心化本身**不改变距离；后续投影降维仍可能改变距离。

### §1.5 为什么最优仿射子空间经过样本均值

**※【命题】** 最佳 $k$ 维仿射子空间必包含样本均值

设候选仿射子空间为 $b+\operatorname{Col}(W)$，其中 $W^TW=I_k$，$P=WW^T$。
其平方误差和为：$J(b,W)=\sum_{i=1}^n\|(I-P)(a_i-b)\|_2^2$.

对固定的 $W$，$J(b,W)$ 达到最小值当且仅当 $\mu\in b+\operatorname{Col}(W)$。
因此可以取 $b=\mu$，再对中心化矩阵 $\widetilde A$ 求最佳线性子空间。

**证明**
将 $a_i-b$ 分解为：$a_i-b=(a_i-\mu)+(\mu-b)$.
展开平方范数后，交叉项为：$2\sum_{i=1}^n\langle(I-P)(a_i-\mu),(I-P)(\mu-b)\rangle$.
因为 $\sum_i(a_i-\mu)=0$，且 $I-P$ 为线性映射，交叉项等于零。
因此：$J(b,W)=\sum_{i=1}^n\|(I-P)(a_i-\mu)\|_2^2+n\|(I-P)(\mu-b)\|_2^2$.

第一项与 $b$ 无关，第二项非负，且等于零当且仅当 $(I-P)(\mu-b)=0$，即 $\mu-b\in\operatorname{Col}(W)$，等价于 $\mu\in b+\operatorname{Col}(W)$。故最优仿射子空间经过样本均值。

## §2 主值、主方向与 PCA 重构

### §2.1 中心化数据的 SVD

设 $r=\operatorname{rank}(\widetilde A)$，$1\leq k\leq r$。
对中心化矩阵作紧致 SVD：$\widetilde A=USV^T,\, S=\operatorname{diag}(\sigma_1,\ldots,\sigma_r),\,\sigma_1\geq\cdots\geq\sigma_r>0$.
取：$U_k=[u_1,\ldots,u_k],\, V_k=[v_1,\ldots,v_k],\, S_k=\operatorname{diag}(\sigma_1,\ldots,\sigma_k)$.

讲义将奇异值 $\sigma_j$ 称为主值(principal values)，将 $v_j$ 称为主方向(principal directions)；前 $k$ 个主方向张成 PCA 的最佳 $k$ 维子空间。

**※【性质】** PCA 的降维坐标与重构公式
低维坐标矩阵为：$Z=\widetilde A V_k=U_kS_k\in\mathbb R^{n\times k}$.
将投影平移回原始坐标系，得到：$\widehat A=\mathbf1\mu^T+ZV_k^T=\mathbf1\mu^T+\widetilde A V_kV_k^T$.

因此，PCA 的最佳仿射子空间为 $\mu+\operatorname{Col}(V_k)$，平方重构误差为：$\|A-\widehat A\|_{\mathrm F}^2=\sum_{j>k}\sigma_j^2$.

### §2.2 例题：求第一主方向、降维坐标与重构

**※【例题】** 对三个二维数据点作一维 PCA

**步骤 1：中心化。** 
给定：$A=\begin{pmatrix}1&5\\2&3\\3&10\end{pmatrix},\, \mu=\begin{pmatrix}2\\6\end{pmatrix}$.

中心化后：$\widetilde A=\begin{pmatrix}-1&-1\\0&-3\\1&4\end{pmatrix}$.

**步骤 2：计算特征值和主方向。**

$\widetilde A^T\widetilde A=\begin{pmatrix}2&5\\5&26\end{pmatrix}$.

特征方程为：$\det(\widetilde A^T\widetilde A-\lambda I)=\lambda^2-28\lambda+27=(\lambda-27)(\lambda-1)=0$.
所以特征值为 $27,1$，奇异值为 $\sqrt{27},1$。对应的标准正交特征向量可以取：
$v_1=\frac1{\sqrt{26}}\begin{pmatrix}1\\5\end{pmatrix},\, v_2=\frac1{\sqrt{26}}\begin{pmatrix}-5\\1\end{pmatrix}$.

第一主方向为 $v_1$，它对应最大的方差方向。

**步骤 3：投影与重构。** 
一维坐标为：$Z=\widetilde A v_1=\frac1{\sqrt{26}}\begin{pmatrix}-6\\-15\\21\end{pmatrix}$.
重构矩阵为：$\widehat A=\mathbf1\mu^T+Zv_1^T=\frac1{26}\begin{pmatrix}46&126\\37&81\\73&261\end{pmatrix}$.

拟合直线经过 $\mu=(2,6)^T$，方向为 $(1,5)^T$，所以：$x_2-6=5(x_1-2)$.

**步骤 4：计算误差。** 
舍弃的奇异值为 $\sigma_2=1$，故 $\operatorname{SSE}(A,\mu+\operatorname{span}(v_1))=\|A-\widehat A\|_{\mathrm F}^2=\sigma_2^2=1$.

重构残差均与拟合直线垂直；每个二维数据点只需一个主成分坐标即可表示其在拟合直线上的投影。

## §3 PCA 是否保留两两距离？

### §3.1 反例：总体重构误差小，不代表每对距离都保留

**※【例题】** 四个已经中心化的二维数据点
设：$\mathcal A=\{(-L,0),(L,0),(0,-1),(0,1)\},\, L>1$.
其均值为零，数据矩阵满足：$\widetilde A^T\widetilde A=\operatorname{diag}(2L^2,2)$.
因为 $L>1$，第一主方向为 $e_1=(1,0)^T$。投影到横轴后，最小 SSE 为：$\operatorname{SSE}(A,\operatorname{span}(e_1))=2$.

但原始点 $(0,1)$ 与 $(0,-1)$ 的距离为 $2$，投影后都变为 $(0,0)$，距离为 $0$。

**※【性质】** PCA 不保证逐对距离保持
PCA 最小化的是**所有样本的总平方重构误差**，并不控制任意指定一对样本的相对距离误差。这引出随机投影：直接以高概率保留有限点集的全部两两距离。

## §4 随机投影

### §4.1 随机线性映射的目标

**※【定义】** 随机投影(random projection)的距离保持目标

对有限点集 $\mathcal A\subset\mathbb R^d$，设 $|\mathcal A|=n$，希望构造线性映射 $\nu(a)=Ra$，其中 $R\in\mathbb R^{k\times d}$，通常 $k<d$。给定 $0<\varepsilon<1$，要求所有 $a,b\in\mathcal A$ 同时满足：
$(1-\varepsilon)\|a-b\|_2^2\leq\|R(a-b)\|_2^2\leq(1+\varepsilon)\|a-b\|_2^2$.
这里控制的是**平方欧氏距离的相对误差**，而不是重构误差。

### §4.2 高斯随机投影

**※【定义】** 高斯随机投影(Gaussian random projection)
令 $g_1,\ldots,g_k\in\mathbb R^d$ 独立且服从标准多元正态分布 $\mathcal N(0,I_d)$，
定义：$R_G=\frac1{\sqrt k}\begin{pmatrix}g_1^T\\\vdots\\g_k^T\end{pmatrix}\in\mathbb R^{k\times d}$.
等价地，$R_G$ 的所有元素独立同分布，且：$(R_G)_{ji}\overset{\mathrm{i.i.d.}}\sim\mathcal N(0,1/k)$.

**※【性质】** 固定向量的平方范数在期望下保持不变
对任意固定 $z\in\mathbb R^d$，由于 $g_j^Tz\sim\mathcal N(0,\|z\|_2^2)$，有：$\mathbb E\|R_Gz\|_2^2=\frac1k\sum_{j=1}^k\mathbb E(g_j^Tz)^2=\|z\|_2^2$.

随机投影矩阵不依赖于具体数据，其行向量也不必相互正交。**期望保持**不意味着每次投影、每个向量的长度都保持；还需要集中不等式给出高概率保证。

## §5 Johnson–Lindenstrauss 引理

### §5.1 有限点集的同时距离保持

**※【定理】** Johnson–Lindenstrauss 引理(Johnson–Lindenstrauss lemma, JL lemma)的高斯版本

固定 $n\geq2$ 个 $\mathbb R^d$ 中的点，给定 $0<\varepsilon<1$ 和 $0<\delta<1$。
令 $R_G\in\mathbb R^{k\times d}$ 的元素独立服从 $\mathcal N(0,1/k)$。
如果：$k\geq\frac8{\varepsilon^2}\log\!\left(\frac{n(n-1)}\delta\right)$, 则以至少 $1-\delta$ 的概率，
对该有限点集的**全部点对** $a,b$ 同时有：$(1-\varepsilon)\|a-b\|_2^2\leq\|R_G(a-b)\|_2^2\leq(1+\varepsilon)\|a-b\|_2^2$.

所需目标维数的数量级为：$k=O\!\left(\varepsilon^{-2}\log(n/\delta)\right)$.这个保证针对**事先固定的有限点集**，概率来自随机选择的 $R_G$，并不声称对整个 $\mathbb R^d$ 的所有向量同时成立。

### §5.2 数值例子：理论保证与一次实验

**※【例题】** 理论上需要多大维数

取 $n=50$、$d=1000$、$\varepsilon=0.5$、$\delta=0.1$。此时有 $\binom{50}{2}=1225$ 对样本，
理论维数条件为：$k\geq\frac8{0.5^2}\log\!\left(\frac{50\cdot49}{0.1}\right)=32\log(24500)\approx323.41$.
因此整数 $k=324$ 足以保证：以至少 $90\%$ 的概率，全部 $1225$ 对样本的平方距离相对误差都不超过 $50\%$。

**※【例题】** 一次高斯随机投影实验

讲义使用高斯数据与高斯投影矩阵，随机种子为 $42$；对不同的 $k$，复用同一个高斯矩阵的前 $k$ 行，并按 $1/\sqrt{k}$ 缩放。对每对不同样本，定义：$E_{ij}=\left|\frac{\|R_G(a_i-a_j)\|_2^2}{\|a_i-a_j\|_2^2}-1\right|$.

实验结果：

| $k$ | 平均 $E_{ij}$ | 最大 $E_{ij}$ | $E_{ij}\leq0.5$ 的点对比例 |
|---:|---:|---:|---:|
| $20$ | $0.2524$ | $1.3093$ | $90.45\%$ |
| $100$ | $0.1122$ | $0.5690$ | $99.84\%$ |
| $400$ | $0.0531$ | $0.2441$ | $100.00\%$ |

在这一次实验中，$k=100$ 时仍有点对超过 $50\%$ 的误差阈值，$k=400$ 时全部点对均满足阈值。JL 的维数下界是**充分条件，不是必要条件**；单次实验不能证明成功概率。

## §6 高斯随机投影的集中不等式与证明

### §6.1 固定向量的卡方分布

**※【命题】** 高斯投影后的平方范数服从缩放的卡方分布
对固定非零向量 $z\in\mathbb R^d$，定义：$Y_G=\frac{k\|R_Gz\|_2^2}{\|z\|_2^2}$.
因为 $g_j^Tz/\|z\|_2$ 是相互独立的标准正态变量，所以：$Y_G=\sum_{j=1}^k\left(\frac{g_j^Tz}{\|z\|_2}\right)^2\sim\chi_k^2$.
其矩母函数(moment-generating function, MGF)为：$\mathbb E e^{tY_G}=(1-2t)^{-k/2},\, t<\frac12$.

因此，投影平方范数的相对误差可转化为 $Y_G/k$ 偏离 $1$ 的概率。

### §6.2 单向量的指数尾界

**※【命题】** 卡方变量的上下尾界
若 $Y\sim\chi_k^2$，$0<\varepsilon<1$，则：
$\Pr\{Y\geq k(1+\varepsilon)\}\leq\exp\!\left[-\frac k2\bigl(\varepsilon-\log(1+\varepsilon)\bigr)\right]$,
$\Pr\{Y\leq k(1-\varepsilon)\}\leq\exp\!\left[-\frac k2\bigl(-\varepsilon-\log(1-\varepsilon)\bigr)\right]$.
进一步得到双侧集中界：$\Pr\!\left\{\left|\frac{Y_G}{k}-1\right|>\varepsilon\right\}\leq2e^{-k\varepsilon^2/8}$.

**证明**
采用指数型马尔可夫不等式(Markov's inequality)，亦即切尔诺夫界(Chernoff bound)的标准构造。
对于上尾，取 $0<t<1/2$：$\Pr\{Y\geq k(1+\varepsilon)\}=\Pr\{e^{tY}\geq e^{tk(1+\varepsilon)}\}\leq e^{-tk(1+\varepsilon)}(1-2t)^{-k/2}$.
令 $t=\varepsilon/[2(1+\varepsilon)]$，则 $1-2t=1/(1+\varepsilon)$，代入得到上尾界。
对于下尾，取 $t<0$。由于指数函数 $e^{tY}$ 随 $Y$ 递减：$\Pr\{Y\leq k(1-\varepsilon)\}\leq e^{-tk(1-\varepsilon)}(1-2t)^{-k/2}$.
令 $t=-\varepsilon/[2(1-\varepsilon)]$，代入得到下尾界。
对 $0<\varepsilon<1$，利用：
$\varepsilon-\log(1+\varepsilon)=\int_0^\varepsilon\frac{u}{1+u}\,du\geq\frac{\varepsilon^2}{4}$,
$-\varepsilon-\log(1-\varepsilon)\geq\frac{\varepsilon^2}{2}\geq\frac{\varepsilon^2}{4}$.
因此两侧失败概率分别不超过 $e^{-k\varepsilon^2/8}$，相加即得：$\Pr\{|Y_G/k-1|>\varepsilon\}\leq2e^{-k\varepsilon^2/8}$.

### §6.3 从单个向量推广到所有点对

**证明**（JL 引理）

固定 $n$ 个点。对任意一对不同的点 $a,b$，令 $z=a-b\neq0$。
由 §6.2 的集中界：$\Pr\!\left\{\left|\frac{\|R_G(a-b)\|_2^2}{\|a-b\|_2^2}-1\right|>\varepsilon\right\}\leq2e^{-k\varepsilon^2/8}$. 
最多有 $\binom n2$ 个不同的无序点对。利用联合界(union bound)，即使这些失败事件不独立，也有：
$\Pr\!\left\{\exists a\neq b:\left|\frac{\|R_G(a-b)\|_2^2}{\|a-b\|_2^2}-1\right|>\varepsilon\right\}\leq2\binom n2e^{-k\varepsilon^2/8}$.
因为 $2\binom n2=n(n-1)$，只要：$k\geq\frac8{\varepsilon^2}\log\!\left(\frac{n(n-1)}\delta\right)$, 就有 $n(n-1)e^{-k\varepsilon^2/8}\leq\delta$。
因此以至少 $1-\delta$ 的概率，全部点对同时满足：
$(1-\varepsilon)\|a-b\|_2^2\leq\|R_G(a-b)\|_2^2\leq(1+\varepsilon)\|a-b\|_2^2$.
若 $a=b$，不等式显然成立；若点集中的两个索引对应同一位置，也无须对零差向量取比值。
对不同点开平方，还可得到距离比的界：$\sqrt{1-\varepsilon}\leq\frac{\|R_G(a-b)\|_2}{\|a-b\|_2}\leq\sqrt{1+\varepsilon}$.
由于 $0<\varepsilon<1$，还成立较弱的界：$1-\varepsilon\leq\frac{\|R_G(a-b)\|_2}{\|a-b\|_2}\leq1+\varepsilon$.
