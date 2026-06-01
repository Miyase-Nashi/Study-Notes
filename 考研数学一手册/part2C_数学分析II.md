## 模块C：数学分析 II —— 积分学

> **参考教材**：陈天权《数学分析讲义》第二册 第1-4章
> **考研占比**：约25-30分
> **核心能力**：不定积分·定积分·反常积分·重积分·曲线曲面积分

### C1 不定积分

#### C1.1 基本积分公式表

| 积分 | 结果 |
|------|------|
| $\int x^a dx$ | $\frac{x^{a+1}}{a+1} + C$ ($a \neq -1$) |
| $\int \frac{1}{x} dx$ | $\ln|x| + C$ |
| $\int e^x dx$ | $e^x + C$ |
| $\int a^x dx$ | $\frac{a^x}{\ln a} + C$ |
| $\int \sin x dx$ | $-\cos x + C$ |
| $\int \cos x dx$ | $\sin x + C$ |
| $\int \sec^2 x dx$ | $\tan x + C$ |
| $\int \csc^2 x dx$ | $-\cot x + C$ |
| $\int \sec x \tan x dx$ | $\sec x + C$ |
| $\int \frac{1}{\sqrt{1-x^2}} dx$ | $\arcsin x + C$ |
| $\int \frac{1}{1+x^2} dx$ | $\arctan x + C$ |
| $\int \frac{1}{\sqrt{x^2 \pm a^2}} dx$ | $\ln|x + \sqrt{x^2 \pm a^2}| + C$ |

#### C1.2 四大积分方法

**方法一：换元积分法**

| 被积函数形式 | 换元 |
|-------------|------|
| $\sqrt{a^2 - x^2}$ | $x = a\sin t$ 或 $x = a\cos t$ |
| $\sqrt{x^2 + a^2}$ | $x = a\tan t$ |
| $\sqrt{x^2 - a^2}$ | $x = a\sec t$ |
| $\sqrt{ax+b}$（$n$ 次根） | $t = \sqrt[n]{ax+b}$ |
| $R(x, \sqrt{ax^2+bx+c})$ | 欧拉代换或三角代换 |
| 有理函数 $R(x)$ | 万能代换 $t = \tan\frac{x}{2}$（三角函数有理式）|

**方法二：分部积分法**

$\int u dv = uv - \int v du$ —— 核心：选好 $u$ 和 $dv$

**$u$ 选择优先级（LIATE法则）**：
- **L**ogarithmic（$\ln x$）→ 优先当 $u$
- **I**nverse trig（$\arcsin x$ 等）→ 次优先
- **A**lgebraic（$x^n$）→ 适中选择
- **T**rigonometric（$\sin x, \cos x$）→ 谨慎选 $u$
- **E**xponential（$e^x$）→ 最后选 $u$

> **考研实战**：被积函数是 $e^{ax} \cdot \sin(bx)$ 或 $e^{ax} \cdot \cos(bx)$ 时，用分部积分两次，出现循环，移项得结果。

**方法三：有理函数积分——部分分式分解**

$$\frac{P(x)}{Q(x)} \text{ 为真分式时：}$$

| $Q(x)$ 的因式 | 分解形式 |
|--------------|---------|
| $(x-a)^k$ | $\frac{A_1}{x-a} + \frac{A_2}{(x-a)^2} + \cdots + \frac{A_k}{(x-a)^k}$ |
| $(x^2+px+q)^k$（$p^2-4q < 0$） | $\frac{B_1 x + C_1}{x^2+px+q} + \cdots + \frac{B_k x + C_k}{(x^2+px+q)^k}$ |

**方法四：三角函数有理式的积分**

万能代换：$t = \tan\frac{x}{2}$，则 $\sin x = \frac{2t}{1+t^2}$，$\cos x = \frac{1-t^2}{1+t^2}$，$dx = \frac{2}{1+t^2}dt$

