
> 本讲围绕如何利用奇异值分解（SVD）寻找数据的最优低维表示展开。首先将数据拟合转化为正交投影误差最小化问题，再介绍 SVD 的结构、几何意义及其与特征值分解的关系，最后证明截断 SVD 能够给出 Frobenius 范数和谱范数意义下的最佳低秩近似。
> 
> 核心结论：**保留最大的 $k$ 个奇异值及其对应的奇异向量，就能在所有秩不超过 $k$ 的矩阵中取得最小近似误差。**
> 
> #线性代数 #SVD #正交投影 #特征值分解 #低秩近似 #EckartYoung

## §1 数据矩阵与投影（Data Matrices and Projection）

### §1.1 数据矩阵（Data Matrices）

**※【定义】** 数据矩阵（Data Matrix）
设有 $n$ 个数据点，每个数据点具有 $d$ 个属性，将其组织为矩阵：$A=\begin{bmatrix}a_1^T\\ \vdots\\a_n^T\end{bmatrix}\in\mathbb R^{n\times d},\, a_i\in\mathbb R^d$
其中：
- 每一行 $a_i^T$ 表示一个数据点。
- 每一列表示数据点的某个属性。
- $n$ 为样本数量，$d$ 为原始数据维数。

需要注意，在采用欧氏距离衡量数据点差异时，各属性应具有可比较的量纲和尺度。否则，不同变量的数值尺度可能主导距离计算，通常需要适当标准化。

### §1.2 正交投影到子空间（Orthogonal Projection onto a Subspace）

**※【定义】** 标准正交基（Orthonormal Basis）
设 $\mathcal B\subseteq\mathbb R^d$ 为 $k$ 维线性子空间，其标准正交基为 ${w_1,\ldots,w_k}$，满足：$w_i^Tw_j=\delta_{ij}$.
其中 $\delta_{ij}$ 为 Kronecker 符号，即 $i=j$ 时为 $1$，否则为 $0$。

定义矩阵：$W=[w_1,\ldots,w_k]\in\mathbb R^{d\times k}$.
则：$W^TW=I_k$.
且：$\mathcal B=\operatorname{span}(w_1,\ldots,w_k)$.

**※【定义】** 正交投影（Orthogonal Projection）
对于 $p\in\mathbb R^d$，其在子空间 $\mathcal B$ 上的坐标表示为：$z=W^Tp\in\mathbb R^k$.
其中第 $j$ 个坐标为：$z_j=\langle w_j,p\rangle=w_j^Tp$.
对应的正交投影为：$\pi_{\mathcal B}(p)=WW^Tp=\sum_{j=1}^kz_jw_j$.

这里需要区分：
- $z=W^Tp$ 是 $k$ 维坐标，表示降维后的数据。   
- $\pi_{\mathcal B}(p)=WW^Tp$ 是 $d$ 维向量，表示在原始空间中的投影或重构。

**※【命题】** 正交投影的最小距离性质
设 $\mathcal B$ 为线性子空间，则对于任意 $p\in\mathbb R^d$：$\pi_{\mathcal B}(p)=\arg\min_{b\in\mathcal B}|p-b|_2^2$.
即正交投影是子空间中距离原始数据点最近的点。

**证明**
令 $P=WW^T$。由于：$W^TW=I_k$. 因此：$P^T=P,\, P^2=P$.
并且：$W^T(p-Pp)=W^Tp-W^TWW^Tp=0$.
所以残差 $p-Pp$ 与子空间 $\mathcal B$ 正交。

对任意 $b\in\mathcal B$：$p-b=(p-Pp)+(Pp-b)$.其中两项相互正交。
由勾股定理：$|p-b|_2^2=|p-Pp|_2^2+|Pp-b|_2^2$. 因此：$|p-b|_2^2\geq|p-Pp|_2^2$.
当且仅当 $b=Pp$ 时取等号。故 $\pi_{\mathcal B}(p)=Pp$ 为唯一最近点。

