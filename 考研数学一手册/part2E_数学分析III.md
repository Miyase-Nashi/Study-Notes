## 模块E：数学分析 III —— 级数·多元微积分

> **参考教材**：陈天权《数学分析讲义》第二册 第5-8章及第三册
> **考研占比**：约20-25分
> **核心能力**：级数收敛判别、幂级数展开、多元函数微分学

### E1 常数项级数

#### E1.1 级数收敛的基本概念

**定义**：级数 $\sum_{n=1}^\infty a_n$ 的部分和 $S_n = \sum_{k=1}^n a_k$。若 $\lim_{n \to \infty} S_n = S$ 存在，则级数**收敛**于 $S$。

**收敛的必要条件**：$\lim_{n \to \infty} a_n = 0$（反之不成立！$\sum \frac{1}{n}$ 发散但通项趋于0。）

**基本性质**：
- $\sum ka_n$ 与 $\sum a_n$ 同敛散（$k \neq 0$）
- $\sum (a_n + b_n)$ 收敛 $\Leftarrow$ $\sum a_n$ 和 $\sum b_n$ 都收敛
- 改变有限项不影响敛散性
- 收敛级数加括号后仍收敛（反之不一定成立）

> **数学思维注解**：级数的本质是"无穷求和"。有限加法的性质（交换律、结合律）在无穷情况下不一定成立——条件收敛的级数可以重排使其收敛到任意值（Riemann重排定理）。这是"有限到无穷"的质变。

> **电子信息应用**：级数是数字信号处理的数学基础。FIR/IIR滤波器的频率响应可以用级数表示，滤波器设计本质上就是级数的截断和优化。

#### E1.2 正项级数收敛判别法

**判别法选择优先级**（140+的核心判断力）：

| 优先级 | 判别法 | 适用场景 |
|--------|--------|---------|
| 第一 | 通项趋于0？ | $\lim a_n \neq 0$ ⇒ 直接判发散 |
| 第二 | 与p-级数比较 | $a_n \sim \frac{C}{n^p}$ 的形式 |
| 第三 | 比值判别法（D'Alembert） | 含 $n!$, $a^n$ 的项 |
| 第四 | 根值判别法（Cauchy） | 含 $a_n^n$ 的项 |
| 第五 | 积分判别法 | $a_n = f(n)$，$f$ 单调递减 |

**1. 比较判别法（极限形式）**：
若 $\lim_{n \to \infty} \frac{a_n}{b_n} = l$：
- $0 < l < +\infty$：$\sum a_n$ 与 $\sum b_n$ 同敛散
- $l = 0$：$\sum b_n$ 收敛 ⇒ $\sum a_n$ 收敛
- $l = +\infty$：$\sum b_n$ 发散 ⇒ $\sum a_n$ 发散

**常用比较基准**（$p$-级数）：$\sum \frac{1}{n^p}$ 收敛 $\Leftrightarrow p > 1$

**2. 比值判别法（D'Alembert）**：
$$\lim_{n \to \infty} \frac{a_{n+1}}{a_n} = \rho \begin{cases} < 1 & \Rightarrow \text{收敛} \\ > 1 & \Rightarrow \text{发散} \\ = 1 & \Rightarrow \text{无法判断} \end{cases}$$

**3. 根值判别法（Cauchy）**：
$$\lim_{n \to \infty} \sqrt[n]{a_n} = \rho \begin{cases} < 1 & \Rightarrow \text{收敛} \\ > 1 & \Rightarrow \text{发散} \\ = 1 & \Rightarrow \text{无法判断} \end{cases}$$

**4. 积分判别法**：
$a_n = f(n)$，$f$ 在 $[1,+\infty)$ 上连续、非负、单调递减，则 $\sum a_n$ 与 $\int_1^{+\infty} f(x) dx$ 同敛散。

**【例题14】** 判断 $\sum_{n=1}^\infty \frac{n!}{n^n}$ 的敛散性。

**解**：用比值判别法：

