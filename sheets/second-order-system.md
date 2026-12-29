# 二阶系统指标（Second-Order System Specifications）

> 用阻尼比 $\zeta$ 和无阻尼自然频率 $\omega_n$ 描述标准二阶系统，并由它们直接估算单位阶跃响应的上升时间、峰值时间、超调量和调节时间。

## 核心公式

标准形式（单位负反馈、无零点、零初始条件）：

$$ G(s) = \frac{\omega_n^2}{s^2 + 2\zeta\omega_n s + \omega_n^2} $$

闭环极点与阻尼振荡频率（欠阻尼 $0<\zeta<1$）：

$$ s_{1,2} = -\zeta\omega_n \pm j\omega_d,\qquad \omega_d = \omega_n\sqrt{1-\zeta^2},\qquad \beta = \arccos\zeta $$

$\beta$ 是极点与负实轴的夹角。单位阶跃响应：

$$ c(t) = 1 - \frac{e^{-\zeta\omega_n t}}{\sqrt{1-\zeta^2}}\sin(\omega_d t + \beta),\qquad t\ge 0 $$

动态指标（欠阻尼）：

$$ t_r = \frac{\pi - \beta}{\omega_d},\qquad t_p = \frac{\pi}{\omega_d} $$

$$ \sigma\% = e^{-\pi\zeta/\sqrt{1-\zeta^2}}\times 100\%,\qquad \zeta = \frac{|\ln(\sigma)|}{\sqrt{\pi^2+\ln^2(\sigma)}} $$

$$ t_s \approx \frac{3}{\zeta\omega_n}\ (\Delta=5\%),\qquad t_s \approx \frac{4}{\zeta\omega_n}\ (\Delta=2\%) $$

$t_r$ 取从 $0$ 第一次到达稳态值的时间；$\sigma$ 在反求 $\zeta$ 时用小数（如 $16.3\%$ 写成 $0.163$）。

## 典型数值 / 量纲

| 量 | 典型值 | 单位 |
|----|--------|------|
| 欠阻尼 | $0<\zeta<1$，衰减振荡 | — |
| 临界阻尼 / 过阻尼 | $\zeta=1$ / $\zeta>1$，无超调、单调趋近 | — |
| 工程常用阻尼 | $\zeta\approx 0.707$，超调约 $4.3\%$ | — |
| $\zeta=0.4$ | $\sigma\%\approx 25.4\%$，$t_r\omega_n\approx 2.16$ | — |
| $\zeta=0.5$ | $\sigma\%\approx 16.3\%$，$t_r\omega_n\approx 2.42$，$t_p\omega_n\approx 3.63$ | — |
| $\zeta=0.6$ | $\sigma\%\approx 9.5\%$，$t_r\omega_n\approx 2.77$ | — |
| 例：$\omega_n=10\,\mathrm{rad/s}$，$\zeta=0.5$ | $\omega_d\approx 8.66\,\mathrm{rad/s}$，$t_r\approx 0.242\,\mathrm{s}$，$t_p\approx 0.363\,\mathrm{s}$，$t_s\approx 0.80\,\mathrm{s}$（$2\%$），极点 $-5\pm j8.66$ | $\mathrm{s}$ |

## 课堂提示

- 超调量**只由 $\zeta$ 决定**，与 $\omega_n$ 无关。$\zeta$ 越小超调越大；$\omega_n$ 越大，在 $\zeta$ 不变时响应越快，但超调百分比不变。
- 上面的 $t_r$、$t_p$、$\sigma\%$ 只适用于**标准二阶、无零点、单位阶跃**。有闭环零点、非零初值，或高阶系统只是用主导极点近似时，不能直接套。
- $t_s\approx 3/(\zeta\omega_n)$、$4/(\zeta\omega_n)$ 是用包络线 $e^{-\zeta\omega_n t}/\sqrt{1-\zeta^2}$ 得到的估计。$\zeta$ 接近 $0$ 或接近 $1$ 时误差会变大，$\zeta\ge 1$ 时这组振荡指标本身不再适用。
- 由超调反求 $\zeta$ 时，先把百分数化成小数再取自然对数；对数的底数用错是常见笔误。

## 相关工具

- [ee-lab-toolkit/tools/pid-step-compare](https://github.com/Aimerrhythme/ee-lab-toolkit/tree/main/tools/pid-step-compare) — 对比阶跃曲线，并读出上升时间、超调、调节时间和稳态误差
- [ee-lab-toolkit/tools/pid-step-metrics-objective](https://github.com/Aimerrhythme/ee-lab-toolkit/tree/main/tools/pid-step-metrics-objective) — 把阶跃指标收成超调、上升时间、调节时间以及 IAE / ISE / ITAE
- 相关速查表：[拉氏变换常用对](laplace-basics.md)