### §1.3 投影误差与子空间拟合（Subspace Fitting）

**※【定义】** 投影误差平方和（Sum of Squared Errors, SSE）
给定数据矩阵 $A\in\mathbb R^{n\times d}$ 及子空间 $\mathcal B$，定义投影误差平方和：$\operatorname{SSE}(A,\mathcal B)=\sum_{i=1}^n|a_i-\pi_{\mathcal B}(a_i)|_2^2$.
其中：
- $a_i$ 为第 $i$ 个数据点。
- $\pi_{\mathcal B}(a_i)$ 为数据点在子空间上的正交投影。
- 误差沿垂直于子空间的方向度量。

**※【定义】** 最优子空间拟合问题
目标是在所有维数为 $k$、经过原点的线性子空间中，寻找使 SSE 最小的子空间：$\mathcal B^*\in\arg\min_{\dim\mathcal B=k}\operatorname{SSE}(A,\mathcal B)$.

利用标准正交基矩阵 $W$，可以写为：$\min_{W^TW=I_k}|A-AWW^T|_{\mathrm F}^2$.
其中：
- $AW\in\mathbb R^{n\times k}$ 为数据的低维坐标矩阵。
- $AWW^T\in\mathbb R^{n\times d}$ 为数据的重构矩阵。
- $|\cdot|_{\mathrm F}$ 为 Frobenius 范数。

与普通线性回归不同，子空间拟合不需要响应变量，而是直接最小化数据点到子空间的正交距离，因此属于无监督学习（Unsupervised Learning）问题。
这一优化问题的约束 $W^TW=I_k$ 一般不是凸约束，不能直接套用普通凸优化方法。SVD 为其提供了全局最优解。

## §2 奇异值分解（Singular Value Decomposition）

### §2.1 SVD 的定义

**※【定理】** 奇异值分解（Singular Value Decomposition, SVD）
对于任意实矩阵 $A\in\mathbb R^{n\times d}$，均存在正交矩阵：$U\in\mathbb R^{n\times n},\, V\in\mathbb R^{d\times d}$.
以及矩形对角矩阵：$S\in\mathbb R^{n\times d}$.
使得：$A=USV^T$.
其中：$U^TU=UU^T=I_n$, $V^TV=VV^T=I_d$.
设 $r=\operatorname{rank}(A)$，则 $S$ 的非零对角元素为：$\sigma_1\geq\sigma_2\geq\cdots\geq\sigma_r>0$.
称为矩阵 $A$ 的奇异值（Singular Values）。对于 $j>r$，约定 $\sigma_j=0$。

**※【定义】** 左奇异向量与右奇异向量
将正交矩阵写为：$U=[u_1,\ldots,u_n],\, V=[v_1,\ldots,v_d]$.
其中：
- $u_j\in\mathbb R^n$ 为左奇异向量（Left Singular Vector）。
- $v_j\in\mathbb R^d$ 为右奇异向量（Right Singular Vector）。
对于 $1\leq j\leq r$，有：$Av_j=\sigma_ju_j$, $A^Tu_j=\sigma_jv_j$.
这些等式说明，矩阵 $A$ 将右奇异向量 $v_j$ 映射为左奇异向量 $u_j$ 方向上长度为 $\sigma_j$ 的向量。

**※【性质】** 奇异向量的正交性
左、右奇异向量分别构成所在空间的标准正交基：$u_i^Tu_j=\delta_{ij}$, $v_i^Tv_j=\delta_{ij}$.
因此：${u_1,\ldots,u_n}$ 为 $\mathbb R^n$ 的标准正交基。${v_1,\ldots,v_d}$ 为 $\mathbb R^d$ 的标准正交基。

奇异向量的选取一般不唯一。例如奇异值重复时，可以在相应的奇异子空间内选择不同标准正交基；奇异向量的符号也可以同时改变。