$$\frac{a_{n+1}}{a_n} = \frac{(n+1)!}{(n+1)^{n+1}} \cdot \frac{n^n}{n!} = \frac{(n+1) \cdot n^n}{(n+1)^{n+1}} = \frac{n^n}{(n+1)^n} = \left(\frac{n}{n+1}\right)^n = \frac{1}{(1+\frac{1}{n})^n}$$

$$\lim_{n \to \infty} \frac{a_{n+1}}{a_n} = \frac{1}{e} < 1$$

故级数收敛。

#### E1.3 交错级数与任意项级数

**交错级数判别法（Leibniz）**：$\sum (-1)^{n-1} a_n$（$a_n > 0$），若 $a_n$ 单调递减趋于0，则级数收敛。

**绝对收敛与条件收敛**：
- $\sum |a_n|$ 收敛 ⇒ $\sum a_n$ **绝对收敛**
- $\sum a_n$ 收敛但 $\sum |a_n|$ 发散 ⇒ $\sum a_n$ **条件收敛**

**性质对比**：

| 性质 | 绝对收敛 | 条件收敛 |
|------|---------|---------|
| 任意重排 | 仍收敛于同一和 | 可能收敛到不同值 |
| Cauchy乘积 | 收敛 | 不一定收敛 |

> **考研注解**：判断级数收敛性的考研套路——①先看通项是否趋于0→②正项级数用比较/比值/根值→③交错级数用Leibniz→④一般级数先看绝对收敛→⑤条件收敛需要证明原级数收敛但加绝对值发散。

---

### E2 幂级数

#### E2.1 收敛半径与收敛域

**定义**：$\sum_{n=0}^\infty a_n (x - x_0)^n$ 的收敛半径 $R$ 由以下公式确定：

$$R = \frac{1}{\limsup_{n \to \infty} \sqrt[n]{|a_n|}} = \lim_{n \to \infty} \left|\frac{a_n}{a_{n+1}}\right| \text{（若极限存在）}$$

**收敛域**：在 $(-R, R)$ 内绝对收敛，在 $[-R, R]$ 外发散，端点 $x = \pm R$ 需单独判断。

**幂级数的性质**：
- **连续性**：和函数 $S(x)$ 在收敛区间内连续
- **逐项积分**：$S(x) = \sum a_n x^n \Rightarrow \int_0^x S(t) dt = \sum \frac{a_n}{n+1} x^{n+1}$（收敛半径不变）
- **逐项求导**：$S'(x) = \sum n a_n x^{n-1}$（收敛半径不变）

> **考研注解**：幂级数的考法——①求收敛半径和收敛域（常考端点讨论）②利用逐项求导/积分求和函数 ③将函数展开为幂级数。

#### E2.2 函数的幂级数展开

**展开方法**：

1. **直接法**：求 $f^{(n)}(x_0)$，代入泰勒公式
2. **间接法**（考研主力）：利用已知展开式 + 逐项求导/积分/四则运算

**常用展开式（必须熟记）**：

| 函数 | 展开式 | 收敛域 |
|------|--------|--------|
| $e^x$ | $\sum_{n=0}^\infty \frac{x^n}{n!}$ | $(-\infty, +\infty)$ |
| $\sin x$ | $\sum_{n=0}^\infty \frac{(-1)^n x^{2n+1}}{(2n+1)!}$ | $(-\infty, +\infty)$ |
| $\cos x$ | $\sum_{n=0}^\infty \frac{(-1)^n x^{2n}}{(2n)!}$ | $(-\infty, +\infty)$ |
| $\ln(1+x)$ | $\sum_{n=1}^\infty \frac{(-1)^{n-1} x^n}{n}$ | $(-1, 1]$ |
| $(1+x)^a$ | $\sum_{n=0}^\infty \binom{a}{n} x^n$ | $|x| < 1$ |
| $\frac{1}{1-x}$ | $\sum_{n=0}^\infty x^n$ | $|x| < 1$ |
| $\frac{1}{1+x}$ | $\sum_{n=0}^\infty (-1)^n x^n$ | $|x| < 1$ |
| $\arctan x$ | $\sum_{n=0}^\infty \frac{(-1)^n x^{2n+1}}{2n+1}$ | $|x| \leq 1$ |

