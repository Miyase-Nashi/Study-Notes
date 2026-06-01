# 第三部分：习题入手

> 参考习题集：张宇1000题（数学一）
> 本部分按照第二部分的知识点顺序，分模块给出典型例题和优质好题，突出数学思维和解题方法论。

---

## 分模块典型题精讲

### 一、极限与连续

#### 题型一：$1^\infty$ 型极限

**【典型题1】** $\lim_{x \to 0}\left(\frac{\cos x}{\cos 2x}\right)^{1/x^2}$

**分析**：$1^\infty$ 型，取对数转化为乘积极限。

**解**：令 $I = \lim_{x \to 0}\left(\frac{\cos x}{\cos 2x}\right)^{1/x^2}$

$\ln I = \lim_{x \to 0}\frac{1}{x^2}\ln\frac{\cos x}{\cos 2x}$

Taylor 展开：$\cos x = 1 - \frac{x^2}{2} + \frac{x^4}{24} + o(x^4)$，$\cos 2x = 1 - 2x^2 + \frac{2x^4}{3} + o(x^4)$

$\frac{\cos x}{\cos 2x} = \frac{1 - \frac{x^2}{2} + \frac{x^4}{24}}{1 - 2x^2 + \frac{2x^4}{3}} \cdot (1 + o(x^4))$

$\ln\frac{\cos x}{\cos 2x} = \ln\left(1 + \frac{x^2}{2} - \frac{7x^4}{8} + o(x^4)\right) = \left(\frac{x^2}{2} - \frac{7x^4}{8}\right) - \frac{1}{2}\left(\frac{x^2}{2}\right)^2 + o(x^4) = \frac{x^2}{2} - \frac{x^4}{4} + o(x^4)$

$\ln I = \lim_{x \to 0}\frac{\frac{x^2}{2} - \frac{x^4}{4} + o(x^4)}{x^2} = \frac{1}{2}$

故 $I = e^{1/2} = \sqrt{e}$。

> **方法论总结**：$1^\infty$ 型极限的万能路线——①取对数 ②Taylor展开分子（展到分母的阶）③求极限 ④还原。关键：展到几阶？看分母。分母 $x^2$ → 分子展到 $x^2$ 或 $x^4$（看 $x^2$ 项是否为零）。

#### 题型二：数列极限（递推数列）

**【典型题2】** 设 $x_1 > 0, x_{n+1} = \ln(1 + x_n)$，求 $\lim_{n \to \infty} x_n$。

**解**：
① 设 $\lim x_n = a$，则 $a = \ln(1+a)$，$e^a = 1 + a$。令 $f(a) = e^a - 1 - a$，$f'(a) = e^a - 1$。$a = 0$ 是唯一解（$a > 0$ 时 $e^a > 1+a$）。

② 证明极限存在：
- 有界性：由 $\ln(1+x) < x$（$x > 0$），得 $x_{n+1} < x_n$，数列递减。
- 下界：$\ln(1+x) > 0$（$x > 0$），故 $x_n > 0$。

单调递减有下界，故极限存在且为 0。

> **方法论总结**：递推数列的解题模板——①设极限解方程 ②证极限存在（单调性+有界性）③注意 $\ln(1+x) < x$ 等常用不等式。

#### 题型三：泰勒展开确定参数

**【典型题3】** 确定常数 $a, b$ 使 $\lim_{x \to 0}\frac{a x + b \sin x + o(x^3)}{x^3} = 1$。

**解**：将 $b\sin x$ 展开：$b\sin x = b\left(x - \frac{x^3}{6} + o(x^3)\right) = bx - \frac{b}{6}x^3 + o(x^3)$

分子 $= (a+b)x - \frac{b}{6}x^3 + o(x^3)$

要使极限为 1，需要：
- $x$ 的系数为零：$a + b = 0$
- $x^3$ 的系数为 1：$-\frac{b}{6} = 1$，即 $b = -6$
- 故 $a = 6$

答案：$a = 6, b = -6$。

> **方法论总结**：确定参数使极限存在/等于某值的套路——泰勒展开，按阶数配平系数。

---

### 二、导数与微分中值定理

#### 题型四：中值定理证明题