### §2.2 完整与紧凑 SVD（Full and Compact SVD）

**※【定义】** 完整 SVD（Full SVD）
对于 $A\in\mathbb R^{n\times d}$：$A=USV^T$.
三个矩阵的维数分别为：
- $U$：$n\times n$。   
- $S$：$n\times d$。
- $V^T$：$d\times d$。
矩阵 $S$ 除对角线上的奇异值外，其余元素均为零。

**※【定义】** 紧凑 SVD（Compact SVD）
设 $r=\operatorname{rank}(A)$。仅保留非零奇异值及对应奇异向量：$A=U_rS_rV_r^T$.
其中：
- $U_r=[u_1,\ldots,u_r]\in\mathbb R^{n\times r}$.
- $S_r=\operatorname{diag}(\sigma_1,\ldots,\sigma_r)\in\mathbb R^{r\times r}$.
- $V_r=[v_1,\ldots,v_r]\in\mathbb R^{d\times r}$.

**※【推论】** SVD 与矩阵四个基本子空间
设 $A\in\mathbb R^{n\times d}$ 的秩为 $r$，则：
- $\operatorname{Col}(A)=\operatorname{span}(u_1,\ldots,u_r)$.
- $\operatorname{Row}(A)=\operatorname{span}(v_1,\ldots,v_r)$.
- $\ker(A)=\operatorname{span}(v_{r+1},\ldots,v_d)$.
- $\ker(A^T)=\operatorname{span}(u_{r+1},\ldots,u_n)$.

因此，SVD 同时揭示了矩阵的列空间、行空间与零空间的结构。

### §2.3 SVD 的几何意义（Geometric Interpretation）

矩阵 $A$ 对任意向量 $x\in\mathbb R^d$ 的作用可以分解为三个步骤：$Ax=USV^Tx$.

**第一步：坐标变换**
令：$p=V^Tx\in\mathbb R^d$. 其中：$p_j=\langle v_j,x\rangle$.
由于 $V$ 为正交矩阵：$|p|_2=|x|_2$.
这一步仅改变坐标系，不改变向量长度。

**第二步：沿奇异方向缩放**
令：$q=Sp\in\mathbb R^n$. 则：$q_j=\sigma_jp_j,\, 1\leq j\leq r$. $q_j=0,\, r<j\leq n$.
奇异值决定对应方向的伸缩程度。

**第三步：变换回输出坐标系**
令：$y=Uq=Ax$. 于是：$Ax=\sum_{j=1}^r\sigma_j\langle v_j,x\rangle u_j$.
即矩阵 $A$ 的作用可以理解为：
1. 通过 $V^T$ 进入右奇异向量坐标系。
2. 通过 $S$ 沿各坐标方向缩放。
3. 通过 $U$ 转换到左奇异向量坐标系。

特别地，当 $x=v_j$ 时：$Av_j=\sigma_ju_j$.
这意味着单位球面上的主方向经过矩阵 $A$ 的变换后，形成一个椭球，其非零半轴长度为奇异值。

**※【性质】** 最大伸缩方向
对于任意单位向量 $x$：$|Ax|_2\leq\sigma_1$. 且当 $x=v_1$ 时取等号。
因此：$\max_{|x|_2=1}|Ax|_2=\sigma_1$.

**证明**
将单位向量写为：$x=\sum_{j=1}^d\alpha_jv_j,\, \sum_{j=1}^d\alpha_j^2=1$.
则：$Ax=\sum_{j=1}^r\sigma_j\alpha_ju_j$.
由于左奇异向量标准正交：
$|Ax|_2^2=\sum_{j=1}^r\sigma_j^2\alpha_j^2\leq\sigma_1^2\sum_{j=1}^d\alpha_j^2=\sigma_1^2$. 当 $x=v_1$ 时取等号。

### §2.4 秩一展开与矩阵范数（Rank-One Expansion and Matrix Norms）

