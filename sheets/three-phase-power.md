# 三相功率（Three-Phase Power）

> 三相对称系统的有功 $P$、无功 $Q$、视在功率 $S$ 可统一用线电压、线电流表示，与星形/三角形接法无关。

## 核心公式
对称负载，线电压 $U_L$、线电流 $I_L$、功率因数角 $\varphi$：

$$ P = \sqrt{3}\,U_L I_L \cos\varphi,\quad Q = \sqrt{3}\,U_L I_L \sin\varphi,\quad S = \sqrt{3}\,U_L I_L $$

$$ S = \sqrt{P^2+Q^2},\quad \cos\varphi = \frac{P}{S},\quad \tilde S = P + \mathrm{j}Q = 3\,\dot U_p \dot I_p^{*} $$

星形（Y）与三角形（Δ）的线、相关系数：

$$ U_L = \sqrt{3}\,U_p,\ I_L = I_p\ (\mathrm{Y});\qquad U_L = U_p,\ I_L = \sqrt{3}\,I_p\ (\Delta) $$

$$ P = 3U_p I_p\cos\varphi = 3I_p^2 R_p $$

Y 与 Δ 互换（负载相同时）：

$$ Z_Y = \frac{Z_\Delta}{3},\qquad P_\Delta = 3P_Y\ (\text{同一线电压}) $$

两表法（三线制，$\dot U_{AB}$、$\dot U_{CB}$ 接线）：

$$ P = W_1 + W_2,\quad Q = \sqrt{3}\,(W_1 - W_2),\quad \varphi = \arctan\frac{\sqrt{3}(W_1-W_2)}{W_1+W_2} $$

## 典型数值 / 量纲
| 量 | 典型值 | 单位 |
|----|--------|------|
| 低压线电压 / 相电压 | 380 / 220 | $\mathrm{V}$ |
| 10 kV 配电线电压 / 相电压 | 10 / 5.77 | $\mathrm{kV}$ |
| 380 V、10 A、$\cos\varphi=0.8$ 的 $P$ | 5.26 | $\mathrm{kW}$ |
| 同上的 $S$、$Q$ | 6.58、3.95 | $\mathrm{kVA}$、$\mathrm{kvar}$ |
| 50 kW 电机 $\eta=0.9$，$\cos\varphi=0.85$ 的 $I_L$（380 V） | 约 99 | $\mathrm{A}$ |
| $P$、$Q$、$S$ 单位 | W、var、VA | — |

## 课堂提示
- 公式里的 $U_L$、$I_L$ 都是**有效值**；$\varphi$ 是**相**电压与相电流夹角，不是线电压与线电流夹角。
- 三相总功率是单相的 3 倍，别漏乘 3，也别把 $\sqrt{3}$ 与 3 混用。
- 两表法 $\varphi>60^\circ$ 时 $W_2<0$（读数反向），代入要带符号。
- 不对称或含谐波时 $\sqrt{3}UI\cos\varphi$ 不再成立，需逐相计算后求和。

## 相关工具
- [ee-lab-toolkit/tools/...](https://github.com/Aimerrhythme/ee-lab-toolkit)