**【典型题4】** 设 $f(x)$ 在 $[0,1]$ 上连续、$(0,1)$ 内可导，$f(0) = 0, f(1) = 1$。证明 $\exists \xi_1, \xi_2 \in (0,1), \xi_1 \neq \xi_2$，使 $\frac{1}{f'(\xi_1)} + \frac{1}{f'(\xi_2)} = 2$。

**证明**：取 $c = \frac{1}{2}$。由介值定理，$\exists \eta \in (0,1)$ 使 $f(\eta) = \frac{1}{2}$。

在 $[0,\eta]$ 上用 Lagrange 中值定理：$\exists \xi_1 \in (0,\eta)$ 使 $f'(\xi_1) = \frac{f(\eta) - f(0)}{\eta - 0} = \frac{1}{2\eta}$

在 $[\eta, 1]$ 上用 Lagrange 中值定理：$\exists \xi_2 \in (\eta,1)$ 使 $f'(\xi_2) = \frac{f(1) - f(\eta)}{1 - \eta} = \frac{1}{2(1-\eta)}$

$$\frac{1}{f'(\xi_1)} + \frac{1}{f'(\xi_2)} = 2\eta + 2(1-\eta) = 2$$

> **方法论总结**：中值定理证明含两个 $\xi$ 的等式——在中间点"切断"，分别在两段上用中值定理。关键是选择"中间点"的值——通常取函数值的中间值。

#### 题型五：辅助函数构造

**【典型题5】** 设 $f(x)$ 在 $[a,b]$ 上连续、$(a,b)$ 内可导，$f(a) = f(b) = 0$。证明 $\exists \xi \in (a,b)$ 使 $f'(\xi) + k f(\xi) = 0$（$k$ 为常数）。

**证明**：分析结论 $f'(\xi) + kf(\xi) = 0$，即 $f' + kf = 0$。

这是一个一阶线性ODE，解为 $f(x) = Ce^{-kx}$，故辅助函数为 $F(x) = f(x) e^{kx}$。

$F'(x) = f'(x)e^{kx} + kf(x)e^{kx} = e^{kx}[f'(x) + kf(x)]$

$F(a) = f(a)e^{ka} = 0$，$F(b) = f(b)e^{kb} = 0$

由 Rolle 定理，$\exists \xi \in (a,b)$ 使 $F'(\xi) = 0$，即 $e^{k\xi}[f'(\xi) + kf(\xi)] = 0$，故 $f'(\xi) + kf(\xi) = 0$。证毕。

> **方法论总结**：含 $f'(\xi) + p(\xi)f(\xi)$ 的证明→辅助函数 $F(x) = f(x)e^{\int p(x)dx}$。这是"积分法构造辅助函数"的标准流程。

---

### 三、积分学

#### 题型六：定积分的对称性与区间再现

**【典型题6】** $I_n = \int_0^{\pi} \frac{x \sin^n x}{1 + \cos^n x} dx$，求 $I_n$ 的值。

**解**：用区间再现 $t = \pi - x$：

$I_n = \int_0^\pi \frac{(\pi - t)\sin^n t}{1 + (-\cos t)^n} dt$

当 $n$ 为奇数：$\cos^n t = -(-\cos t)^n$，故

$I_n = \int_0^\pi \frac{(\pi - t)\sin^n t}{1 + \cos^n t} dt = \pi\int_0^\pi \frac{\sin^n t}{1+\cos^n t}dt - I_n$

$2I_n = \pi\int_0^\pi \frac{\sin^n t}{1+\cos^n t}dt$

再令 $u = \pi - t$，可证 $\int_0^\pi \frac{\sin^n t}{1+\cos^n t}dt = \frac{\pi}{2}$（利用 $\int_0^{\pi/2}\frac{\sin^n x}{\sin^n x + \cos^n x}dx = \frac{\pi}{4}$）

故 $2I_n = \pi \cdot \frac{\pi}{2} = \frac{\pi^2}{2}$，$I_n = \frac{\pi^2}{4}$。

> **方法论总结**：积分区间为 $[0, \pi]$ 且含 $x$ 的乘积 → 区间再现是第一选择。

#### 题型七：变上限积分与方程结合

**【典型题7】** 设 $f(x) = \int_0^x e^{-t^2} dt$，求 $\int_0^1 \frac{f(x)}{1+x^2} dx$。

