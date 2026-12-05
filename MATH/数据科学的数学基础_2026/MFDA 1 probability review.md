
> 本章主要介绍概率论的基础概念及其在数据分析中的应用。核心内容包括：概率空间与随机变量、条件概率与独立性、概率分布与期望方差、联合与条件分布、贝叶斯公式，以及最大似然估计和贝叶斯推断。
> 
> 重点理解：**概率分布如何描述不确定性，以及如何通过似然函数与先验分布从数据中估计模型。**
> 
> #概率论 #随机变量 #条件概率 #贝叶斯推断 #MLE #MAP

## §1.1 样本空间（Sample Spaces）

**※【定义】** 样本空间（Sample Space）
设随机试验所有可能结果构成的集合为 $\Omega$，称 $\Omega$ 为样本空间。
- 样本点（Sample Outcome）：$\omega\in\Omega$，表示随机试验的某一个可能结果。
- 事件（Event）：$A\subseteq\Omega$，表示由一组样本点组成的集合。
- 事件的概率记为 $\Pr(A)$。

**※【定义】** 概率的公理（Probability Axioms）
设 $\Pr$ 为定义在事件集合上的概率测度，满足：
1. 非负性：对任意事件 $A$，有 $\Pr(A)\geq0$。
2. 规范性：$\Pr(\Omega)=1$。
3. 可列可加性：若事件序列 ${A_i}_{i=1}^{\infty}$ 两两互斥，即 $A_i\cap A_j=\varnothing$（$i\neq j$），则$\Pr\left(\bigcup_{i=1}^{\infty}A_i\right)=\sum_{i=1}^{\infty}\Pr(A_i)$

由上述公理可推出：$0\leq\Pr(A)\leq1$

**※【定义】** 随机变量（Random Variable）
设 $(\Lambda,\mathcal F,\Pr)$ 为概率空间，则随机变量 $X$ 是定义在样本空间上的可测函数：$X:\Lambda\to\mathbb R$. 更一般地，随机变量可以取值于其他可测空间。

随机变量将随机试验的基本结果映射为可分析的数值，其随机性来源于输入的随机结果，而不是函数映射规则本身的不确定性。
### 样本空间的几何表示（Geometry of Sample Spaces）

对于两个随机变量 $X,Y$，联合样本空间可以表示为二维区域：$\Omega\subseteq\Omega_X\times\Omega_Y$.
其中
- 仅依赖于 $X$ 的事件可以表示为沿 $Y$ 方向延伸的区域。
- 仅依赖于 $Y$ 的事件可以表示为沿 $X$ 方向延伸的区域。
- 两个事件同时发生，对应交集 $A\cap B$。
- 给定事件 $B$ 已发生，相当于将样本空间限制在 $B$ 内。

图：Geometry of Sample Spaces——通过二维样本空间展示事件、交集与条件概率之间的几何关系。

需要注意，事件区域的几何交集本身并不意味着事件独立；独立性要求其概率满足乘积关系。

## §1.2 条件概率与独立性（Conditional Probability and Independence）

**※【定义】** 条件概率（Conditional Probability）
设 $A,B$ 为两个事件，且 $\Pr(B)>0$，则在事件 $B$ 已发生的条件下，事件 $A$ 发生的概率定义为：$\Pr(A\mid B)=\frac{\Pr(A\cap B)}{\Pr(B)}$.
条件概率相当于将样本空间限制在 $B$ 中，并重新归一化概率。

**※【定义】** 事件独立性（Independence）
两个事件 $A,B$ 相互独立，当且仅当：$\Pr(A\cap B)=\Pr(A)\Pr(B)$.
若 $\Pr(A)>0$ 且 $\Pr(B)>0$，则等价于：$\Pr(A\mid B)=\Pr(A)$

独立性意味着一个事件是否发生，不改变另一个事件发生的概率。

**※【定义】** 随机变量的独立性
设随机变量 $X,Y$ 的取值空间分别为 $\Omega_X,\Omega_Y$。若对任意可测集合 $A\subseteq\Omega_X$ 与 $B\subseteq\Omega_Y$，都有：$\Pr(X\in A,Y\in B)=\Pr(X\in A)\Pr(Y\in B)$. 则称随机变量 $X,Y$ 相互独立。

随机变量独立比某两个特定事件独立更强，要求所有由这两个随机变量分别确定的事件均相互独立。

## §1.3 概率密度函数（Density Functions）

