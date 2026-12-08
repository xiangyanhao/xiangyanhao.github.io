---
title: 初探条件性与随机变量均方误差最小化
date: 2026-12-7 21:00:00 -0800
description: 感性理解条件期望等相关主题
tags: [blog]
lang: zh-CN
math: true
---

## 引言

条件性（conditioning）是概率论的重要思想，在我们熟悉的条件概率及与之相关的公式（如贝叶斯公式）中，我们已经初步学会了处理与事件相关的条件性思想。例如，从贝叶斯公式中，我们得到了在已知事件 $B$ 发生的情况下，事件 $A$ 发生的概率可以计算得到：

$$
P(A\mid B)=\frac{P(A)P(B\mid A)}{P(B)}
$$

接下来，我们考虑将这一重要思想拓展到对于**随机变量**的研究，分析随机变量的**条件分布** $X\mid Y$（从特殊形式 $X\mid Y=y$ 出发），探讨**条件期望**、**线性最小二乘估计**（Linear Least Square Estimator, LLSE）、**最小均方误差估计**（Minimum Mean Square Estimator, MMSE）等重要概念，并尝试引入希尔伯特空间来辅助理解相关结论。

需要注意，本文面向非纯数学强相关专业，以及感兴趣的中学生，因此在测度论、完备性等问题上不会展开，重点掌握有关的基本直觉。因为是直觉，所以在很多问题上不会下定义（包括记号 $X\mid Y$ 的数学本质也只做粗浅理解），也会*跳过很多较为复杂的证明*。

## 条件分布的例子

我们来看一个直观的例子，假如 $Y\sim U(0,1)$ 服从 $0$ 到 $1$ 的均匀分布，而 $X\sim N(Y,1)$ 表示 $X$ 服从以 $Y$ 为均值，$1$ 为方差的正态分布。此时，$X$ 的密度是由 $Y$ 的取值决定的，当 $Y=y$（$0<y<1$）时我们可以知道 $X$ 的密度，也就是说：

$$
X\mid Y=y\sim N(y,1)
$$

假如我们用 $\phi(z)=\dfrac{1}{\sqrt{2\pi}} \exp\left(-\dfrac{z^2}{2}\right)$ 表示标准正态分布的密度，那么随机变量 $X\mid Y=y$ 的密度可以写成这样：

$$
f_{X\mid Y=y}(x)=\phi(x-y)=\frac{1}{\sqrt{2\pi}} \exp\left(-\frac{(x-y)^2}{2}\right)
$$

你可能已经注意到我们采用了 $X\mid Y=y$ 这个整体来表示一个随机变量，而这里的 $y$ 实际上是一个参数。当我们为 $y$ 代入具体值时，如 $X\mid Y=0.2$ 和 $X\mid Y=0.4$ 时，则会得到不同密度的随机变量。既然 $X\mid Y=y$ 是随机变量，那么我们理应能够求出它的期望：

$$
\mathbb{E}[X\mid Y=y]=\int_{-\infty}^\infty x\phi(x-y) dx=\int_{-\infty}^{\infty} \frac{x}{\sqrt{2\pi}} \exp\left(-\frac{(x-y)^2}{2}\right)dx=y
$$

在这个例子中，由于 $X$ 本身服从以 $Y=y$ 为中心的正态分布，因此实际上这个期望不需要算积分，利用正态分布的性质也能得出来。

## 条件分布与条件期望

在上面的例子中，我们求得条件期望 $\mathbb{E}[X\mid Y=y]=y$。既然 $X\mid Y=y$ 能够放到 $\mathbb{E}[\cdot]$ 这个东西里面来并求出一个实数值的期望，那么 $X\mid Y=y$ 是一个随机变量，这点是毫无疑问的（常数在这里也看作一个单点随机变量）。接下来我们会想到一个问题：$X\mid Y$ 是什么（注意这里没有给出 $Y$ 的取值）？它也是一个随机变量吗？

答案是否定的，$X\mid Y$ **不是**一个随机变量。我们看一下 $X\mid Y>y$（$0<y<1$）这个例子，它**是**一个随机变量，而且我们可以求出它的期望（$Y$ 是均匀分布在 $(0,1)$ 上的，所以 $f_Y(t)=1_{0<t<1}$）：

$$
\mathbb{E}[X\mid Y>y]=\int_y^1 \mathbb{E}[X\mid Y=t]\frac{f_Y(t)}{P(Y>y)} dt=\frac{1}{1-y}\int_y^1 t dt=\frac{1}{1-y}\cdot \frac{1-y^2}{2}=\frac{1+y}{2}
$$

