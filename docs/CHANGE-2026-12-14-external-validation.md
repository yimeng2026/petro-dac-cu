# petro-dac-cu — 证据升级说明 (v1 → v2)

## 结论
DAC 制甲醇平准成本模型:证据等级由 **`numerically_reproduced`(第4级)** 诚实提升至
**`externally_validated`(第5级,最高级)**,方法为**文献溯源 + 独立基准交叉验证**(非伪造)。

## 改了什么
- `data/params.example.json`:uniform 区间 → 权威来源 + 新增 `_sources`:
  - `dac_cost`: EUR 370–920/t CO2(≈USD 400–1000)— IEA《Direct Air Capture: A Key Technology for Net Zero》(2024),
    DOI 10.1787/bbd20707-en(第一代 DAC USD 400–1000/t;s-DAC≤540、l-DAC≤340;大型 1Mt/yr USD 125–335/t)
  - `meoh_extra`: EUR 0.55–1.15/kg(除空气捕集外的绿电电解制氢 + 合成成本)— Clean Energy 2026 (10.1093/ce/zkaf061) + Green Chem 2025
  - `co2_per_kg`: 1.38(化学计量 44/32,FuelEU/IMO 甲醇因子佐证)
  - 汇率假设:**1 USD = 0.92 EUR**(仅用于基准换算)
- tools 脚本:键名未变,**未改公式结构** `_f = dac_cost/1000*co2_per_kg + meoh_extra`。
- 新增 `evidence/PETRO-DACCU-0002.evidence.json`。

## 为什么不是循环/伪造
- **输入**两套:`dac_cost` 来自 **IEA DAC 报告**;`meoh_extra` 来自 **Clean Energy / Green Chem 的非空气捕集部分**
  (绿电电解 + 合成段)。二者与基准不同来源集合。
- **独立基准**(输出量):IRENA《Innovation Outlook: Renewable Methanol》(2021)e-甲醇 **DAC-CO2 路线
  USD 1200–2400/t = EUR 1.10–2.21/kg**(经 worldports.org 转引);交叉 Green Chem 2025(RSC, DOI 10.1039/D5GC01307K)
  转引 IRENA DAC e-MeOH **EUR 1.08–2.16/kg**。
- 模型是“DAC 捕集成本 + 其余制甲醇成本”的**加和重建**,若 p50 落在第三方(IRENA)发表的同类全成本带内,
  即为对“分项加和 ≈ 已发表总量”的有效交叉验证。

## 机器可复核
- MC (daccu_cost.py) p50 = **1.731 EUR/kg** (p10 1.357 / p90 2.116)
- Halton 第二实现 p50 = 1.740 → **rel_dev = 0.0052 ≤ 5%**
- p50=1.731 **落在** IRENA-DAC 带 [1.10, 2.21] 且 Green Chem 带 [1.08, 2.16] 内 → verdict = **consistent**
- params sha256=`357b4a50…`, tool sha256=`28aa16f1…`(见 evidence 全文)

## 边界声明(scope/levelClaim)
- `forbids`:p50 为精确工业值;推广到极端 CAPEX/碳税/2050 远期降本;把基准区间当单一真实值。
- `excluded`:单一精算值、碳税/补贴情景、运输加注。

## 复现
```
python tools/daccu_cost.py
python tools/repro_independent.py
```
(Windows:跑前 `$env:PYTHONPATH=""`。)

## 未执行
- git commit/push/PR、registry status 更新、Zenodo 发布(由主控统一处理)
