# 功率因数与补偿（Power Factor and Compensation）

> 功率因数 $\cos\varphi = P/S$ 反映有功占视在功率的比例；并联电容提供容性无功，可减小线路电流与损耗，且不改变有功 $P$。

## 核心公式
$$ \lambda = \cos\varphi = \frac{P}{S} = \frac{P}{\sqrt{P^2+Q^2}},\quad Q = P\tan\varphi $$

补偿前功率因数角 $\varphi_1$、补偿后 $\varphi_2$，所需电容无功容量：

$$ Q_C = P\left(\tan\varphi_1 - \tan\varphi_2\right) $$

电容器参数（线电压 $U_L$、角频率 $\omega = 2\pi f$）：

$$ C_{\Delta} = \frac{Q_C}{3\,\omega\, U_L^2}\ (\text{每相，三角形}),\qquad C_{Y} = \frac{Q_C}{\omega\, U_L^2}\ (\text{每相，星形}) $$

$$ Q_C = \omega C U^2\ (\text{单相，}U\text{ 为电容两端电压}) $$

补偿后电流与视在功率（$P$ 不变）：

$$ S_2 = \frac{P}{\cos\varphi_2},\quad I_2 = \frac{P}{\sqrt{3}\,U_L\cos\varphi_2},\quad \frac{I_2}{I_1} = \frac{\cos\varphi_1}{\cos\varphi_2} $$

线路损耗与电流平方成正比：

$$ \Delta P_{loss} = 3 I^2 R_{line} \propto \frac{1}{\cos^2\varphi} $$

## 典型数值 / 量纲
| 量 | 典型值 | 单位 |
|----|--------|------|
| 异步电机满载 $\cos\varphi$ | 0.8 ~ 0.88 | — |
| 空载/轻载异步电机 $\cos\varphi$ | 0.2 ~ 0.4 | — |
| 供电部门考核目标 | 0.9 ~ 0.95 | — |
| 例：$P=100\,\mathrm{kW}$，$0.7\to0.95$ 的 $Q_C$ | 69.2 | $\mathrm{kvar}$ |
| 同上 $S$：$142.9\to105.3$ | 电流约降 26% | $\mathrm{kVA}$ |
| 同上 380 V、50 Hz，三角形每相 $C$ | 约 508 | $\mu\mathrm{F}$ |
| 同上星形每相 $C$ | 约 1524（为三角形 3 倍） | $\mu\mathrm{F}$ |

## 课堂提示
- 补偿的是**无功**，$P$ 不变；电容器接成三角形比星形所需电容小到 1/3。
- 不要过补偿：$\varphi_2<0$（容性）会抬高电压，通常补到 0.95 左右，且保持感性。
- 用 $\tan\varphi$ 差计算，别直接用 $\cos\varphi$ 相减。
- 含谐波负载并联电容有谐振风险，需串联电抗器（detuned）。

## 相关工具
- [ee-lab-toolkit/tools/...](https://github.com/Aimerrhythme/ee-lab-toolkit)