**※【推论】** SVD 的秩一展开（Rank-One Expansion）
设 $A$ 的秩为 $r$，则：$A=\sum_{j=1}^r\sigma_ju_jv_j^T$. 其中 $u_jv_j^T\in\mathbb R^{n\times d}$ 是秩为 $1$ 的矩阵。
这些秩一矩阵关于 Frobenius 内积两两正交：$\langle u_iv_i^T,u_jv_j^T\rangle_{\mathrm F}=(u_i^Tu_j)(v_i^Tv_j)=\delta_{ij}$.

**※【定义】** 谱范数（Spectral Norm）
矩阵 $A$ 的谱范数定义为：$|A|_2=\max_{|x|_2=1}|Ax|_2$.
由 SVD 可得：$|A|_2=\sigma_1$. 即谱范数等于最大奇异值。

**※【定义】** Frobenius 范数（Frobenius Norm）
对于 $A\in\mathbb R^{n\times d}$，定义：$|A|_{\mathrm F}=\sqrt{\sum_{i=1}^n\sum_{\ell=1}^dA_{i\ell}^2}$.
其平方满足：$|A|_{\mathrm F}^2=\operatorname{tr}(A^TA)=\sum_{j=1}^r\sigma_j^2$.
**证明**
由 $A=USV^T$：
$\begin{aligned}|A|_{\mathrm F}^2&=\operatorname{tr}(A^TA)=\operatorname{tr}(VS^TSV^T)=\operatorname{tr}(S^TS)=\sum_{j=1}^r\sigma_j^2.\end{aligned}$.
因此：
- 谱范数衡量矩阵的最大伸缩能力。
- Frobenius 范数的平方衡量所有奇异方向上的总平方能量。

## §3 特征值与奇异值的关系（Eigenvalues and Singular Values）

### §3.1 实对称矩阵的特征值分解

**※【定义】** 特征值与特征向量（Eigenvalue and Eigenvector）
设 $M\in\mathbb R^{d\times d}$，若存在非零向量 $v$ 和标量 $\lambda$，使：$Mv=\lambda v$.
则称 $\lambda$ 为矩阵 $M$ 的特征值，$v$ 为对应的特征向量。

**※【定理】** 实对称矩阵的谱定理（Spectral Theorem）
设 $M\in\mathbb R^{d\times d}$ 为实对称矩阵，则存在正交矩阵 $V$ 和实对角矩阵 $\Lambda$，使得：$M=V\Lambda V^T$.
其中：
- $V=[v_1,\ldots,v_d]$.
- $\Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_d)$.
且：$Mv_j=\lambda_jv_j$. 特征向量可选为一组标准正交基。

### §3.2 SVD 与 Gram 矩阵

**※【定义】** Gram 矩阵（Gram Matrix）
对于 $A\in\mathbb R^{n\times d}$，定义：$M_R=A^TA\in\mathbb R^{d\times d}$. $M_L=AA^T\in\mathbb R^{n\times n}$.
两者均为实对称半正定矩阵。
例如：$x^TM_Rx=x^TA^TAx=|Ax|_2^2\geq0$.
因此：$A^TA\succeq0,\, AA^T\succeq0$.

**※【定理】** 奇异值与 Gram 矩阵的特征值
设 $A=USV^T$，则：$A^TA=V(S^TS)V^T$, $AA^T=U(SS^T)U^T$.
因此：$A^TAv_j=\sigma_j^2v_j$, $AA^Tu_j=\sigma_j^2u_j,\, 1\leq j\leq r$.
即：
- 右奇异向量是 $A^TA$ 的特征向量。
- 左奇异向量是 $AA^T$ 的特征向量。
- 对应非零特征值均为奇异值的平方。

两个 Gram 矩阵具有相同的正特征值及其重数，但零特征值的重数可能不同。

