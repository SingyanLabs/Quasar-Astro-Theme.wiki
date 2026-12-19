> 🏠 [Wiki 首页](Home) / **写作排版与定制** / `09 / 31`

# LaTeX / KaTeX 数学公式排版实景演示

> 零客户端运行时开销的服务端 KaTeX 数学公式渲染效果，涵盖行内公式、矩阵与物理方程。

📂 **领域**：写作排版与定制 &nbsp;·&nbsp; 🏷️ **标签**：`#LaTeX` `#KaTeX` `#数学公式` &nbsp;·&nbsp; ⏱️ **阅读**：约 3 分钟 &nbsp;·&nbsp; 🌐 [在线文档站阅读](https://theme-wiki.singyan.top/wiki/08-latex-katex-showcase)

---

## 1. LaTeX / KaTeX 数学排版实景演示

Quasar 在 `astro.config.mjs` 中通过 `remark-math` + `rehype-katex`（配置 `{ strict: false, trust: true }`）实现**构建期纯静态公式编译**——所有数学符号直接输出为语义化 HTML + MathML，浏览器端无需下载任何 JS 渲染引擎。下面是一组涵盖行内公式、块级公式、多行对齐、矩阵、分段函数以及物理/机器学习经典方程的实景测试样例：

### 1. 行内公式（Inline Math）

使用单个美元符号 `$...$` 包裹：欧拉恒等式 $e^{i\pi} + 1 = 0$ 将数学中最重要的五个常数联系在一起；在相对论中，静质量为 $m_0$、动量为 $p$ 的粒子满足质能关系 $E^2 = (pc)^2 + (m_0 c^2)^2$；而对于复杂度分析，快速排序的平均时间复杂度为 $\mathcal{O}(n \log n)$，空间复杂度为 $\mathcal{O}(\log n)$。

### 2. 独立块级公式（Display Math）

使用双美元符号 `$$...$$` 独占段落，例如高斯积分与傅里叶变换对：

$$
\int_{-\infty}^{+\infty} e^{-x^2}\,dx = \sqrt{\pi}, \qquad \hat{f}(\xi) = \int_{-\infty}^{+\infty} f(x)\,e^{-2\pi i x \xi}\,dx
$$

### 3. 多行等号对齐推导（`aligned` 环境）

利用 `\begin{aligned} ... \end{aligned}` 与 `&` 对齐符号书写清晰的步骤推导（以巴塞尔问题与黎曼 $\zeta$ 函数为例）：

$$
\begin{aligned}
\zeta(s) &= \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p \in \mathbb{P}} \frac{1}{1 - p^{-s}}, \quad \operatorname{Re}(s) > 1 \\
\zeta(2) &= 1 + \frac{1}{2^2} + \frac{1}{3^2} + \frac{1}{4^2} + \cdots = \frac{\pi^2}{6} \\
\Gamma(z) &= \int_{0}^{\infty} t^{z-1} e^{-t}\,dt
\end{aligned}
$$

### 4. 矩阵、行列式与线性代数（`bmatrix` / `pmatrix`）

三维空间绕 $z$ 轴旋转 $\theta$ 角的旋转矩阵 $R_z(\theta)$ 及其正交性质：

$$
R_z(\theta) =
\begin{bmatrix}
\cos\theta & -\sin\theta & 0 \\
\sin\theta & \cos\theta & 0 \\
0 & 0 & 1
\end{bmatrix},
\qquad
\det\bigl(R_z(\theta)\bigr) = \cos^2\theta + \sin^2\theta = 1,
\qquad
R_z(\theta)^\top R_z(\theta) = I_3
$$

### 5. 分段函数（`cases` 环境）

机器学习中常用的 Leaky ReLU 激活函数与平滑 Huber 损失函数：

$$
L_\delta(y, \hat{y}) =
\begin{cases}
\dfrac{1}{2}(y - \hat{y})^2, & \text{当 } |y - \hat{y}| \le \delta \\[8pt]
\delta \left(|y - \hat{y}| - \dfrac{1}{2}\delta\right), & \text{当 } |y - \hat{y}| > \delta
\end{cases}
$$

### 6. 物理学与深度学习经典方程组

**麦克斯韦方程组（微分形式）**与 **Transformer 缩放点积注意力（Scaled Dot-Product Attention）**：

$$
\begin{aligned}
\nabla \cdot \mathbf{E} &= \frac{\rho}{\varepsilon_0}, & \nabla \times \mathbf{E} &= -\frac{\partial \mathbf{B}}{\partial t} \\
\nabla \cdot \mathbf{B} &= 0, & \nabla \times \mathbf{B} &= \mu_0 \mathbf{J} + \mu_0 \varepsilon_0 \frac{\partial \mathbf{E}}{\partial t}
\end{aligned}
$$

$$
\operatorname{Attention}(Q, K, V) = \operatorname{softmax}\!\left(\frac{Q K^\top}{\sqrt{d_k}}\right) V
$$

> **排版避坑提示**：在 Markdown 正文中书写普通金额（如 `\$19.99` 到 `\$49.99`）时，如果同一段落出现两个美元符号 `$`，`remark-math` 会将其误判为行内数学公式。请用反斜杠转义 `\$` 或直接写作 `USD 19.99`。

---

| ⬅️ 上一篇 | 🏠 目录 | 下一篇 ➡️ |
| :--- | :---: | ---: |
| [文章架构与写作规范](07-posts-architecture-and-markdown) | [返回 Wiki 首页](Home) | [全站 DIY 视觉定制](09-theme-diy-customization) |