**【例题15】** 求 $\sum_{n=1}^\infty \frac{x^n}{n}$ 的和函数。

**解**：收敛半径 $R = \lim \frac{a_n}{a_{n+1}} = \lim \frac{n+1}{n} = 1$。

设 $S(x) = \sum_{n=1}^\infty \frac{x^n}{n}$，则 $S'(x) = \sum_{n=1}^\infty x^{n-1} = \frac{1}{1-x}$（$|x| < 1$）

$S(x) = S(x) - S(0) = \int_0^x S'(t) dt = \int_0^x \frac{1}{1-t} dt = -\ln(1-x)$

在端点 $x = -1$：$\sum \frac{(-1)^n}{n}$ 收敛（Leibniz判别法）。

在端点 $x = 1$：$\sum \frac{1}{n}$ 发散。

故 $S(x) = -\ln(1-x)$，收敛域为 $[-1, 1)$。

> **考研注解**：求和函数的万能路线——**先求导后积分**或**先积分后求导**。关键是看级数通项的形式：含 $\frac{1}{n}$ 就先求导消去分母，含 $n$ 就先积分消去分子。

#### E2.3 傅里叶级数

**傅里叶级数展开**：周期为 $2\pi$ 的函数 $f(x)$：

$$f(x) \sim \frac{a_0}{2} + \sum_{n=1}^\infty (a_n \cos nx + b_n \sin nx)$$

其中：
$$a_n = \frac{1}{\pi}\int_{-\pi}^{\pi} f(x)\cos nx dx, \quad b_n = \frac{1}{\pi}\int_{-\pi}^{\pi} f(x)\sin nx dx$$

**Dirichlet收敛条件**：若 $f$ 在 $[-\pi, \pi]$ 上分段连续且分段单调，则傅里叶级数收敛于：
- 连续点 $x$：收敛于 $f(x)$
- 间断点 $x$：收敛于 $\frac{f(x^-) + f(x^+)}{2}$

**奇偶延拓**：
- 奇延拓 → 只有正弦项（$a_n = 0$）
- 偶延拓 → 只有余弦项（$b_n = 0$）

**Parseval等式**：$\frac{a_0^2}{2} + \sum_{n=1}^\infty (a_n^2 + b_n^2) = \frac{1}{\pi}\int_{-\pi}^{\pi} f^2(x) dx$

> **数学思维注解**：傅里叶级数的深刻意义——任何"合理"的周期函数都可以分解为正弦和余弦函数的叠加。这是一种"基变换"：从标准基 $\{1, x, x^2, \ldots\}$ 换到正交基 $\{1, \cos x, \sin x, \cos 2x, \sin 2x, \ldots\}$。在新的基下，复杂函数的结构变得清晰。

> **电子信息应用**：傅里叶级数是信号与系统课程的核心。音频信号的频谱分析、图像的频率域处理、通信系统的调制解调——全都建立在傅里叶分析的基础上。理解傅里叶级数，就理解了"时域-频域"这对概念。

---

### E3 多元函数微分学

#### E3.1 偏导数与全微分

**偏导数**：$f_x(x_0, y_0) = \lim_{h \to 0} \frac{f(x_0 + h, y_0) - f(x_0, y_0)}{h}$

**全微分**：$dz = \frac{\partial z}{\partial x} dx + \frac{\partial z}{\partial y} dy$

**可微的判定**：
- **必要条件**：可微 $\Rightarrow$ 偏导数存在
- **充分条件**：偏导数连续 $\Rightarrow$ 可微
- **注意**：偏导数存在 $\nRightarrow$ 可微！反例：$f(x,y) = \begin{cases} \frac{xy}{x^2+y^2} & (x,y) \neq (0,0) \\ 0 & (x,y) = (0,0) \end{cases}$

#### E3.2 复合函数的偏导数（链式法则）

**链式法则**（考研重点，必须熟练）：