**证明**
由 SVD：$A^TA=(USV^T)^T(USV^T)$ $=VS^TU^TUSV^T$ $=V(S^TS)V^T$ 
由于 $S^TS$ 为对角矩阵，且对角元素为 $\sigma_j^2$，因此：$A^TAv_j=\sigma_j^2v_j$.
同理：$AA^T=U(SS^T)U^T$.  得到：$AA^Tu_j=\sigma_j^2u_j$.

**※【推论】** 通过特征值分解恢复奇异向量
若已知：$A^TAv_j=\lambda_jv_j,\,|v_j|_2=1,\,\lambda_j>0$.
则对应奇异值为：$\sigma_j=\sqrt{\lambda_j}$. 左奇异向量为：$u_j=\frac{Av_j}{\sigma_j}$.

因此，可以通过对 $A^TA$ 进行特征值分解，恢复矩阵 $A$ 的非零奇异值及相应奇异向量。

### §3.3 SVD 的存在性证明（Existence of SVD）

**※【定理】** 任意实矩阵均存在奇异值分解
设 $A\in\mathbb R^{n\times d}$，则存在正交矩阵 $U,V$ 和矩形对角矩阵 $S$，使：$A=USV^T$.
**证明**
由于 $A^TA$ 为实对称半正定矩阵，由谱定理，存在标准正交特征向量基：$v_1,\ldots,v_d$.
其对应特征值可排列为：$\lambda_1\geq\cdots\geq\lambda_r>0=\lambda_{r+1}=\cdots=\lambda_d$.
定义：$\sigma_j=\sqrt{\lambda_j},\, 1\leq j\leq r$.
以及：$u_j=\frac{Av_j}{\sigma_j}$.

首先证明 $u_1,\ldots,u_r$ 标准正交：$\begin{aligned}u_i^Tu_j=\frac{v_i^TA^TAv_j}{\sigma_i\sigma_j}=\frac{\lambda_jv_i^Tv_j}{\sigma_i\sigma_j}=\delta_{ij}.\end{aligned}$
对于 $j>r$：$|Av_j|_2^2=v_j^TA^TAv_j=0$.
因此：$Av_j=0$.

又因为 ${v_1,\ldots,v_d}$ 构成 $\mathbb R^d$ 的标准正交基：$I_d=\sum_{j=1}^dv_jv_j^T$.
于是：$\begin{aligned}A&=AI_d=\sum_{j=1}^dAv_jv_j^T=\sum_{j=1}^r\sigma_ju_jv_j^T\end{aligned}$.

最后，将 $u_1,\ldots,u_r$ 扩充为 $\mathbb R^n$ 的标准正交基，构造正交矩阵 $U$。
取 $V=[v_1,\ldots,v_d]$，并将非零奇异值排列在矩形对角矩阵 $S$ 中，即得：$A=USV^T$.
证毕。

## §4 最佳秩 $k$ 近似（Best Rank-$k$ Approximation）

### §4.1 截断 SVD（Truncated SVD）

**※【定义】** 截断 SVD
设矩阵 $A$ 的秩为 $r$，其奇异值分解为：$A=\sum_{j=1}^r\sigma_ju_jv_j^T$.
对于 $0\leq k\leq r$，定义截断 SVD：$A_k=\sum_{j=1}^k\sigma_ju_jv_j^T$.
当 $k=0$ 时，约定 $A_0=0$。若 $k\geq1$：$A_k=U_kS_kV_k^T$.
其中：
- $U_k=[u_1,\ldots,u_k]$.
- $S_k=\operatorname{diag}(\sigma_1,\ldots,\sigma_k)$.
- $V_k=[v_1,\ldots,v_k]$.
并且：$A_k=AV_kV_k^T$.

因此，截断 SVD 等价于将数据矩阵的每一行投影到前 $k$ 个右奇异向量张成的子空间。

### §4.2 Eckart–Young 定理

