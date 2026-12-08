# 变压器等效电路（Transformer Equivalent Circuit）

> 按变比把二次侧的电压、电流、阻抗折算到一次侧，使两侧能画进同一电路；T 形、Γ 形和简化等效电路都建立在折算之上。

## 核心公式

变比（按一相的匝数比；三相线电压比还与 Y/Δ 接法有关）：

$$ k = \frac{N_1}{N_2} = \frac{E_1}{E_2} $$

二次侧折算到一次侧（电压、电势乘 $k$，电流除以 $k$，阻抗乘 $k^2$）：

$$ E_2' = k E_2,\quad U_2' = k U_2,\quad I_2' = \frac{I_2}{k},\quad Z_2' = k^2 Z_2,\quad Z_L' = k^2 Z_L $$

T 形等效电路的基本方程：

$$ \dot U_1 = -\dot E_1 + \dot I_1 (R_1 + j X_{1\sigma}),\qquad \dot U_2' = \dot E_2' - \dot I_2' (R_2' + j X_{2\sigma}') $$

$$ \dot E_1 = \dot E_2',\qquad \dot I_1 + \dot I_2' = \dot I_0,\qquad -\dot E_1 = \dot I_0 Z_m,\quad Z_m = R_m + j X_m $$

把励磁支路移到一次侧端口得 Γ 形近似等效电路；再忽略励磁支路得简化等效电路：

$$ Z_k = R_k + j X_k,\quad R_k = R_1 + R_2',\quad X_k = X_{1\sigma} + X_{2\sigma}',\qquad \dot U_1 = \dot I_1 Z_k - \dot U_2' $$

参数由试验求得（均为折算到试验侧的一相值）：空载试验给励磁参数，短路试验给短路参数。

$$ R_m \approx \frac{P_0}{I_0^2},\quad |Z_m| \approx \frac{U_0}{I_0},\quad X_m = \sqrt{|Z_m|^2 - R_m^2} $$

$$ R_k = \frac{P_k}{I_k^2},\quad |Z_k| = \frac{U_k}{I_k},\quad X_k = \sqrt{|Z_k|^2 - R_k^2},\quad u_k\% = \frac{U_{kN}}{U_N}\times 100\% $$

短路电阻折算到 75 °C（铜绕组用 235，铝绕组用 225）：

$$ R_{k,75} = R_{k,\theta}\,\frac{235 + 75}{235 + \theta} $$

## 典型数值 / 量纲

| 量 | 典型值 | 单位 |
|----|--------|------|
| 配电变压器短路电压 $u_k$ | 4 ~ 6 | % |
| 110 ~ 220 kV 变压器 $u_k$ | 10.5 ~ 14 | % |
| 空载电流 $I_0/I_N$ | 大型约 0.5 ~ 2；中小型偏大 | % |
| 阻抗大小关系 | $\lvert Z_m\rvert \gg \lvert Z_k\rvert$ | — |
| 例：单相 $k = 10$，$R_2 = 0.04\,\Omega$，$I_2 = 20\,\mathrm{A}$ | $R_2' = 4$；$I_2' = 2$ | $\Omega$；$\mathrm{A}$ |
| 电阻参考温度 | 75 | °C |

## 课堂提示

- 折算口诀：**压乘 $k$、流除 $k$、阻抗乘 $k^2$**。折算只是等效替换，有功、无功、铜耗和磁动势都不变。
- 等效电路是**一相**的电路，$k$ 用匝数比。三相 Y/Δ 接法下线电压比与匝数比差 $\sqrt{3}$，不要拿线电压比去平方折算阻抗。
- 空载常在低压侧做、短路常在高压侧做，得到的参数属于试验那一侧；换到另一侧要乘（或除以）$k^2$。三相试验读到的是三相功率、线电压、线电流，先换成一相值再代入。
- 简化等效电路适合算电压调整率和短路电流；要分析励磁电流或铁耗时保留励磁支路（T 形或 Γ 形）。短路电阻比较、铭牌 $u_k$ 都对应 75 °C。

## 相关工具

- [ee-lab-toolkit/tools/pu-convert](https://github.com/Aimerrhythme/ee-lab-toolkit/tree/main/tools/pu-convert) — 有名值与标幺值互算；两侧基准电压按变压器额定变比选取时，折算后的标幺阻抗不变
