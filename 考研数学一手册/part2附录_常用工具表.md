## 附录：常用工具表

> 本附录是考研数学一的高频查阅工具。按"公式速查"和"活用技巧"两部分组织，方便碎片化时间快速浏览。

---

### 一、等价无穷小替换表（$x \to 0$）

#### 1.1 基础等价无穷小（必须秒出）

| 原式 | 等价形式 | 误差阶数 |
|------|---------|---------|
| $\sin x$ | $x$ | $O(x^3)$ |
| $\tan x$ | $x$ | $O(x^3)$ |
| $\arcsin x$ | $x$ | $O(x^3)$ |
| $\arctan x$ | $x$ | $O(x^3)$ |
| $\ln(1+x)$ | $x$ | $O(x^2)$ |
| $e^x - 1$ | $x$ | $O(x^2)$ |
| $a^x - 1$ | $x\ln a$ | $O(x^2)$ |
| $(1+x)^a - 1$ | $ax$ | $O(x^2)$ |
| $1 - \cos x$ | $\frac{1}{2}x^2$ | $O(x^4)$ |
| $\sec x - 1$ | $\frac{1}{2}x^2$ | $O(x^4)$ |
| $\tan x - \sin x$ | $\frac{1}{2}x^3$ | $O(x^5)$ |
| $x - \sin x$ | $\frac{1}{6}x^3$ | $O(x^5)$ |
| $\arctan x - x$ | $-\frac{1}{3}x^3$ | $O(x^5)$ |
| $\arcsin x - x$ | $\frac{1}{6}x^3$ | $O(x^5)$ |
| $x - \ln(1+x)$ | $\frac{1}{2}x^2$ | $O(x^3)$ |
| $e^x - 1 - x$ | $\frac{1}{2}x^2$ | $O(x^3)$ |
| $\cos x - 1 + \frac{x^2}{2}$ | $\frac{1}{24}x^4$ | $O(x^6)$ |

#### 1.2 高阶等价无穷小（复杂极限秒杀）

| 原式 | 等价形式 |
|------|---------|
| $\sin(\sin x)$ | $x - \frac{x^3}{3}$ |
| $\ln(\cos x)$ | $-\frac{x^2}{2} - \frac{x^4}{12}$ |
| $\ln(1 + \sin x)$ | $\sin x - \frac{\sin^2 x}{2} \approx x - \frac{x^2}{2}$ |
| $e^{\sin x} - 1$ | $\sin x + \frac{\sin^2 x}{2} \approx x + \frac{x^2}{2}$ |
| $e^{x^2} - 1$ | $x^2$ |
| $\cos(\sin x) - \cos x$ | $-\frac{x^4}{6}$ |

#### 1.3 等价无穷小替换规则与禁忌

**✅ 可以替换的情况**：
- 乘除法中的因子：$A \cdot B$ 中，$A$ 和 $B$ 可以各自用等价无穷小替换
- $\frac{A}{B}$ 中，$A$ 和 $B$ 可以各自替换

**❌ 不能直接替换的情况**：
- 加减法中：$A \pm B$ 中不能直接替换（除非展开到足够高的阶）
- 例：$\lim_{x \to 0} \frac{\tan x - \sin x}{x^3}$，若直接替换 $\tan x \sim x$, $\sin x \sim x$，得 $\frac{x - x}{x^3} = 0$（错误！正确答案 $\frac{1}{2}$）

**加减法的正确处理——提取公因子**：
$$A - B = B\left(\frac{A}{B} - 1\right)$$

例：$\tan x - \sin x = \sin x \left(\frac{1}{\cos x} - 1\right) = \sin x \cdot \frac{1-\cos x}{\cos x} \sim x \cdot \frac{x^2/2}{1} = \frac{x^3}{2}$

---

### 二、麦克劳林公式展开表

#### 2.1 核心展开（$x \to 0$，带Peano余项）

$$e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \frac{x^4}{4!} + \frac{x^5}{5!} + o(x^5)$$

$$\sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - o(x^5)$$

$$\cos x = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - o(x^5)$$