**※【定理】** Eckart–Young 定理（Eckart–Young Theorem）
设 $A\in\mathbb R^{n\times d}$ 的秩为 $r$，奇异值满足：$\sigma_1\geq\cdots\geq\sigma_r>0$.
对于 $0\leq k\leq r$，令：$A_k=\sum_{j=1}^k\sigma_ju_jv_j^T$. 并约定 $\sigma_{r+1}=0$。
则 $A_k$ 是所有秩不超过 $k$ 的矩阵中，在 Frobenius 范数及谱范数意义下的最佳近似。

**Frobenius 范数：**$\min_{\operatorname{rank}(B)\leq k}|A-B|_{\mathrm F}^2=|A-A_k|_{\mathrm F}^2=\sum_{j=k+1}^r\sigma_j^2$.
**谱范数：**$\min_{\operatorname{rank}(B)\leq k}|A-B|_2=|A-A_k|_2=\sigma_{k+1}$.
两种误差的含义不同：
- Frobenius 误差平方等于所有被舍弃奇异方向的平方能量之和。
- 谱范数误差等于被舍弃方向中的最大奇异值。
若 $\sigma_k>\sigma_{k+1}$，且 $1\leq k<r$，则最佳秩 $k$ 近似唯一；若截断位置存在相等奇异值，则最优近似可能不唯一。

### §4.3 投影误差与保留能量（Projection Error and Retained Energy）

**※【引理】** 正交投影的误差分解
设 $W\in\mathbb R^{d\times k}$，满足 $W^TW=I_k$，令：$P=WW^T$.
则：$|A-AP|_{\mathrm F}^2=|A|_{\mathrm F}^2-|AW|_{\mathrm F}^2$.

**证明**
由于 $P$ 是正交投影矩阵：$P^T=P,\, P^2=P$.
有：$A=AP+A(I-P)$.
且：$\langle AP,A(I-P)\rangle_{\mathrm F}=\operatorname{tr}(PA^TA(I-P))=0$.

因此由 Frobenius 范数下的勾股定理：$|A|_{\mathrm F}^2=|AP|_{\mathrm F}^2+|A(I-P)|_{\mathrm F}^2$.
另一方面：$\begin{aligned}|AP|_{\mathrm F}^2=\operatorname{tr}(PA^TAP)=\operatorname{tr}(W^TA^TAW)=|AW|_{\mathrm F}^2.\end{aligned}$
所以：$|A-AP|_{\mathrm F}^2=|A|_{\mathrm F}^2-|AW|_{\mathrm F}^2$.
证毕。

该引理说明，**最小化投影误差等价于最大化投影后保留的平方能量**。

### §4.4 最优投影方向的证明（Optimal Retained Directions）

**※【命题】** 前 $k$ 个右奇异向量最大化保留能量
设 $A=USV^T$，则：$\max_{W^TW=I_k}|AW|_{\mathrm F}^2=\sum_{j=1}^k\sigma_j^2$.
最优解之一为：$W=V_k=[v_1,\ldots,v_k]$.

**证明**
对于任意满足 $W^TW=I_k$ 的矩阵 $W$，令：$P=WW^T$.
定义：$\alpha_j=|W^Tv_j|_2^2=v_j^TPv_j$. 则：$0\leq\alpha_j\leq1$.
同时，由于 $V$ 是正交矩阵：$\begin{aligned}\sum_{j=1}^d\alpha_j&=\sum_{j=1}^dv_j^TPv_j=\operatorname{tr}(V^TPV)=\operatorname{tr}(P)=k\end{aligned}$.
利用：$A^TA=\sum_{j=1}^d\sigma_j^2v_jv_j^T$.
得到：$\begin{aligned}|AW|_{\mathrm F}^2=\operatorname{tr}(W^TA^TAW)=\sum_{j=1}^d\sigma_j^2\alpha_j\end{aligned}$.
由于 $\sum_{j=1}^d\alpha_j=k$：$\sum_{j=1}^k(1-\alpha_j)=\sum_{j=k+1}^d\alpha_j$.

