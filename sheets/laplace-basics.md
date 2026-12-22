# 拉氏变换常用对（Common Laplace Transform Pairs）

> 把时域信号 $f(t)$（$t\ge 0$）变换为复频域 $F(s)$，把微分方程变成代数方程；电路的暂态分析和控制系统的传递函数都建立在它之上。

## 核心公式

单边拉氏变换与反变换：

$$ F(s) = \mathcal{L}\{f(t)\} = \int_{0^-}^{\infty} f(t)\,e^{-st}\,\mathrm{d}t,\qquad s = \sigma + j\omega $$

常用变换对（$t\ge 0$，即默认乘以单位阶跃 $\varepsilon(t)$）：

| $f(t)$ | $F(s)$ | $f(t)$ | $F(s)$ |
|--------|--------|--------|--------|
| $\delta(t)$ | $1$ | $\varepsilon(t)$、$1$ | $\dfrac{1}{s}$ |
| $t$ | $\dfrac{1}{s^2}$ | $t^n$ | $\dfrac{n!}{s^{n+1}}$ |
| $e^{-at}$ | $\dfrac{1}{s+a}$ | $t\,e^{-at}$ | $\dfrac{1}{(s+a)^2}$ |
| $\sin\omega t$ | $\dfrac{\omega}{s^2+\omega^2}$ | $\cos\omega t$ | $\dfrac{s}{s^2+\omega^2}$ |
| $e^{-at}\sin\omega t$ | $\dfrac{\omega}{(s+a)^2+\omega^2}$ | $e^{-at}\cos\omega t$ | $\dfrac{s+a}{(s+a)^2+\omega^2}$ |
| $1-e^{-t/\tau}$ | $\dfrac{1}{s(\tau s+1)}$ | $\dfrac{1}{\tau}e^{-t/\tau}$ | $\dfrac{1}{\tau s+1}$ |

常用性质：

$$ \mathcal{L}\{a f + b g\} = a F(s) + b G(s) $$

$$ \mathcal{L}\{f'(t)\} = sF(s) - f(0^-),\qquad \mathcal{L}\{f''(t)\} = s^2F(s) - sf(0^-) - f'(0^-) $$

$$ \mathcal{L}\!\left\{\int_{0^-}^{t} f(\tau)\,\mathrm{d}\tau\right\} = \frac{F(s)}{s},\qquad \mathcal{L}\{f(t-\tau)\,\varepsilon(t-\tau)\} = e^{-s\tau}F(s) $$

$$ \mathcal{L}\{e^{-at}f(t)\} = F(s+a),\qquad \mathcal{L}\{f(at)\} = \frac{1}{a}F\!\left(\frac{s}{a}\right) $$

初值定理与终值定理：

$$ f(0^+) = \lim_{s\to\infty} sF(s),\qquad f(\infty) = \lim_{s\to 0} sF(s) $$

电路元件的运算形式（含初始状态）：

$$ U_L(s) = sL\,I_L(s) - L\,i_L(0^-),\qquad U_C(s) = \frac{I_C(s)}{sC} + \frac{u_C(0^-)}{s} $$

反变换常用部分分式（单极点用留数，重极点逐阶求导）：

$$ F(s) = \frac{N(s)}{\prod_k (s-p_k)},\qquad A_k = (s-p_k)F(s)\big|_{s=p_k},\qquad \frac{A_k}{s-p_k}\ \leftrightarrow\ A_k e^{p_k t} $$

## 典型数值 / 量纲

| 量 | 典型值 | 单位 |
|----|--------|------|
| $s$ 的量纲 | 频率 | $\mathrm{s^{-1}}$ |
| RC 一阶电路时间常数 | $\tau = RC$ | $\mathrm{s}$ |
| RL 一阶电路时间常数 | $\tau = L/R$ | $\mathrm{s}$ |
| 一阶电路过渡过程基本结束 | 约 $3\tau \sim 5\tau$ | $\mathrm{s}$ |
| 例：$F(s)=\dfrac{10}{s(s+2)}$ | $A_0=5$，$A_{-2}=-5$，$f(t)=5(1-e^{-2t})$ | — |
| 例：$F(s)=\dfrac{s+3}{(s+1)(s+2)}$ | $f(t)=2e^{-t}-e^{-2t}$ | — |

## 课堂提示

- 微分性质里的初值取 **$0^-$**（换路前），这样冲激和跳变都能自动带进来；不要随手写成 $0^+$。
- 终值定理只在 $sF(s)$ 的极点都位于左半平面时成立（原点允许有一个单极点）。对 $\sin\omega t$、$e^{t}$ 这类不收敛的信号，$s\to 0$ 的极限存在也没有意义。
- 反变换前先看是否为**真分式**：分子次数不低于分母时先做多项式除法，商里会出现 $\delta(t)$ 及其导数。
- 共轭复极点 $-\alpha\pm j\omega_d$ 对应衰减振荡 $e^{-\alpha t}\sin/\cos\,\omega_d t$；先配方成表中的 $(s+a)^2+\omega^2$ 形式，比硬拆部分分式省事。

## 相关工具

- [ee-lab-toolkit/tools/bode-demo](https://github.com/Aimerrhythme/ee-lab-toolkit/tree/main/tools/bode-demo) — 对由拉氏变换得到的传递函数 $H(s)$ 画 Bode 图，并给出增益裕度与相位裕度
- 相关速查表：[相量与复数运算](phasors.md)、[电机基本方程](motor-equations.md)
