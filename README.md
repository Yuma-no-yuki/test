EV3 Evolutionary Algorithm (HW6)
================================

English
--------

A small educational EA (evolutionary algorithm) that supports two problem types:
- Real‑valued optimization with a multivariate representation (vector of floats). Includes a 2‑D Rastrigin demo.
- Combinatorial energy minimization on a 1‑D lattice with an integer representation (vector of ints).

This repo contains a basic elitist (mu+mu) EA with binary tournament selection, arithmetic/one‑point crossover, and self‑adaptive mutation.

Contents
- `ev3.py`: main driver and fitness functions.
- `Population.py`: population container, selection, survivor truncation; supports min/max objective.
- `Individual.py`: multivariate real‑number individual with per‑dimension self‑adaptive `sigma`.
- `CombinatorialIndividual.py`: integer individual with self‑adaptive mutation rate `pmut` for lattice energy problem.
- `ev3_example.cfg`: legacy example config.
- `rastrigin2d_example.cfg`: real‑valued 2‑D Rastrigin example with plotting enabled.
- `energy_example.cfg`: combinatorial energy‑minimization example with plotting enabled.

Requirements
- Python 3.8+
- Packages: `pyyaml`, `matplotlib` (optional for plots)

Install
```
pip install pyyaml matplotlib
```

Run
- Real‑valued 2‑D Rastrigin (minimization):
```
python ev3.py -i rastrigin2d_example.cfg
```
- Combinatorial energy minimization (lattice):
```
python ev3.py -i energy_example.cfg
```

The program prints per‑generation stats. If plotting is enabled, images are saved (Agg backend).

Configuration
All configs are simple YAML under the `EV3:` section.

Common keys:
- `populationSize`: integer
- `generationCount`: integer
- `crossoverFraction`: float in [0,1]
- `randomSeed`: integer
- `enablePlot`: boolean (optional)
- `plotFile`: string (optional; default `ev3_results.png`)

Real‑valued (Problem #2):
- `minLimit`, `maxLimit`: bounds for each variable
- `numVariables`: dimension (e.g., `2` for 2‑D Rastrigin)
- `optMode`: `min` or `max` (Rastrigin uses `min`)

Combinatorial (Problem #1):
- `latticeLength`: `N` (number of lattice sites)
- `numParticleTypes`: `M` (number of particle types; alleles are `0..M-1`)
- `selfEnergyVector`: list `u` of length `M`
- `interactionEnergyMatrix`: `M×M` list of lists `t`

Fitness definitions
- Rastrigin (for a vector `x`): `A*n + Σ[x_i^2 − A cos(2πx_i)]`, with `A=10`.
- Lattice energy (to minimize) for sequence `s` of length `N`:
  `E = Σ_i u[s_i] + t[s_{i-1}, s_i] + t[s_i, s_{i+1}]` with boundary terms outside `[0, N-1]` treated as `0`.

Outputs
- Console: prints every individual each generation plus `Best` and `Avg` values.
- Plots (if enabled):
  - `plotFile`: best and average over generations.
  - `*_scatter.png`: final population for 2‑D real‑valued problems.

Tips
- Start with small populations and short runs to verify behavior.
- For combinatorial cases, construct tiny lattices with obvious minima to validate the energy calculation before scaling up.

中文（Chinese）
----------------

此專案是一個教學用途的演化算法（EA），支援兩種問題型態：
- 連續實數最佳化：以多變數向量（浮點數陣列）表示，提供 2‑D Rastrigin 範例。
- 組合式能量極小化：1‑D 晶格模型，以整數向量（每個位置為 0..M‑1 的型別）表示。

演算法採用菁英式（mu+mu）世代重疊、二元淘汰式交配池、實數算術交配／整數單點交配，以及自我調適（self‑adaptive）突變。

專案內容
- `ev3.py`：主程式與適應度函式。
- `Population.py`：族群容器、競賽選擇、菁英截斷；支援最小化/最大化目標。
- `Individual.py`：多變數實數個體，每維有自我調適 `sigma`。
- `CombinatorialIndividual.py`：整數個體，具有自我調適的突變率 `pmut`，用於晶格能量問題。
- `ev3_example.cfg`：舊版範例設定。
- `rastrigin2d_example.cfg`：實數 2‑D Rastrigin 範例（已開啟繪圖）。
- `energy_example.cfg`：組合式能量極小化範例（已開啟繪圖）。

需求
- Python 3.8+
- 套件：`pyyaml`、`matplotlib`（繪圖可選）

安裝
```
pip install pyyaml matplotlib
```

執行方式
- 2‑D Rastrigin（最小化）：
```
python ev3.py -i rastrigin2d_example.cfg
```
- 晶格能量極小化：
```
python ev3.py -i energy_example.cfg
```

程式會列印每一代的統計資訊；若啟用繪圖，會輸出圖片檔（使用 Agg 後端，不需 GUI）。

設定說明
所有設定皆在 `EV3:` 區塊中（YAML）。

共同參數：
- `populationSize`、`generationCount`、`crossoverFraction`、`randomSeed`
- `enablePlot`（布林，可選）、`plotFile`（字串，可選）

實數最佳化（問題二）：
- `minLimit`、`maxLimit`：每一維的上下限
- `numVariables`：維度（例：`2`）
- `optMode`：`min` 或 `max`（Rastrigin 使用 `min`）

組合式能量（問題一）：
- `latticeLength`：晶格長度 `N`
- `numParticleTypes`：粒子型別數 `M`（等同等位基因 `0..M-1`）
- `selfEnergyVector`：長度為 `M` 的自能量向量 `u`
- `interactionEnergyMatrix`：`M×M` 的交互能量矩陣 `t`

適應度定義
- Rastrigin：`A*n + Σ[x_i^2 − A cos(2πx_i)]`，`A=10`。
- 晶格能量（目標為最小化）：
  `E = Σ_i u[s_i] + t[s_{i-1}, s_i] + t[s_i, s_{i+1}]`，邊界以 0 處理。

輸出
- 主控台：每代印出所有個體，並顯示 `Best` 與 `Avg`。
- 圖檔（若啟用）：
  - `plotFile`：最佳值與平均值的世代曲線。
  - `*_scatter.png`：實數 2‑D 問題的最終族群散佈圖。

小建議
- 先用小型測試驗證正確性，再逐步擴大規模。
- 對組合式問題，可先設計小型、易於手算的例子，確認能量計算正確。