又因为奇异值按降序排列：$\sigma_1^2\geq\cdots\geq\sigma_d^2$.

所以：
$\begin{aligned}\sum_{j=1}^k\sigma_j^2-\sum_{j=1}^d\alpha_j\sigma_j^2=\sum_{j=1}^k(1-\alpha_j)\sigma_j^2-\sum_{j=k+1}^d\alpha_j\sigma_j^2\geq\sigma_k^2\left(\sum_{j=1}^k(1-\alpha_j)-\sum_{j=k+1}^d\alpha_j\right)=0.\end{aligned}$

因此 $|AW|_{\mathrm F}^2\leq\sum_{j=1}^k\sigma_j^2$.

当 $W=V_k$ 时：$\alpha_j=\begin{cases}1,&j\leq k,\\0,&j>k\end{cases}$. 从而取到等号。证毕。

结合 §4.3 的投影误差分解：$\min_{W^TW=I_k}|A-AWW^T|_{\mathrm F}^2=\sum_{j=k+1}^r\sigma_j^2$, 
这就证明了前 $k$ 个右奇异向量张成的子空间，是最优的 $k$ 维投影子空间。

### §4.5 从投影问题推广到所有低秩矩阵

**※【命题】** 截断 SVD 的 Frobenius 最优性
设 $B\in\mathbb R^{n\times d}$，且 $\operatorname{rank}(B)\leq k$，则：$|A-B|_{\mathrm F}^2\geq\sum_{j=k+1}^r\sigma_j^2$.

**证明**
取包含 $B$ 行空间的一个 $k$ 维子空间，并令 $P$ 为其正交投影矩阵，则：$BP=B$.
将误差分解为：$A-B=A(I-P)+(AP-B)$.

由于第一项的每一行均垂直于投影子空间，而第二项的每一行均属于该子空间，因此两项正交。
由勾股定理：$|A-B|_{\mathrm F}^2=|A(I-P)|_{\mathrm F}^2+|AP-B|_{\mathrm F}^2$
因此：$|A-B|_{\mathrm F}^2\geq|A(I-P)|_{\mathrm F}^2$

由最优投影方向的结论：$|A(I-P)|_{\mathrm F}^2\geq\sum_{j=k+1}^r\sigma_j^2$. 所以：$|A-B|_{\mathrm F}^2\geq\sum_{j=k+1}^r\sigma_j^2$.

当：$P=V_kV_k^T,\, B=AP=A_k$ 时，两个不等式均取等号。证毕。

### §4.6 谱范数意义下的最佳低秩近似

**※【命题】** 截断 SVD 的谱范数最优性
设 $0\leq k<r$，对于任意满足 $\operatorname{rank}(B)\leq k$ 的矩阵 $B$：$|A-B|_2\geq\sigma_{k+1}$.

**证明**
考虑由前 $k+1$ 个右奇异向量张成的子空间：$E=\operatorname{span}(v_1,\ldots,v_{k+1})$.
由于：$\dim E=k+1$. 而：$\operatorname{rank}(B)\leq k$.
因此线性映射 $B$ 在 $E$ 上的限制必存在非零零向量。

故可以取单位向量：$x=\sum_{j=1}^{k+1}c_jv_j\in E\cap\ker B$. 满足：$\sum_{j=1}^{k+1}c_j^2=1,\, Bx=0$.
由谱范数定义：$|A-B|_2^2\geq|(A-B)x|_2^2$. 由于 $Bx=0$：$|(A-B)x|_2^2=|Ax|_2^2$.
利用奇异向量的正交性：$\begin{aligned}|Ax|_2^2&=\left|\sum_{j=1}^{k+1}\sigma_jc_ju_j\right|_2^2=\sum_{j=1}^{k+1}\sigma_j^2c_j^2\geq\sigma_{k+1}^2\sum_{j=1}^{k+1}c_j^2=\sigma_{k+1}^2.\end{aligned}$.