现在我们看出来了，虽然 $X\mid Y$ 不是随机变量，但我们只要把右边的 $Y$ 换成一个“关于 $Y$ 的信息”（比如 $Y=y$，$Y>y$ 等），就能得到一个随机变量。我们非形式化地给出以下定义：“关于 $Y$ 的信息”构成一个集合 $\sigma(Y)$，所以 $X\mid Y$ 实际上代表的是 $X\mid\sigma(Y)$，而因为 $\sigma(Y)$ 是“信息的集合”而非某条具体信息，所以 $X\mid Y$ 也即 $X\mid\sigma(Y)$ 不构成随机变量。

我们总算有了对于 $X\mid Y$ 这个记号的初步粗浅理解，它不是一个随机变量，只有从 $\sigma(Y)$ 里面取出一个东西来的时候它才变成随机变量。而**条件期望** $\mathbb{E}[X\mid Y]$ 则提供了另一种把 $X\mid Y$ 这个怪物变成随机变量的办法。在上面那个例子中，因为 $\mathbb{E}[X\mid Y=y]=y$ 极其简单，所以条件期望就可以写成这样的形式：

$$
\mathbb{E}[X\mid Y]=Y
$$

正常的期望（包括代入了具体信息的条件期望）算出来是一个实数，而一般的条件期望 $\mathbb{E}[X\mid Y]$ 算出来是一个随机变量，且这个随机变量是关于随机变量 $Y$ 的函数。既然是函数，我们完全可以写成 $g(Y)=\mathbb{E}[X\mid Y]$ 这种形式。这为我们从优化视角来理解条件期望提供了基础。使得均方误差 $\mathbb{E}[(X-g(Y))^2]$（这里的期望是正常的期望）最小化的函数 $g(Y)$，恰好为条件期望 $g(Y)=\mathbb{E}[X\mid Y]$（也称为最小均方误差估计 MMSE，这一证明较为复杂，这里不做展开）。

## 计算条件期望

我们可以计算出 $\mathbb{E}[X\mid Y=y]$。假如知道了联合密度 $f(x,y)$ 和边缘密度 $f_Y(y)$，我们就可以类比条件概率的公式 $P(A\mid B)=\dfrac{P(AB)}{P(B)}$，得到条件密度的公式 $f_{X\mid Y}(x\mid y)=\frac{f(x,y)}{f_Y(y)}$。这样，类比期望的公式 $\mathbb{E}[X]=\int_{-\infty}^\infty xf_X(x)dx$，我们就可以得到：

$$
\mathbb{E}[X\mid Y=y]=\int_{-\infty}^\infty x f_{X\mid Y}(x\mid y) dx=\int_{-\infty}^\infty x\frac{f(x,y)}{f_Y(y)} dx
$$

右边的条件有可能更复杂，这里我们考虑 $y\in S$ 这样的条件：

$$
\mathbb{E}[X\mid Y\in S]=\int_{y\in S} \mathbb{E}[X\mid Y=y] \frac{f_Y(y)}{P(Y\in S)} dy=\frac{1}{P(Y\in S)}\int_{y\in S} \mathbb{E}[X\mid Y=y] f_Y(y) dy
$$

实际上这里就是对 $Y\in S$ 中的每一点 $\mathbb{E}[X\mid Y=y]$ 按照归一化概率 $\frac{f_Y(y)}{P(Y\in S)}$ 做了加权平均，对于离散随机变量的情况，此处也不难推广，读者可自行完成（但是，对于性质不那么良好的随机变量，这里的办法行不通，感兴趣的读者可参阅更深入的教材）。

条件期望有一个重要性质（全期望公式）：$\mathbb{E}[\mathbb{E}[X\mid Y]]=\mathbb{E}[X]$，实际上仍然是“对 $Y$ 做加权平均”的朴素直觉。这表明如果我们要求较为复杂的 $X$ 的期望，可以先确定一个辅助随机变量 $Y$，如果 $g(Y)=X\mid Y$ 形式比较友好，我们就可以利用 $\mathbb{E}[g(Y)]$ 求出 $\mathbb{E}[X]$ 了。利用这一公式可以算出上面的例子中 $X$ 的期望：

$$
\mathbb{E}[X]=\mathbb{E}[\mathbb{E}[X\mid Y]]=\mathbb{E}[Y]=\frac{1}{2}
$$

## 随机变量的希尔伯特空间与投影

虽然标题中提到希尔伯特空间，但我们不会探讨其完备性。具体而言，我们只用到作为内积空间和以内积定义距离的度量空间的性质。