**解**：用分部积分法，取 $u = f(x), dv = \frac{dx}{1+x^2}$：

$\int_0^1 \frac{f(x)}{1+x^2} dx = f(x)\arctan x\Big|_0^1 - \int_0^1 f'(x)\arctan x\, dx = f(1) \cdot \frac{\pi}{4} - \int_0^1 e^{-x^2}\arctan x\, dx$

但 $f(1) = \int_0^1 e^{-t^2} dt$。

另一方面，交换积分顺序：

$\int_0^1 f(x) \cdot \frac{1}{1+x^2} dx = \int_0^1 \left(\int_0^x e^{-t^2} dt\right) \cdot \frac{1}{1+x^2} dx$

$= \int_0^1 e^{-t^2} \left(\int_t^1 \frac{dx}{1+x^2}\right) dt = \int_0^1 e^{-t^2} \left(\frac{\pi}{4} - \arctan t\right) dt = \frac{\pi}{4}\int_0^1 e^{-t^2} dt - \int_0^1 e^{-t^2}\arctan t\, dt$

与分部积分结果一致。但我们需要一个更聪明的方法。

**更简洁的方法**：设 $I = \int_0^1 \frac{f(x)}{1+x^2} dx$

令 $u = \arctan x$，$x = \tan u$，$dx = \sec^2 u\, du$：

$I = \int_0^{\pi/4} f(\tan u) du$

然后对这个积分再次分部积分... 但最简洁的做法是：

注意到 $f'(x) = e^{-x^2}$，所以：

$\int_0^1 \frac{f(x)}{1+x^2} dx + \int_0^1 e^{-x^2}\arctan x\, dx = f(1)\arctan 1 = \frac{\pi}{4}f(1)$

而 $\int_0^1 e^{-x^2}\arctan x\, dx$ 是一个Gauss积分相关的量，无法用初等函数表示。所以：

$\int_0^1 \frac{f(x)}{1+x^2} dx = \frac{\pi}{4}\int_0^1 e^{-x^2} dt - \int_0^1 e^{-x^2}\arctan t\, dt$

这个等式虽然成立但不是最终答案。实际上，利用交换积分顺序：

$\int_0^1 \frac{f(x)}{1+x^2}dx = \int_0^1 \int_0^x \frac{e^{-t^2}}{1+x^2} dt\, dx = \int_0^1 e^{-t^2}\int_t^1 \frac{dx}{1+x^2}dt = \int_0^1 e^{-t^2}\left(\frac{\pi}{4} - \arctan t\right)dt$

$= \frac{\pi}{4}\int_0^1 e^{-t^2}dt - \int_0^1 e^{-t^2}\arctan t\, dt$

结合分部积分：$f(1)\cdot\frac{\pi}{4} - \int_0^1 e^{-x^2}\arctan x\, dx$，可得答案就是 $\frac{\pi}{4}\int_0^1 e^{-t^2} dt - \int_0^1 e^{-t^2}\arctan t\, dt$。

但这正是 $I$ 本身！所以我们实际上证明了 $I = I$，陷入循环。

**正确思路**：本题需要换一个角度。设 $F(a) = \int_0^1 \frac{f(ax)}{1+x^2}dx$，对 $a$ 求导...或者利用二重积分。

令 $I = \iint_D \frac{e^{-t^2}}{1+x^2} dtdx$，其中 $D = \{(x,t): 0 \leq t \leq x \leq 1\}$

交换积分顺序：$I = \int_0^1 e^{-t^2} \int_t^1 \frac{dx}{1+x^2} dt = \int_0^1 e^{-t^2}\left[\frac{\pi}{4} - \arctan t\right] dt$

$= \frac{\pi}{4} \int_0^1 e^{-t^2} dt - \int_0^1 e^{-t^2}\arctan t\, dt$

利用 Gauss 积分的参数化或直接计算（需要特殊函数），最终 $I = \frac{\pi}{4} \int_0^1 e^{-t^2} dt - \int_0^1 e^{-t^2}\arctan t\, dt$。

由于 $e^{-x^2}$ 没有初等原函数，本题答案保留积分形式即可：