因此：$|A-B|_2\geq\sigma_{k+1}$. 另一方面：$A-A_k=\sum_{j=k+1}^r\sigma_ju_jv_j^T$.
其最大奇异值恰为 $\sigma_{k+1}$，因此：$|A-A_k|_2=\sigma_{k+1}$.
故 $A_k$ 为谱范数意义下的最佳秩 $k$ 近似。
证毕.

## §5 根据奇异值选择近似秩（Choosing the Rank）

### §5.1 保留能量比例（Fraction of Energy Retained）

**※【定义】** 保留能量比例
设 $A\neq0$，其非零奇异值为 $\sigma_1,\ldots,\sigma_r$。
保留前 $k$ 个奇异值时，定义保留能量比例：$E(k)=\frac{\sum_{j=1}^k\sigma_j^2}{\sum_{j=1}^r\sigma_j^2}$.
由于：$|A|_{\mathrm F}^2=\sum_{j=1}^r\sigma_j^2$,
以及：$|A-A_k|_{\mathrm F}^2=\sum_{j=k+1}^r\sigma_j^2$,
因此：$E(k)=1-\frac{|A-A_k|_{\mathrm F}^2}{|A|_{\mathrm F}^2}$,
即：$\frac{|A-A_k|_{\mathrm F}^2}{|A|_{\mathrm F}^2}=1-E(k)$.

若希望保留至少 $95\%$ 的总平方能量，则选择满足：$E(k)\geq0.95$ 的最小整数 $k$。

### §5.2 不同奇异值衰减速度的比较

**※【例题】** 两种奇异值谱下的秩选择
考虑两个均具有 $8$ 个非零奇异值的矩阵。

**情形一：几何衰减**
设：$\sigma_j^2=2^{1-j},\, j=1,\ldots,8$ 其平方奇异值迅速衰减。
计算保留能量比例：$E(k)=\frac{\sum_{j=1}^k2^{1-j}}{\sum_{j=1}^82^{1-j}}$

为使 $E(k)\geq0.95$，最小需要：$k=5$.

**情形二：缓慢衰减**
设：$\sigma_j^2=\frac1j,\, j=1,\ldots,8$.
则：$E(k)=\frac{\sum_{j=1}^k1/j}{\sum_{j=1}^81/j}$. 为保留至少 $95\%$ 的能量，最小需要：$k=7$.
因此：
- 奇异值衰减快：少量奇异方向即可保留大部分信息，适合低秩近似。
- 奇异值衰减慢：需要更多奇异方向，低秩压缩效果较弱。

### §5.3 最佳秩二近似的计算

**※【例题】** 根据奇异值计算低秩近似误差
设：$A\in\mathbb R^{8\times4}$. 其平方奇异值分别为：$\sigma_1^2=10,\,\sigma_2^2=5,\,\sigma_3^2=2,\,\sigma_4^2=1$.
求最佳秩二近似 $A_2$ 的秩、范数、近似误差及能量保留比例。
**解**
由于四个奇异值均非零：$\operatorname{rank}(A)=4$.
由谱范数定义：$|A_2|_2^2=\sigma_1^2=10$.
原矩阵的 Frobenius 范数平方为：$|A|_{\mathrm F}^2=10+5+2+1=18$.
由 Eckart–Young 定理：$|A-A_2|_{\mathrm F}^2=\sigma_3^2+\sigma_4^2=2+1=3$.
谱范数误差平方为：$|A-A_2|_2^2=\sigma_3^2=2$.
保留能量比例：$E(2)=\frac{10+5}{18}=\frac56\approx83.33\%$.
若保留三个奇异方向，则：$E(3)=\frac{10+5+2}{18}=\frac{17}{18}\approx94.44\%$.

因此，最佳秩二近似可以保留原矩阵约 $83.33\%$ 的总平方能量，舍弃部分的 Frobenius 误差平方为 $3$。