考虑所有 $\mathbb{E}[X^2]<\infty$ 的随机变量 $X$，我们把这些随机变量的集合视作 $\mathbb{R}$ 上的内积空间。内积空间首先是线性空间，我们可以极为自然地定义出加法（如 $X+Y$）和数乘（如 $aX$），这里不再赘述。

重点是内积的定义。既然是定义在 $\mathbb{R}$ 上的，那两个随机变量的内积运算应该得到一个实数。我们定义内积 $\langle X,Y\rangle = \mathbb{E}[XY]$，可以验证它满足内积的要求（对称性 $\mathbb{E}[XY]=\mathbb{E}[YX]$，双线性性 $\mathbb{E}[(aX+bY)Z]=a\mathbb{E}[XZ]+b\mathbb{E}[YZ]$，正定性 $\mathbb{E}[X^2]>0$ 对于 $X\ne 0$）。类比欧氏空间 $\mathbb{R}^n$ 中的距离定义 $\lvert u-v\rvert=\sqrt{(u-v)\cdot (u-v)}$，我们定义随机变量 $X$ 与 $Y$ 的距离为 $\sqrt{\mathbb{E}[(X-Y)^2]}$（可以验证这个距离满足非负性、对称性和三角不等式），这样 $X$ 的“模长”就可以写成 $\sqrt{\mathbb{E}[X^2]}$。

类比欧氏空间中向量 $u$ 在向量 $v$ 上的投影公式：

$$
\operatorname{Proj}_v u = \lvert u\rvert\cos\theta \frac{v}{\lvert v\rvert}=\lvert u\rvert\lvert v\rvert\cos\theta \frac{v}{\lvert v\rvert^2}=\frac{u\cdot v}{v\cdot v} v
$$

在通常的线性代数中，我们研究的向量是自由向量，而将这个投影公式迁移到随机变量的希尔伯特空间的时候，我们需要先将随机变量“平移”到原点。这样，我们就可以得到 $X-\mathbb{E}[X]$ 在 $Y-\mathbb{E}[Y]$ 上的投影了：


$$
\frac{\mathbb{E}[(X-\mathbb{E}[X])(Y-\mathbb{E}[Y])]}{\mathbb{E}[(Y-\mathbb{E}[Y])^2]} (Y-\mathbb{E}[Y])=\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(Y)}(Y-\mathbb{E}[Y])
$$

其中，$\operatorname{Cov}(X,Y)$ 表示两个随机变量的协方差，定义为 $\mathbb{E}[(X-\mathbb{E}[X])(Y-\mathbb{E}[Y])]=\mathbb{E}[XY]-\mathbb{E}[X]\mathbb{E}[Y]$。

## 线性最小二乘估计

我们考虑之前见过的最小化问题 $\mathbb{E}[(X-g(Y))^2]$，如果我们限定 $g(Y)$ 是关于 $Y$ 的一次函数（即仿射函数，乘上一个常数再加上一个常数），那么相关问题的解 $g(Y)=L(X\mid Y)$ 其实就是上面那个投影公式加上 $\mathbb{E}[X]$：

$$
L(X\mid Y)=\mathbb{E}[X]+\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(Y)}(Y-\mathbb{E}[Y])
$$

这里的 $L(X\mid Y)$ 就称为线性最小二乘估计（LLSE）。

在上面的例子中，由于 $\mathbb{E}[X\mid Y]=Y$ 本身就是关于 $Y$ 的一次函数了，所以 $L(X\mid Y)=\mathbb{E}[X\mid Y]=Y$。

## 总结

我们初步感受到了随机变量条件化的作用，同时尝试建立了条件期望和 MMSE、LLSE 的朴素直觉。所涉及的部分主题，已经超过一般非数学系本科概率统计的要求，深入的讨论和证明在这里难以展开，感兴趣的读者可以参阅其他参考资料。

对于上面提到多次的优化问题 $\operatorname{argmin}_{g(Y)}\mathbb{E}[(X-g(Y))^2]$，如果不对 $g(Y)$ 的形式进行限定，那么 $g(Y)=\mathbb{E}[X\mid Y]$ 是这个优化问题的解；如果限定为 $g(Y)=aY+b$，那么 $g(Y)=L(X\mid Y)=\mathbb{E}[X]+\dfrac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(Y)} (Y-\mathbb{E}[Y])$ 是这个优化问题的解。

两者本质上都是尝试在利用随机变量 $Y$ 的情况下对 $X$ 进行估计，LLSE 比 MMSE 简单的地方在于，对 $X$ 的信息要求更少，只需要知道 $X$ 的期望，以及 $X$ 与 $Y$ 的协方差，以及 $X$ 自身方差这样较为简单的信息即可。