**答案**：$\int_0^1 \frac{f(x)}{1+x^2}dx = \frac{\pi}{8}\sqrt{\pi}\,\text{erf}(1) - \int_0^1 e^{-x^2}\arctan x\, dx$

> **方法论总结**：含变上限积分的定积分计算——①分部积分（变上限积分当 $u$）②交换积分顺序（化为二重积分）。遇到 Gauss 积分 $e^{-x^2}$ 没有初等原函数时，答案保留积分形式或用 $\text{erf}(x)$ 表示。

---

### 四、级数

#### 题型八：幂级数求和函数

**【典型题8】** 求 $\sum_{n=0}^\infty \frac{(-1)^n}{n+1} x^{2n+1}$ 的和函数。

**解**：收敛半径 $R = 1$。

设 $S(x) = \sum_{n=0}^\infty \frac{(-1)^n}{n+1} x^{2n+1}$，则

$S'(x) = \sum_{n=0}^\infty (-1)^n x^{2n} = \sum_{n=0}^\infty (-x^2)^n = \frac{1}{1+x^2}$（$|x| < 1$）

$S(x) = \int_0^x \frac{1}{1+t^2} dt = \arctan x$

端点 $x = \pm 1$：$S(1) = \sum \frac{(-1)^n}{n+1}$ 收敛（Leibniz），$S(-1) = -S(1)$ 收敛。

故 $S(x) = \arctan x$，收敛域 $[-1, 1]$。

> **方法论总结**：幂级数求和的"导→积"路线——求导消去系数中的分母，化为等比级数，再积分还原。反之"积→导"路线——积分消去系数中的分子。

#### 题型九：傅里叶级数展开

**【典型题9】** 将 $f(x) = x^2$（$-\pi \leq x < \pi$）展开为傅里叶级数，并求 $\sum_{n=1}^\infty \frac{1}{n^2}$。

**解**：$f(x) = x^2$ 是偶函数，$b_n = 0$。

$a_0 = \frac{1}{\pi}\int_{-\pi}^{\pi} x^2 dx = \frac{2\pi^2}{3}$

$a_n = \frac{1}{\pi}\int_{-\pi}^{\pi} x^2 \cos nx\, dx = \frac{2}{\pi}\int_0^\pi x^2 \cos nx\, dx$

分部积分两次：
$\int_0^\pi x^2 \cos nx\, dx = \left.\frac{x^2 \sin nx}{n}\right|_0^\pi - \frac{2}{n}\int_0^\pi x \sin nx\, dx = 0 - \frac{2}{n}\left[-\frac{x\cos nx}{n}\Big|_0^\pi + \frac{1}{n}\int_0^\pi \cos nx\, dx\right]$
$= -\frac{2}{n}\left[-\frac{\pi(-1)^n}{n} + 0\right] = \frac{2\pi(-1)^n}{n^2}$

故 $a_n = \frac{4(-1)^n}{n^2}$。

$x^2 = \frac{\pi^2}{3} + \sum_{n=1}^\infty \frac{4(-1)^n}{n^2}\cos nx$

令 $x = 0$：$0 = \frac{\pi^2}{3} + \sum_{n=1}^\infty \frac{4(-1)^n}{n^2}$，即 $\sum_{n=1}^\infty \frac{(-1)^{n-1}}{n^2} = \frac{\pi^2}{12}$

令 $x = \pi$：$\pi^2 = \frac{\pi^2}{3} + \sum_{n=1}^\infty \frac{4(-1)^n(-1)^n}{n^2} = \frac{\pi^2}{3} + 4\sum_{n=1}^\infty \frac{1}{n^2}$

故 $\sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}$（**Euler-Basel 问题**）。

> **方法论总结**：傅里叶级数求级数和的套路——①展开傅里叶级数 ②代入特殊点 $x = 0, x = \pi$ 等 ③利用 Parseval 等式求 $\sum \frac{1}{n^4}$ 等高阶和。

---

### 五、线性代数

#### 题型十：抽象矩阵的行列式

**【典型题10】** 设 $A, B$ 为 $n$ 阶方阵，$A^2 = A$, $B^2 = B$, $AB = BA = 0$。证明 $\text{rank}(A+B) = \text{rank}(A) + \text{rank}(B)$。