**※【定义】** 概率质量函数（Probability Mass Function, PMF）
对于离散随机变量 $X$，定义概率质量函数： $p_X(k)=\Pr(X=k)$
满足：$p_X(k)\geq0$, $\sum_{k\in\Omega_X}p_X(k)=1$.

**※【定义】** 概率密度函数（Probability Density Function, PDF）
设 $X$ 为连续型随机变量，若存在非负可积函数 $f_X$，使得对任意适当的可测集合 $A$：$\Pr(X\in A)=\int_A f_X(x),dx$. 则称 $f_X$ 为随机变量 $X$ 的概率密度函数。

概率密度满足：$f_X(x)\geq0$, $\int_{-\infty}^{\infty}f_X(x),dx=1$.
对于连续型随机变量：$\Pr(X=x)=0$.
因此，$f_X(x)$ 并不表示随机变量恰好取值为 $x$ 的概率，而是描述单位区间长度上的概率集中程度。

**※【定义】** 累积分布函数（Cumulative Distribution Function, CDF）
对任意实值随机变量 $X$，定义：$F_X(t)=\Pr(X\leq t)$.
对于具有概率密度函数的连续型随机变量：$F_X(t)=\int_{-\infty}^t f_X(x),dx$.
若 $F_X$ 在点 $t$ 可微且相应密度连续，则：$f_X(t)=\frac{dF_X(t)}{dt}$.
因此，CDF 描述累积概率，而 PDF 描述概率密度。

## §1.4 期望（Expected Value）

**※【定义】** 数学期望（Expected Value）

**※【性质】** 期望的线性性（Linearity of Expectation）

## §1.5 方差（Variance）

**※【定义】** 方差（Variance）

**※【性质】** 方差的等价表达

**※【性质】** 方差的缩放

**※【定义】** 标准差（Standard Deviation, SD）

**※【定义】** 协方差（Covariance）

## §1.6 联合、边缘与条件分布（Joint, Marginal, and Conditional Distributions）

**※【定义】** 联合分布（Joint Distribution）

**※【定义】** 边缘分布（Marginal Distribution）

**※【定义】** 联合累积分布函数

**※【定理】** 联合分布的独立性判别

**※【定义】** 条件分布（Conditional Distribution）

**※【定义】** 多元高斯分布（Multivariate Gaussian Distribution）

**※【例题】** 二维高斯分布

**※【性质】** 高斯分布的条件分布

## §1.7 贝叶斯公式（Bayes' Rule）

**※【定理】** 贝叶斯公式（Bayes' Rule）

设 $M,D$ 为两个事件，且 $\Pr(D)>0$，则 $\Pr(M\mid D)=\frac{\Pr(D\mid M)\Pr(M)}{\Pr(D)}$.
其中要求 $\Pr(M)>0$ 才能直接用普通条件概率定义右侧的 $\Pr(D\mid M)$。

### §1.7.1 给定数据的模型（Model Given Data）

在数据分析中，令 $M$ 表示候选模型，$D$ 表示观测数据。

贝叶斯公式写为：$\Pr(M\mid D)=\frac{\Pr(D\mid M)\Pr(M)}{\Pr(D)}$.
其中：
- $\Pr(M)$：模型的先验概率。
- $\Pr(D\mid M)$：模型对应的数据似然。
- $\Pr(M\mid D)$：观测数据后的模型后验概率。

**※【定义】** 最大后验估计（Maximum A Posteriori Estimation, MAP）
给定模型空间 $\Omega_M$，
最大后验估计选择使后验概率最大的模型：$M^*_{\mathrm{MAP}}\in\arg\max_{M\in\Omega_M}\Pr(M\mid D)$.
由贝叶斯公式：$M^*_{\mathrm{MAP}}\in\arg\max_{M\in\Omega_M}\Pr(D\mid M)\Pr(M)$.
因为给定数据 $D$ 后，$\Pr(D)$ 与候选模型 $M$ 无关。

**※【定义】** 似然函数（Likelihood Function）
在观测数据 $D$ 固定时，
将其条件概率或条件密度视为模型参数的函数：$L(M)=\Pr(D\mid M)$
对于连续观测，通常将 $\Pr(D\mid M)$ 替换为相应的条件密度。

**※【定义】** 最大似然估计（Maximum Likelihood Estimation, MLE）
最大似然估计选择使观测数据似然最大的模型：$M^*_{\mathrm{MLE}}\in\arg\max_{M\in\Omega_M}L(M)$
若所有候选模型具有相同的正先验概率，则 MAP 与 MLE 相同。
教材中的常见模型包括：
- 点估计：模型为 $\mathbb R^d$ 中的一个点。
- 线性回归：模型为一条直线。
- 聚类：模型为少量代表性中心点。
- 主成分分析（Principal Component Analysis, PCA）：模型为低维线性子空间。
- 线性分类：模型为一个半空间。