> **考研注解**：万能代换不"万能"——考研中通常有特殊技巧更快。遇到 $\int \sin^m x \cos^n x dx$：
> - $m$ 或 $n$ 为奇数 → 用 $\sin^2 x + \cos^2 x = 1$ 化简
> - $m,n$ 均为偶数 → 用倍角公式降次

**【例题8】** 求 $\int e^x \sin x dx$。

**解**：分部积分：

令 $I = \int e^x \sin x dx$，取 $u = \sin x, dv = e^x dx$：

$I = e^x \sin x - \int e^x \cos x dx$

对 $\int e^x \cos x dx$ 分部积分，取 $u = \cos x, dv = e^x dx$：

$\int e^x \cos x dx = e^x \cos x + \int e^x \sin x dx = e^x \cos x + I$

故 $I = e^x \sin x - (e^x \cos x + I) = e^x(\sin x - \cos x) - I$

$2I = e^x(\sin x - \cos x)$，$I = \frac{e^x}{2}(\sin x - \cos x) + C$

---

### C2 定积分

#### C2.1 定积分的定义与性质

**定义（Riemann积分）**：
$$\int_a^b f(x) dx = \lim_{\lambda \to 0} \sum_{i=1}^{n} f(\xi_i) \Delta x_i$$

**七大性质**：

1. 线性：$\int_a^b [\alpha f(x) + \beta g(x)] dx = \alpha \int_a^b f(x) dx + \beta \int_a^b g(x) dx$
2. 区间可加：$\int_a^b = \int_a^c + \int_c^b$
3. 保序性：若 $f(x) \leq g(x)$，则 $\int_a^b f \leq \int_a^b g$
4. 绝对可积：若 $f$ 可积，则 $|f|$ 可积，且 $|\int_a^b f| \leq \int_a^b |f|$
5. 积分中值定理：$\exists \xi \in [a,b]$ 使 $\int_a^b f(x) dx = f(\xi)(b-a)$
6. 推广中值定理：若 $f,g$ 在 $[a,b]$ 上连续，$g$ 不变号，则 $\exists \xi \in [a,b]$ 使 $\int_a^b fg = f(\xi) \int_a^b g$
7. 变上限积分：$\Phi(x) = \int_a^x f(t) dt$ 是 $f$ 的一个原函数（若 $f$ 连续）

> **数学思维注解**：积分中值定理是"平均值"思想的体现。$\frac{1}{b-a} \int_a^b f(x) dx$ 就是 $f$ 在 $[a,b]$ 上的平均值。信号中的"直流分量"就是这个概念的翻版。

> **电子信息应用**：信号的均方值 $\frac{1}{T} \int_0^T s^2(t) dt$ 就是信号功率（若 $s(t)$ 表示电压/电流）。

#### C2.2 变上限积分与牛顿-莱布尼茨公式

**牛顿-莱布尼茨公式**：
$$\int_a^b f(x) dx = F(b) - F(a)$$
其中 $F$ 是 $f$ 的任意一个原函数。

**变上限积分函数** $\Phi(x) = \int_a^x f(t) dt$ 的性质：
- $\Phi'(x) = f(x)$（若 $f$ 连续）
- $\Phi(a) = 0$

**含参变量积分的导数**（考研重点）：

| 形式 | 导数公式 |
|------|---------|
| $\frac{d}{dx} \int_a^x f(t) dt$ | $f(x)$ |
| $\frac{d}{dx} \int_x^a f(t) dt$ | $-f(x)$ |
| $\frac{d}{dx} \int_a^{g(x)} f(t) dt$ | $f(g(x)) \cdot g'(x)$ |
| $\frac{d}{dx} \int_{h(x)}^{g(x)} f(t) dt$ | $f(g(x)) g'(x) - f(h(x)) h'(x)$ |
| $\frac{d}{dx} \int_a^x f(x,t) dt$ | $\int_a^x \frac{\partial f}{\partial x}(x,t) dt + f(x,x)$ |

> **考研注解**：最后一条（被积函数也含 $x$）是140+必会的高端技巧，常出现在综合题中。

#### C2.3 定积分的计算技巧