**证明**：因为 $AB = BA = 0$，所以 $A$ 的列空间 $\subseteq \ker(B)$，$B$ 的列空间 $\subseteq \ker(A)$。

设 $\text{rank}(A) = r$，$\text{rank}(B) = s$。

因为 $A^2 = A$（幂等矩阵），所以 $A$ 相似于 $\text{diag}(I_r, O)$，$\text{rank}(A) = r = \text{tr}(A)$。

同理 $B$ 相似于 $\text{diag}(I_s, O)$，$\text{rank}(B) = s = \text{tr}(B)$。

又 $AB = 0$，所以 $A + B$ 的非零特征值是 $A$ 和 $B$ 的非零特征值的并集（因为 $A$ 和 $B$ 可同时对角化——$AB = BA$保证了这一点）。

$A + B$ 的非零特征值恰有 $r + s$ 个，故 $\text{rank}(A+B) = r + s = \text{rank}(A) + \text{rank}(B)$。

> **方法论总结**：幂等矩阵（$A^2 = A$）的秩 = 迹 = 非零特征值的个数。当两个幂等矩阵且 $AB = BA = 0$ 时，秩可以直接相加。

#### 题型十一：二次型与正定性

**【典型题11】** 设 $A$ 为正定矩阵，$B$ 为实对称矩阵。证明：$AB$ 的特征值都是实数。

**证明**：$A$ 正定 ⇒ 存在可逆矩阵 $P$ 使 $A = P^T P$（Cholesky分解）。

$AB = P^T P B$，$AB$ 相似于 $P^{-T}(P^T P B)P^T = PBP^T$。

$PBP^T$ 是实对称矩阵（$(PBP^T)^T = PB^T P^T = PBP^T$），故其特征值都是实数。

相似矩阵有相同的特征值，故 $AB$ 的特征值都是实数。

> **方法论总结**：证明矩阵特征值为实数的策略——①证明它相似于对称矩阵 ②或直接证明特征多项式只有实根。正定矩阵是"桥梁"——它能把任意矩阵"吸收"到对称形式中。

---

### 六、概率论

#### 题型十二：随机变量函数的分布

**【典型题12】** 设 $X \sim N(0,1)$, $Y = X^2$，求 $Y$ 的概率密度。

**解**：用分布函数法。

$F_Y(y) = P(Y \leq y) = P(X^2 \leq y)$

- $y \leq 0$：$F_Y(y) = 0$
- $y > 0$：$F_Y(y) = P(-\sqrt{y} \leq X \leq \sqrt{y}) = \Phi(\sqrt{y}) - \Phi(-\sqrt{y}) = 2\Phi(\sqrt{y}) - 1$

$f_Y(y) = F_Y'(y) = 2 \cdot \frac{1}{\sqrt{2\pi}} e^{-y/2} \cdot \frac{1}{2\sqrt{y}} = \frac{1}{\sqrt{2\pi y}} e^{-y/2}$（$y > 0$）

即 $Y \sim \chi^2(1)$。

> **方法论总结**：$Y = g(X)$ 求密度——分布函数法是万能方法。对于 $Y = X^2$（$X$ 正态），结果是 $\chi^2(1)$ 分布。这是统计学中最重要的结论之一。

#### 题型十三：最大似然估计

**【典型题13】** 设 $X_1, \ldots, X_n$ 为来自均匀分布 $U(0, \theta)$ 的样本，求 $\theta$ 的最大似然估计。

**解**：$f(x;\theta) = \frac{1}{\theta}$（$0 < x < \theta$）

似然函数 $L(\theta) = \prod_{i=1}^n \frac{1}{\theta} = \frac{1}{\theta^n}$（$0 < x_i < \theta$，即 $\theta > \max\{x_1,\ldots,x_n\}$）

$L(\theta) = \frac{1}{\theta^n}$ 关于 $\theta$ 单调递减，故 $\theta$ 取最小允许值时 $L$ 最大。

$\hat{\theta}_{MLE} = \max\{X_1, \ldots, X_n\}$

> **方法论总结**：均匀分布的 MLE 不是通过"求导=0"得到的，而是通过"边界分析"——似然函数关于参数单调时，最大值在边界处取到。这是 MLE 中最常见的"非标准"情形。