| 复合结构 | 公式 |
|---------|------|
| $z = f(u,v)$, $u = u(x,y)$, $v = v(x,y)$ | $\frac{\partial z}{\partial x} = \frac{\partial z}{\partial u}\frac{\partial u}{\partial x} + \frac{\partial z}{\partial v}\frac{\partial v}{\partial x}$ |
| $z = f(u)$, $u = u(x,y)$ | $\frac{\partial z}{\partial x} = f'(u)\frac{\partial u}{\partial x}$ |
| $z = f(x, u)$, $u = u(x,y)$ | $\frac{\partial z}{\partial x} = \frac{\partial f}{\partial x} + \frac{\partial f}{\partial u}\frac{\partial u}{\partial x}$ |

> **考研注解**：第三个公式中，$\frac{\partial f}{\partial x}$ 和 $\frac{\partial z}{\partial x}$ 不同！前者是对第一个"显式变量" $x$ 求偏导（$u$ 视为常数），后者是复合函数对 $x$ 的全偏导。为避免混淆，建议写成 $f_1'$ 表示对第一个变量求偏导。

#### E3.3 隐函数的偏导数

**隐函数存在定理**：$F(x,y) = 0$ 确定隐函数 $y = y(x)$，则：

$$\frac{dy}{dx} = -\frac{F_x}{F_y}$$

**多元隐函数**：$F(x,y,z) = 0$ 确定隐函数 $z = z(x,y)$，则：

$$\frac{\partial z}{\partial x} = -\frac{F_x}{F_z}, \quad \frac{\partial z}{\partial y} = -\frac{F_y}{F_z}$$

#### E3.4 多元函数的极值

**无条件极值**：

**必要条件**：$f_x = 0$ 且 $f_y = 0$（驻点）

**充分条件**（二阶判别法）：设 $(x_0, y_0)$ 为驻点，令

$A = f_{xx}(x_0, y_0), \quad B = f_{xy}(x_0, y_0), \quad C = f_{yy}(x_0, y_0)$

$$\Delta = AC - B^2 \begin{cases} > 0, A > 0 & \Rightarrow \text{极小值} \\ > 0, A < 0 & \Rightarrow \text{极大值} \\ < 0 & \Rightarrow \text{鞍点（不是极值）} \\ = 0 & \Rightarrow \text{无法判断} \end{cases}$$

**条件极值（Lagrange乘数法）**：

求 $f(x,y,z)$ 在约束条件 $g(x,y,z) = 0$ 下的极值：

构造 $L(x,y,z,\lambda) = f(x,y,z) + \lambda g(x,y,z)$

解方程组：
$$\begin{cases} L_x = f_x + \lambda g_x = 0 \\ L_y = f_y + \lambda g_y = 0 \\ L_z = f_z + \lambda g_z = 0 \\ g(x,y,z) = 0 \end{cases}$$

**多个约束条件**：$L = f + \lambda_1 g_1 + \lambda_2 g_2 + \cdots$

> **考研注解**：Lagrange乘数法的考法——①一个约束条件的条件极值（最常见）②多个约束条件 ③结合实际背景（如求最短距离、最大体积）。解题关键是"列出方程组"和"判断极值类型"。

> **电子信息应用**：条件极值在通信系统优化中无处不在。在给定功率约束下最大化信道容量，在给定带宽约束下最小化误码率——都是条件极值问题。

#### E3.5 方向导数与梯度

**方向导数**：
$$\frac{\partial f}{\partial l} = \lim_{t \to 0^+} \frac{f(x_0 + tl_1, y_0 + tl_2) - f(x_0, y_0)}{t}$$

其中 $\boldsymbol{l} = (l_1, l_2)$ 是单位方向向量。

**梯度**：
$$\text{grad}\, f = \nabla f = \left(\frac{\partial f}{\partial x}, \frac{\partial f}{\partial y}\right)$$

**关键关系**：
$$\frac{\partial f}{\partial l} = \nabla f \cdot \boldsymbol{l} = |\nabla f| \cos\theta$$