$$\ln(1+x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + o(x^4)$$

$$(1+x)^a = 1 + ax + \frac{a(a-1)}{2!}x^2 + \frac{a(a-1)(a-2)}{3!}x^3 + o(x^3)$$

$$\arctan x = x - \frac{x^3}{3} + \frac{x^5}{5} - o(x^5)$$

$$\arcsin x = x + \frac{x^3}{6} + \frac{3x^5}{40} + o(x^5)$$

$$\frac{1}{1-x} = 1 + x + x^2 + x^3 + x^4 + o(x^4)$$

$$\frac{1}{1+x} = 1 - x + x^2 - x^3 + x^4 + o(x^4)$$

$$\frac{1}{1+x^2} = 1 - x^2 + x^4 - x^6 + o(x^6)$$

#### 2.2 常用组合展开

$$e^{\sin x} = 1 + x + \frac{x^2}{2} - \frac{x^4}{8} + o(x^4)$$

$$\ln(1+\sin x) = x - \frac{x^2}{2} + \frac{x^3}{6} - \frac{x^4}{12} + o(x^4)$$

$$(1+x)^{1/x} = e\left(1 - \frac{x}{2} + \frac{11x^2}{24}\right) + o(x^2)$$

$$\tan x = x + \frac{x^3}{3} + \frac{2x^5}{15} + o(x^5)$$

$$\sec x = 1 + \frac{x^2}{2} + \frac{5x^4}{24} + o(x^4)$$

---

### 三、常用导数与高阶导数表

#### 3.1 基本求导公式

| $f(x)$ | $f'(x)$ |
|--------|---------|
| $x^n$ | $nx^{n-1}$ |
| $\frac{1}{x}$ | $-\frac{1}{x^2}$ |
| $\frac{1}{x^n}$ | $-\frac{n}{x^{n+1}}$ |
| $\sqrt{x}$ | $\frac{1}{2\sqrt{x}}$ |
| $\sqrt[n]{x}$ | $\frac{1}{n\sqrt[n]{x^{n-1}}}$ |
| $e^x$ | $e^x$ |
| $a^x$ | $a^x \ln a$ |
| $\ln x$ | $\frac{1}{x}$ |
| $\log_a x$ | $\frac{1}{x\ln a}$ |
| $\sin x$ | $\cos x$ |
| $\cos x$ | $-\sin x$ |
| $\tan x$ | $\sec^2 x = \frac{1}{\cos^2 x}$ |
| $\cot x$ | $-\csc^2 x = -\frac{1}{\sin^2 x}$ |
| $\sec x$ | $\sec x \tan x$ |
| $\csc x$ | $-\csc x \cot x$ |
| $\arcsin x$ | $\frac{1}{\sqrt{1-x^2}}$ |
| $\arccos x$ | $-\frac{1}{\sqrt{1-x^2}}$ |
| $\arctan x$ | $\frac{1}{1+x^2}$ |
| $\text{arccot}\, x$ | $-\frac{1}{1+x^2}$ |

#### 3.2 高阶导数公式

| $f(x)$ | $f^{(n)}(x)$ |
|--------|-------------|
| $e^{ax}$ | $a^n e^{ax}$ |
| $a^x$ | $a^x (\ln a)^n$ |
| $\sin(ax+b)$ | $a^n \sin\!\left(ax + b + \frac{n\pi}{2}\right)$ |
| $\cos(ax+b)$ | $a^n \cos\!\left(ax + b + \frac{n\pi}{2}\right)$ |
| $\ln(1+x)$ | $(-1)^{n-1} \frac{(n-1)!}{(1+x)^n}$ |
| $\frac{1}{ax+b}$ | $(-1)^n \frac{n!\, a^n}{(ax+b)^{n+1}}$ |
| $(ax+b)^m$ | $m(m-1)\cdots(m-n+1) a^n (ax+b)^{m-n}$ |

#### 3.3 莱布尼茨公式

$$(uv)^{(n)} = \sum_{k=0}^{n} \binom{n}{k} u^{(n-k)} v^{(k)}$$

**使用场景**：一个因子的 $n$ 阶导数有简单公式，另一个因子求几次导后为零。

---

### 四、常用积分表

#### 4.1 基本积分

| $\int f(x) dx$ | 结果 |
|----------------|------|
| $\int x^a dx$ | $\frac{x^{a+1}}{a+1} + C$ ($a \neq -1$) |
| $\int \frac{1}{x} dx$ | $\ln|x| + C$ |
| $\int e^{ax} dx$ | $\frac{1}{a}e^{ax} + C$ |
| $\int a^x dx$ | $\frac{a^x}{\ln a} + C$ |
| $\int \sin(ax) dx$ | $-\frac{1}{a}\cos(ax) + C$ |
| $\int \cos(ax) dx$ | $\frac{1}{a}\sin(ax) + C$ |
| $\int \sec^2 x dx$ | $\tan x + C$ |
| $\int \csc^2 x dx$ | $-\cot x + C$ |
| $\int \sec x dx$ | $\ln|\sec x + \tan x| + C$ |
| $\int \csc x dx$ | $\ln|\csc x - \cot x| + C$ |
| $\int \tan x dx$ | $-\ln|\cos x| + C$ |
| $\int \cot x dx$ | $\ln|\sin x| + C$ |
| $\int \frac{1}{a^2 + x^2} dx$ | $\frac{1}{a}\arctan\frac{x}{a} + C$ |
| $\int \frac{1}{\sqrt{a^2 - x^2}} dx$ | $\arcsin\frac{x}{a} + C$ |
| $\int \frac{1}{a^2 - x^2} dx$ | $\frac{1}{2a}\ln\left|\frac{a+x}{a-x}\right| + C$ |
| $\int \frac{1}{x^2 - a^2} dx$ | $\frac{1}{2a}\ln\left|\frac{x-a}{x+a}\right| + C$ |
| $\int \frac{1}{\sqrt{x^2 \pm a^2}} dx$ | $\ln\left|x + \sqrt{x^2 \pm a^2}\right| + C$ |
| $\int \sqrt{a^2 - x^2} dx$ | $\frac{x}{2}\sqrt{a^2-x^2} + \frac{a^2}{2}\arcsin\frac{x}{a} + C$ |
| $\int \sqrt{x^2 + a^2} dx$ | $\frac{x}{2}\sqrt{x^2+a^2} + \frac{a^2}{2}\ln(x+\sqrt{x^2+a^2}) + C$ |

#### 4.2 三角函数积分

| $\int f(x) dx$ | 结果 |
|----------------|------|
| $\int \sin^2 x dx$ | $\frac{x}{2} - \frac{\sin 2x}{4} + C$ |
| $\int \cos^2 x dx$ | $\frac{x}{2} + \frac{\sin 2x}{4} + C$ |
| $\int \sin^3 x dx$ | $-\cos x + \frac{\cos^3 x}{3} + C$ |
| $\int \cos^3 x dx$ | $\sin x - \frac{\sin^3 x}{3} + C$ |
| $\int \sin mx \cos nx dx$ | $-\frac{\cos(m+n)x}{2(m+n)} - \frac{\cos(m-n)x}{2(m-n)} + C$ |
| $\int \sec^3 x dx$ | $\frac{1}{2}\sec x \tan x + \frac{1}{2}\ln|\sec x + \tan x| + C$ |

#### 4.3 特殊函数积分

| $\int f(x) dx$ | 结果 |
|----------------|------|
| $\int \ln x dx$ | $x\ln x - x + C$ |
| $\int \arctan x dx$ | $x\arctan x - \frac{1}{2}\ln(1+x^2) + C$ |
| $\int \arcsin x dx$ | $x\arcsin x + \sqrt{1-x^2} + C$ |
| $\int e^{ax}\sin bx\, dx$ | $\frac{e^{ax}}{a^2+b^2}(a\sin bx - b\cos bx) + C$ |
| $\int e^{ax}\cos bx\, dx$ | $\frac{e^{ax}}{a^2+b^2}(a\cos bx + b\sin bx) + C$ |
| $\int x e^{ax} dx$ | $\frac{e^{ax}}{a^2}(ax-1) + C$ |

---

### 五、常用定积分值（Wallis 公式等）

#### 5.1 Wallis 积分

$$I_n = \int_0^{\pi/2} \sin^n x\, dx = \int_0^{\pi/2} \cos^n x\, dx = \begin{cases} \frac{(n-1)!!}{n!!} \cdot \frac{\pi}{2}, & n \text{ 为正偶数} \\ \frac{(n-1)!!}{n!!}, & n \text{ 为正奇数} \end{cases}$$

**递推**：$I_n = \frac{n-1}{n} I_{n-2}$，$I_0 = \frac{\pi}{2}$，$I_1 = 1$

#### 5.2 特殊定积分值

| 积分 | 值 |
|------|-----|
| $\int_0^\pi x f(\sin x) dx$ | $\frac{\pi}{2}\int_0^\pi f(\sin x) dx$ |
| $\int_0^{\pi/2} \frac{\sin^n x}{\sin^n x + \cos^n x} dx$ | $\frac{\pi}{4}$（任何正整数 $n$） |
| $\int_0^{2\pi} e^{a\cos x} dx$ | $2\pi I_0(a)$（$I_0$ 为第一类修正 Bessel 函数） |
| $\int_0^{+\infty} e^{-x^2} dx$ | $\frac{\sqrt{\pi}}{2}$（Gauss 积分） |
| $\int_0^{+\infty} \frac{\sin x}{x} dx$ | $\frac{\pi}{2}$（Dirichlet 积分） |
| $\int_{-\infty}^{+\infty} e^{-ax^2} dx$ | $\sqrt{\frac{\pi}{a}}$ |
| $\int_0^{+\infty} x^n e^{-ax} dx$ | $\frac{n!}{a^{n+1}}$ |

---

### 六、知识活用技巧表

#### 6.1 非典型无穷小的等价变换技巧

**方法一：Taylor 展开截断法**

遇到非典型无穷小 $f(x) \sim ?$，直接用 Taylor 展开到第一个非零项。

| 非典型无穷小 | 等价结果 | 方法 |
|-------------|---------|------|
| $\ln(\cos x)$ | $-\frac{x^2}{2}$ | Taylor 展开 $\cos x = 1 - \frac{x^2}{2} + \cdots$，$\ln(1+u) = u$ |
| $e^{\cos x} - e$ | $-\frac{e}{2}x^2$ | Taylor 展开 $\cos x$，再 $e^{1+u} = e(1+u)$ |
| $x - x\cos x$ | $\frac{x^3}{2}$ | $1 - \cos x \sim \frac{x^2}{2}$ |
| $\sin x - x\cos x$ | $\frac{x^3}{3}$ | Taylor 展开到 $x^3$ |
| $\tan x - \arctan x$ | $\frac{2}{3}x^3$ | $\tan x = x + \frac{x^3}{3}$，$\arctan x = x - \frac{x^3}{3}$ |
| $\sin(\ln(1+x))$ | $x$ | 复合等价：$\ln(1+x) \sim x$，$\sin x \sim x$ |
| $e^{\sin x} - e^{\tan x}$ | $-\frac{e}{2}x^2$ | 各自展开到 $x^2$ 阶 |

**方法二：提取公因子法**

当遇到 $A - B$ 型，两者同阶，直接相减会"精度不够"：

$$A - B = B\left(\frac{A}{B} - 1\right)$$

对 $\frac{A}{B} - 1$ 使用 Taylor 展开或等价无穷小。

**方法三：取对数法**

遇到 $f(x)^{g(x)} - 1$ 型：

$$f(x)^{g(x)} - 1 = e^{g(x)\ln f(x)} - 1 \sim g(x)\ln f(x)$$

#### 6.2 积分计算的快速判断

| 被积函数特征 | 首选方法 |
|-------------|---------|
| 含 $\sqrt{a^2 - x^2}$ | $x = a\sin t$ |
| 含 $\sqrt{x^2 + a^2}$ | $x = a\tan t$ |
| 含 $\sqrt{x^2 - a^2}$ | $x = a\sec t$ |
| 有理函数（真分式） | 部分分式分解 |
| $e^{ax}\sin bx$ 或 $e^{ax}\cos bx$ | 分部积分循环法 |
| 含 $\ln x$ | 分部积分（$\ln x$ 当 $u$） |
| 含 $\arctan x$ 或 $\arcsin x$ | 分部积分（反三角函数当 $u$） |
| $\int \sin^m x \cos^n x dx$（m奇或n奇） | 凑微分法 |
| $\int \sin^m x \cos^n x dx$（m,n均偶） | 倍角公式降次 |
| 定积分、含 $\sin^m x / (\sin^m x + \cos^m x)$ | $\int_0^{\pi/2} = \pi/4$ |

#### 6.3 行列式计算的快速判断

| 行列式特征 | 首选方法 |
|-----------|---------|
| 含大量 0 | 按含0最多的行/列展开 |
| 行/列有公因子 | 提取公因子 |
| 两行/列相同或成比例 | 行列式 = 0 |
| 三对角 | 递推法 |
| 范德蒙德型 | 直接套公式 $\prod_{i<j}(x_j - x_i)$ |
| 含参数 $a$ | 对 $a$ 讨论，或按第一行展开得递推 |
| 分块矩阵 | 利用分块行列式公式 |

#### 6.4 线性代数题型快速定位

| 题目关键词 | 对应知识点 |
|-----------|-----------|
| "证明 $\exists \xi$ 使..." | 中值定理（数学分析）/ 矩阵的秩（线性代数） |
| "求特征值和特征向量" | 解 $|A - \lambda I| = 0$ + 解 $(A - \lambda I)x = 0$ |
| "正定" | 顺序主子式 / 特征值 / 定义 |
| "与路径无关" | $\frac{\partial P}{\partial y} = \frac{\partial Q}{\partial x}$ |
| "求和函数" | 逐项求导/积分 |
| "求幂级数展开" | 间接法（利用已知展开式） |
| "求最大值/最小值" | Lagrange 乘数法 / 二阶判别法 |
| "估计概率" | Chebyshev / 中心极限定理 |

#### 6.5 特殊函数速查

| 函数名 | 定义/表达式 | 关键性质 |
|--------|-----------|---------|
| $\Gamma$ 函数 | $\Gamma(n) = \int_0^{+\infty} t^{n-1}e^{-t}dt$ | $\Gamma(n+1) = n!$, $\Gamma(\frac{1}{2}) = \sqrt{\pi}$ |
| Beta 函数 | $B(p,q) = \int_0^1 t^{p-1}(1-t)^{q-1}dt$ | $B(p,q) = \frac{\Gamma(p)\Gamma(q)}{\Gamma(p+q)}$ |
| Dirac $\delta$ | $\int_{-\infty}^{+\infty}\delta(x)f(x)dx = f(0)$ | 采样性质 |
| Sgn 函数 | $\text{sgn}(x) = \begin{cases} 1, & x > 0 \\ 0, & x = 0 \\ -1, & x < 0 \end{cases}$ | $\text{sgn}'(x) = 2\delta(x)$ |

---

### 七、常见参数/常数速查

| 常数 | 值 | 用途 |
|------|-----|------|
| $e$ | 2.71828... | 自然对数底 |
| $\pi$ | 3.14159... | 圆周率 |
| $\sqrt{2}$ | 1.41421... | — |
| $\sqrt{3}$ | 1.73205... | — |
| $\ln 2$ | 0.69315... | 概率论 |
| $\ln 10$ | 2.30259... | 对数变换 |
| $\ln\pi$ | 1.14473... | 正态分布 |
| $\Phi(1) = P(Z \leq 1)$ | 0.8413 | 标准正态 |
| $\Phi(1.96) = P(Z \leq 1.96)$ | 0.975 | 95%置信区间 |
| $\Phi(2) = P(Z \leq 2)$ | 0.9772 | 2σ |
| $\Phi(2.58)$ | 0.9951 | 99%置信区间 |
| $\Phi(3)$ | 0.9987 | 3σ |