**对称性**（最重要！）：

| 对称性 | 结论 |
|--------|------|
| $f$ 为奇函数 | $\int_{-a}^a f(x) dx = 0$ |
| $f$ 为偶函数 | $\int_{-a}^a f(x) dx = 2\int_0^a f(x) dx$ |
| 周期函数 $f(x+T) = f(x)$ | $\int_a^{a+T} f(x) dx$ 与 $a$ 无关 |

**区间再现公式**（考研高端技巧）：
$$\int_a^b f(x) dx = \int_a^b f(a+b-x) dx$$

**常用定积分值**（熟记，提速神器）：

| 积分 | 值 |
|------|-----|
| $\int_0^{\pi/2} \sin^n x dx = \int_0^{\pi/2} \cos^n x dx$ | $I_n = \frac{n-1}{n} I_{n-2}$，$I_0 = \frac{\pi}{2}$，$I_1 = 1$ |
| $\int_0^\pi x f(\sin x) dx$ | $\frac{\pi}{2} \int_0^\pi f(\sin x) dx$ |
| $\int_0^{\pi/2} \frac{\sin^n x}{\sin^n x + \cos^n x} dx$ | $\frac{\pi}{4}$ |
| $\int_0^{2\pi} \sin mx \cos nx dx$ | $0$ |
| $\int_0^{2\pi} \sin mx \sin nx dx$ | $\pi \delta_{mn}$ |
| $\int_0^{2\pi} \cos mx \cos nx dx$ | $\pi \delta_{mn}$ |

**Wallis公式**（华莱士公式）：
$$\int_0^{\pi/2} \sin^n x dx = \int_0^{\pi/2} \cos^n x dx = \begin{cases} \frac{(n-1)!!}{n!!} \cdot \frac{\pi}{2} & n \text{ 为偶数} \\ \frac{(n-1)!!}{n!!} & n \text{ 为奇数} \end{cases}$$

**【例题9】** 求 $\int_0^\pi \frac{x \sin x}{1 + \cos^2 x} dx$。

**解**：用区间再现公式，令 $t = \pi - x$：

$\int_0^\pi \frac{x \sin x}{1 + \cos^2 x} dx = \int_0^\pi \frac{(\pi - t) \sin t}{1 + \cos^2 t} dt = \pi \int_0^\pi \frac{\sin t}{1+\cos^2 t} dt - \int_0^\pi \frac{t \sin t}{1+\cos^2 t} dt$

记原式为 $I$，则 $I = \pi \int_0^\pi \frac{\sin x}{1+\cos^2 x} dx - I$

$2I = \pi \int_0^\pi \frac{\sin x}{1+\cos^2 x} dx$

计算 $\int_0^\pi \frac{\sin x}{1+\cos^2 x} dx$，令 $u = \cos x$，$du = -\sin x dx$：

当 $x = 0$, $u = 1$；当 $x = \pi$, $u = -1$：

$\int_0^\pi \frac{\sin x}{1+\cos^2 x} dx = \int_1^{-1} \frac{-du}{1+u^2} = \int_{-1}^1 \frac{du}{1+u^2} = \arctan u \big|_{-1}^1 = \frac{\pi}{4} - (-\frac{\pi}{4}) = \frac{\pi}{2}$

故 $2I = \pi \cdot \frac{\pi}{2} = \frac{\pi^2}{2}$，$I = \frac{\pi^2}{4}$。

> **考研注解**：区间再现 + 奇偶分解是定积分的两大高端技巧。看到 $[0,\pi]$ 或 $[0,a]$ 上的定积分，立刻想到区间再现 $x \to a-x$。

---

### C3 反常积分

#### C3.1 两类反常积分

**第一类（无穷区间）**：$\int_a^{+\infty} f(x) dx = \lim_{b \to +\infty} \int_a^b f(x) dx$

**第二类（无界函数）**：$\int_a^b f(x) dx$，$f$ 在 $[a,b]$ 上某点无界

**收敛判别法**（考研核心）：