---

## 综合题串讲与方法论

### 一、跨知识点综合

#### 综合题1：极限+积分+级数

**【综合题1】** 设 $f(x) = \int_0^x e^{-t^2} dt$，求 $\lim_{n \to \infty} \int_0^1 n x^n f(x) dx$。

**解**：这是一个经典难题，需要结合分部积分和极限。

设 $I_n = \int_0^1 n x^n f(x) dx$

分部积分：$u = f(x), dv = n x^n dx$，则 $v = x^{n+1}$，$du = e^{-x^2} dx$

$I_n = f(x) x^{n+1}\Big|_0^1 - \int_0^1 x^{n+1} e^{-x^2} dx = f(1) - \int_0^1 x^{n+1} e^{-x^2} dx$

当 $n \to \infty$ 时，$\int_0^1 x^{n+1} e^{-x^2} dx \leq \int_0^1 x^{n+1} dx = \frac{1}{n+2} \to 0$

故 $\lim_{n \to \infty} I_n = f(1) = \int_0^1 e^{-t^2} dt$

> **方法论**：含 $nx^n$ 因子的积分 → 分部积分，利用 $x^{n+1}$ 在端点 1 处为 1、在端点 0 处为 0 的性质。

#### 综合题2：线性代数+二次型+概率

**【综合题2】** 设随机向量 $(X,Y)$ 的协方差矩阵为 $A = \begin{pmatrix} 4 & 2 \\ 2 & 9 \end{pmatrix}$，求 $A$ 的特征值、特征向量，并解释其概率意义。

**解**：$|A - \lambda I| = (4-\lambda)(9-\lambda) - 4 = \lambda^2 - 13\lambda + 32 = 0$

$\lambda_1 = \frac{13 + \sqrt{57}}{2}, \quad \lambda_2 = \frac{13 - \sqrt{57}}{2}$

$D(X) + D(Y) = \text{tr}(A) = 13$

特征值 $\lambda_1, \lambda_2$ 就是 $(X,Y)$ 在主成分方向上的方差。$\lambda_1$ 对应的方向是数据"展开最大"的方向——这就是**主成分分析（PCA）**的数学原理！

> **方法论**：协方差矩阵是对称正定矩阵，其特征值就是各主成分方向的方差，特征向量就是主成分方向。这体现了线性代数与概率论的深层联系。

### 二、做题方法论总结

#### 方法论一：选择题的"30秒判断法"

```
Step 1: 读题 → 识别题型（极限？积分？矩阵？）
Step 2: 看选项 → 寻找"特征差异"（哪个选项与众不同？）
Step 3: 选方法 → 特殊值 > 排除 > 量级估计 > 直接计算
Step 4: 验证 → 用另一方法确认（10秒）
```

#### 方法论二：大题的"结构化解题法"

```
Step 1: 翻译（2分钟）
  - 将中文条件翻译为数学表达式
  - 标记所有已知量和未知量

Step 2: 定位（1分钟）
  - 这道题属于哪个知识模块？
  - 考察哪个核心方法？

Step 3: 执行（10分钟）
  - 按模块标准方法执行
  - 每一步都写清楚

Step 4: 验证（2分钟）
  - 特殊值检验
  - 量级检查
  - 单位/量纲检查
```

#### 方法论三：考研数学一的"得分效率表"

| 知识模块 | 分值占比 | 得分效率 | 复习优先级 |
|---------|---------|---------|-----------|
| 高数（极限、导数、积分） | 40% | ★★★★★ | 第一梯队 |
| 线代（行列式、矩阵、特征值、二次型） | 25% | ★★★★☆ | 第一梯队 |
| 概率论（随机变量、分布、估计） | 15% | ★★★★☆ | 第一梯队 |
| 级数（幂级数、傅里叶级数） | 10% | ★★★☆☆ | 第二梯队 |
| 多元微积分（偏导、重积分、曲面积分） | 8% | ★★★☆☆ | 第二梯队 |
| 常微分方程 | 2% | ★★★★★ | 第一梯队 |

> **备考策略**：先攻第一梯队（覆盖80%+的分数），再攻第二梯队。微分方程虽然分值小但套路固定，性价比极高。
