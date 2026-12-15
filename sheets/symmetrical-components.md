# 对称分量法（Symmetrical Components）

> 把一组不对称三相相量分解为正序、负序、零序三组对称分量，便于分析不对称故障与不平衡运行。

## 核心公式

旋转因子 $a = 1\angle 120^\circ = -\tfrac12 + j\tfrac{\sqrt3}{2}$，满足 $a^2 = 1\angle 240^\circ$，$1 + a + a^2 = 0$，$a^3=1$。

合成（相量 = 三序之和）：

$$ \dot U_a = \dot U_0 + \dot U_1 + \dot U_2 $$

$$ \dot U_b = \dot U_0 + a^2 \dot U_1 + a \dot U_2 $$

$$ \dot U_c = \dot U_0 + a \dot U_1 + a^2 \dot U_2 $$

分解：

$$ \dot U_0 = \tfrac13(\dot U_a + \dot U_b + \dot U_c) $$

$$ \dot U_1 = \tfrac13(\dot U_a + a\dot U_b + a^2\dot U_c),\quad \dot U_2 = \tfrac13(\dot U_a + a^2\dot U_b + a\dot U_c) $$

零序与中性线电流：

$$ \dot I_n = \dot I_a + \dot I_b + \dot I_c = 3\dot I_0 $$

不平衡度：

$$ \varepsilon_2 = \frac{|\dot U_2|}{|\dot U_1|}\times 100\%,\qquad \varepsilon_0 = \frac{|\dot U_0|}{|\dot U_1|}\times 100\% $$

各序网络方程（以 $a$ 相为参考）：

$$ \dot U_{1} = \dot E_a - \dot I_1 Z_1,\quad \dot U_2 = -\dot I_2 Z_2,\quad \dot U_0 = -\dot I_0 Z_0 $$

## 典型数值 / 量纲

| 量 | 典型值 | 单位 |
|----|--------|------|
| 单相接地故障 | $\dot I_0=\dot I_1=\dot I_2=\dfrac{\dot E_a}{Z_1+Z_2+Z_0}$，$I_f=3I_0$ | A |
| 两相短路（不接地） | $\dot I_1=-\dot I_2=\dfrac{\dot E_a}{Z_1+Z_2}$，$I_0=0$ | A |
| 两相接地短路 | $\dot I_1=\dfrac{\dot E_a}{Z_1+Z_2\parallel Z_0}$ | A |
| 静止元件 $Z_1$ 与 $Z_2$ | $Z_2 = Z_1$ | Ω |
| 输电线 $Z_0/Z_1$ | 约 2–3.5 | 无量纲 |
| 变压器 $Z_0$ | 取决于绕组接法与中性点接地 | Ω |
| 电网电压负序不平衡度 | 国标常规限值 2%（短时 4%） | % |

## 课堂提示
- 序分量只对**线性**系统叠加有效；旋转电机 $Z_2\ne Z_1$，发电机 $Z_0$ 通常最小。
- 零序电流需要通路：Δ 绕组或不接地 Y 中无零序电流流出；$I_n=3I_0$ 别漏掉系数 3。
- 故障边界条件决定序网连接：单相接地为三序串联，两相短路为正负序并联，两相接地短路为三序并联。
- 乘 $a$ 是逆时针转 $120^\circ$；$\dot U_b$ 中正序乘 $a^2$、负序乘 $a$，不要记反。

## 相关工具
- [ee-lab-toolkit/tools/...](https://github.com/Aimerrhythme/ee-lab-toolkit)
- 相关速查表：[相量与复数运算](phasors.md)、[标幺值](per-unit.md)、[三相功率](three-phase-power.md)