### 对数似然（Log-Likelihood）

**※【定义】** 对数似然函数

### 最小平方误差的几何意义（Geometry of Average Minimizing Sum of Squared Errors）

**※【命题】** 样本均值最小化误差平方和

设 $X={x_1,\ldots,x_n}$ 为实数样本，定义平方误差目标函数：
$s_X(z)=\sum_{i=1}^n(x_i-z)^2$. 则其唯一最优解为：$z^*=\frac1n\sum_{i=1}^nx_i$

## §1.8 贝叶斯推断（Bayesian Inference）

贝叶斯推断不仅关注单个最优模型，还试图刻画观测数据之后不同模型的相对可能性。

**※【定义】** 贝叶斯后验分布（Posterior Distribution）
设 $M$ 为模型参数，$D$ 为观测数据，则：$\Pr(M\mid D)\propto\Pr(D\mid M)\Pr(M)$.
其中 $\propto$ 表示正比例关系。

对于连续参数模型：$p(M\mid D)\propto f(D\mid M)\pi(M)$
其中：
- $\pi(M)$：先验分布（Prior Distribution）。
- $f(D\mid M)$：似然函数（Likelihood）。
- $p(M\mid D)$：后验分布（Posterior Distribution）。

严格地，后验密度可以写为：$p(M\mid D)=\frac{f(D\mid M)\pi(M)}{\int f(D\mid m)\pi(m),dm}$.
其中分母为归一化常数，要求其有限且严格为正。

### 先验的权重（Weight for Prior）

**※【例题】** 身高估计中的加权先验
沿用上一例，假设观测数据满足：$x_i\mid M\overset{\mathrm{iid}}{\sim}N(M,2^2)$.
先验分布为：$M\sim N(66,6^2)$.
则似然函数：$f(D\mid M)=\prod_{i=1}^n\frac1{\sqrt{8\pi}}\exp\left(-\frac{(x_i-M)^2}{8}\right)$.
后验密度满足：$p(M\mid D)\propto f(D\mid M)\pi(M)$.

取对数，并省略与 $M$ 无关的常数：
$\ln p(M\mid D)=-\frac18\sum_{i=1}^n(x_i-M)^2-\frac1{72}(M-66)^2+C$

最大化后验密度等价于最小化：
$\sum_{i=1}^n9(x_i-M)^2+(M-66)^2$

对 $M$ 求导：$18\sum_{i=1}^n(M-x_i)+2(M-66)=0$
整理得：$(9n+1)M=9\sum_{i=1}^nx_i+66$
因此：$M^*_{\mathrm{MAP}}=\frac{9\sum_{i=1}^nx_i+66}{9n+1}$
等价地：$M^*_{\mathrm{MAP}}=\frac{\sum_{i=1}^nx_i+\frac19(66)}{n+\frac19}$
因此，先验均值 $66$ 的权重相当于单个观测数据权重的 $1/9$。
其原因在于：
- 观测误差方差为 $4$。
- 先验方差为 $36$。
- 先验精度相对于单个观测精度之比为 $4/36=1/9$。

### 加权平均（Weighted Average）

**※【定义】** 加权平均

### 后验分布的作用（Power of the Posterior）

**※【性质】** 后验模型比较
对于两个模型 $M_1,M_2$，若其后验概率均为正，则：$\frac{\Pr(M_1\mid D)}{\Pr(M_2\mid D)}$ 表示两种模型的后验概率之比。

**※【性质】** 后验预测与模型平均
若待预测量为 $h(M)$，则贝叶斯方法可以对不同模型的预测进行后验加权平均。
离散模型：$\mathbb E[h(M)\mid D]=\sum_jh(M_j)\Pr(M_j\mid D)$
连续模型：$\mathbb E[h(M)\mid D]=\int h(m)p(m\mid D),dm$
这种方法称为贝叶斯模型平均（Bayesian Model Averaging, BMA）。
与仅使用 MAP 模型不同，模型平均保留了不同候选模型之间的不确定性。

**※【性质】** 后验分布与参数区间
若模型参数连续，则可利用后验分布构造可信区间（Credible Interval），描述给定数据和先验假设之后，参数落在某一区间内的后验概率。