其中 $\theta$ 是梯度方向与方向 $\boldsymbol{l}$ 的夹角。

- 梯度方向：方向导数最大的方向（函数增长最快的方向）
- 梯度的模：最大的方向导数值

> **数学思维注解**：梯度是"变化率"概念从一维到多维的推广。一维时，导数 $f'(x)$ 就告诉我们函数在哪边增长最快（正方向）和增长多快（导数值）。多维时，梯度告诉我们在哪个方向增长最快以及增长率。

> **电子信息应用**：梯度下降法是机器学习训练算法的基础。神经网络的反向传播算法就是计算损失函数关于每个参数的梯度，然后沿梯度的反方向更新参数。理解了方向导数和梯度，就理解了整个深度学习的优化框架。

**【例题16】** 求函数 $f(x,y) = x^3 + y^3 - 3xy$ 的极值。

**解**：解方程组 $f_x = 3x^2 - 3y = 0$，$f_y = 3y^2 - 3x = 0$。

由第一式 $y = x^2$，代入第二式 $x^4 - x = 0$，即 $x(x^3 - 1) = 0$。

驻点：$(0, 0)$ 和 $(1, 1)$。

计算二阶偏导：$f_{xx} = 6x, f_{xy} = -3, f_{yy} = 6y$

在 $(0,0)$：$A = 0, B = -3, C = 0$，$\Delta = 0 - 9 = -9 < 0$，**鞍点**。

在 $(1,1)$：$A = 6, B = -3, C = 6$，$\Delta = 36 - 9 = 27 > 0$ 且 $A = 6 > 0$，**极小值**，$f(1,1) = -1$。

---

### E4 多元函数积分学要点补充

#### E4.1 梯度、散度、旋度

**梯度**：$\text{grad}\, f = \nabla f = \left(f_x, f_y, f_z\right)$（标量场 → 矢量场）

**散度**：$\text{div}\, \boldsymbol{F} = \nabla \cdot \boldsymbol{F} = F_x + F_y + F_z$（矢量场 → 标量场）

**旋度**：$\text{curl}\, \boldsymbol{F} = \nabla \times \boldsymbol{F} = \begin{vmatrix} \boldsymbol{i} & \boldsymbol{j} & \boldsymbol{k} \\ \partial_x & \partial_y & \partial_z \\ P & Q & R \end{vmatrix}$

**三大积分公式的关系**：
$$\oint_{\partial \Omega} \boldsymbol{F} \cdot d\boldsymbol{S} = \iiint_\Omega (\nabla \cdot \boldsymbol{F}) dV \quad \text{（Gauss公式/散度定理）}$$

$$\oint_{\partial S} \boldsymbol{F} \cdot d\boldsymbol{l} = \iint_S (\nabla \times \boldsymbol{F}) \cdot d\boldsymbol{S} \quad \text{（Stokes公式/旋度定理）}$$

> **电子信息应用**：Maxwell方程组的四个方程——高斯定律、高斯磁定律、法拉第定律、安培定律——恰好就是散度定理和旋度定理的物理表达。这就是为什么数学分析是电子工程的必修课！

#### E4.2 场论三大公式的统一视角

$$\int_{\text{边界}} (\text{什么}) = \int_{\text{内部}} (\text{它的导数})$$

| 维度 | 定理 | "导数" | 边界→内部 |
|------|------|--------|----------|
| 1维 | Newton-Leibniz | $f'$ | 端点值→导数的积分 |
| 2维 | Green | 旋度 $\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}$ | 边界曲线积分→内部面积分 |
| 2维→3维 | Gauss | 散度 $\nabla \cdot \boldsymbol{F}$ | 封闭曲面积分→内部体积积分 |
| 3维 | Stokes | 旋度 $\nabla \times \boldsymbol{F}$ | 边界曲线积分→曲面积分 |

> **数学思维注解**：这个统一视角展现了数学的深层结构——微积分基本定理不是一条孤立的定理，而是一个贯穿所有维度的普遍原理。140+的考生应该能看到这种"结构之美"。