**比较判别法**：若 $0 \leq f(x) \leq g(x)$，则 $\int g$ 收敛 $\Rightarrow \int f$ 收敛；$\int f$ 发散 $\Rightarrow \int g$ 发散。

**极限形式**：$f(x) \sim \frac{C}{x^p}$（$x \to +\infty$）：
- $p > 1$ ⇒ 收敛
- $p \leq 1$ ⇒ 发散

**常用p-积分**：
- $\int_1^{+\infty} \frac{1}{x^p} dx$ 收敛 $\Leftrightarrow p > 1$
- $\int_0^1 \frac{1}{x^p} dx$ 收敛 $\Leftrightarrow p < 1$

> **考研注解**：反常积分的考法——①判断敛散性（选择题）②计算反常积分的值（大题）。对于①，用比较判别法的极限形式最快捷。

**【例题10】** 判断 $\int_0^{+\infty} \frac{\sin x}{x^p} dx$ 的敛散性。

**解**：拆为 $\int_0^1 + \int_1^{+\infty}$ 分别讨论。

- $\int_1^{+\infty} \frac{\sin x}{x^p} dx$：用Dirichlet判别法（或Abel判别法）。若 $p > 0$，$\frac{1}{x^p}$ 单调趋于0，$\int_1^A \sin x dx$ 有界，故收敛。若 $p \leq 0$，发散。

- $\int_0^1 \frac{\sin x}{x^p} dx$：$\sin x \sim x$（$x \to 0$），所以被积函数 $\sim \frac{x}{x^p} = x^{1-p}$。积分收敛 $\Leftrightarrow 1-p < 1 \Leftrightarrow p > 0$。

综上，$p > 0$ 时两部分都收敛；当 $0 < p \leq 1$ 时条件收敛，当 $p > 1$ 时绝对收敛。

---

### C4 重积分

#### C4.1 二重积分

**定义**：$\iint_D f(x,y) d\sigma = \lim_{\lambda \to 0} \sum f(\xi_i, \eta_i) \Delta \sigma_i$

**计算**：化为累次积分

- **直角坐标**：$\iint_D f(x,y) dA = \int_a^b \int_{y_1(x)}^{y_2(x)} f(x,y) dy dx$
- **极坐标**：$x = r\cos\theta, y = r\sin\theta$，$dA = r dr d\theta$

**何时用极坐标**：
- 积分区域是圆、圆环、扇形
- 被积函数含 $x^2 + y^2$、$\frac{y}{x}$ 等

**二重积分的换元法**：
$$\iint_D f(x,y) dxdy = \iint_{D'} f(x(u,v), y(u,v)) \cdot |J| dudv$$
其中 $J = \frac{\partial(x,y)}{\partial(u,v)}$ 是 Jacobi 行列式。

#### C4.2 三重积分

**计算法**：

| 方法 | 适用场景 |
|------|---------|
| 直角坐标 | 长方体或一般区域 |
| 柱坐标 | 含 $x^2+y^2$，区域为柱形 |
| 球坐标 | 含 $x^2+y^2+z^2$，区域为球形 |

**柱坐标**：$x = r\cos\theta, y = r\sin\theta, z = z$，$dV = r dr d\theta dz$

**球坐标**：$x = \rho\sin\phi\cos\theta, y = \rho\sin\phi\sin\theta, z = \rho\cos\phi$，$dV = \rho^2 \sin\phi \, d\rho d\phi d\theta$

#### C4.3 重积分的应用

**几何应用**：
- 面积：$S = \iint_D 1 dA$
- 体积：$V = \iiint_\Omega 1 dV$
- 曲面面积：$S = \iint_D \sqrt{1 + z_x^2 + z_y^2} dA$

**物理应用**：
- 质心：$(\bar{x}, \bar{y}) = (\frac{\iint x \rho dA}{\iint \rho dA}, \frac{\iint y \rho dA}{\iint \rho dA})$
- 转动惯量：$I_x = \iint y^2 \rho dA$

> **电子信息应用**：图像处理中的二维卷积运算，本质就是二重积分。数字图像滤波器（高斯模糊等）的计算基础就是重积分。

---

### C5 曲线积分与曲面积分

#### C5.1 第一型曲线积分（对弧长的积分）

$$\int_L f(x,y) ds = \lim_{\lambda \to 0} \sum f(\xi_i, \eta_i) \Delta s_i$$

**计算方法**：参数化 $L: x = x(t), y = y(t), \alpha \leq t \leq \beta$

$$\int_L f(x,y) ds = \int_\alpha^\beta f(x(t), y(t)) \sqrt{[x'(t)]^2 + [y'(t)]^2} dt$$

> **注意**：第一型曲线积分中，$ds > 0$，因此积分上限必须大于下限（参数从小到大）。

#### C5.2 第二型曲线积分（对坐标的积分）

$$\int_L P dx + Q dy = \lim_{\lambda \to 0} \sum [P(\xi_i,\eta_i)\Delta x_i + Q(\xi_i,\eta_i)\Delta y_i]$$

**与路径无关的条件**（考研重中之重）：

在单连通区域 $D$ 上，$\int_L Pdx + Qdy$ 与路径无关 $\Leftrightarrow \frac{\partial P}{\partial y} = \frac{\partial Q}{\partial x}$ 在 $D$ 上处处成立 $\Leftrightarrow \oint_C Pdx + Qdy = 0$ 对 $D$ 内任意闭曲线成立。

**Green公式**：
$$\oint_{\partial D} P dx + Q dy = \iint_D \left( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \right) dA$$

#### C5.3 第一型曲面积分

$$\iint_S f(x,y,z) dS = \lim_{\lambda \to 0} \sum f(\xi_i,\eta_i,\zeta_i) \Delta S_i$$

**计算**：$S: z = z(x,y)$，$(x,y) \in D_{xy}$：

$$\iint_S f dS = \iint_{D_{xy}} f(x,y,z(x,y)) \sqrt{1 + z_x^2 + z_y^2} dxdy$$

#### C5.4 第二型曲面积分与Gauss公式

**Gauss公式（散度定理）**：
$$\oiint_{\partial \Omega} P dy dz + Q dz dx + R dx dy = \iiint_\Omega \left( \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} + \frac{\partial R}{\partial z} \right) dV$$

**Stokes公式（旋度定理）**：
$$\oint_{\partial S} P dx + Q dy + R dz = \iint_S \left( \frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z} \right) dy dz + \cdots$$

> **数学思维注解**：Green-Gauss-Stokes 公式族是微积分基本定理在多维的推广。微积分基本定理说"函数在区间上的增量等于其导数在区域内的积分"，而这三个公式说"区域边界上的积分等于区域内部的某种'导数'的积分"。这就是"局部与整体"关系的深刻体现。

> **电子信息应用**：Gauss公式就是电磁学中的高斯定律（电场通量 = 内部电荷/$\epsilon_0$）。Stokes公式就是安培环路定理的积分形式。电磁场理论的数学基础完全建立在这些积分公式之上！

**【例题11】** 计算 $\oint_L (x^2 - y) dx + (x + y^2 e^y) dy$，其中 $L$ 为圆周 $x^2 + y^2 = 1$ 正向一周。

**解**：用 Green 公式，$P = x^2 - y$，$Q = x + y^2 e^y$。

$\frac{\partial Q}{\partial x} = 1$，$\frac{\partial P}{\partial y} = -1$

$\oint_L = \iint_{x^2+y^2 \leq 1} [1 - (-1)] dA = 2 \cdot \text{Area}(D) = 2\pi$

---

### C6 积分学总结：四大积分的关系

```
定积分（一元）    → 重积分（多元）
    ↓                    ↓
曲线积分（一元推广）→ 曲面积分（多元推广）
```

**核心思维**：所有积分都是"分割、近似、求和、取极限"这一思想的体现。理解了这一点，所有积分公式都可以从 Riemann 和的角度统一理解。
