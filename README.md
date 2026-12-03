# PET Rocket Simulator

ペットボトルロケットの設計と学習を支援する、ブラウザで動くシミュレーターです。

A browser-based simulator for designing and learning about water rockets.

## シミュレーターを開く / Open the simulator

### [▶ シミュレーターを開く / Launch Simulator](https://kouyouman.github.io/PET_rocket-sim/)

インストールやGitHubへのログインは不要です。上のリンクから利用できます。

No installation or GitHub account is required. Open the link above to get started.

## 主な機能 / Features

- **静安定性の計算**：機体寸法・重量・フィン形状・水量から、重心・空力中心・静安定余裕を計算します。目標の静安定余裕に必要なバラスト量も確認できます。
- **3D表示**：設計したロケットの形状と、重心・空力中心の位置を確認できます。
- **パラシュートの設計**：機体重量と目標降下速度から、必要なパラシュート寸法を計算します。
- **飛行シミュレーション**：水ロケットの圧力・水量・ノズル径・打ち上げ角度などを設定して、飛行を計算します。

English:

- **Static stability**: Calculate the center of gravity, center of pressure, static margin, and ballast needed for a target static margin.
- **3D visualization**: View the rocket geometry and the locations of its centers of gravity and pressure.
- **Parachute sizing**: Estimate parachute dimensions from rocket mass and target descent speed.
- **Flight simulation**: Simulate water-rocket flight with adjustable pressure, water volume, nozzle diameter, launch angle, and other parameters.

## 使い方 / Getting started

1. 上のリンクからシミュレーターを開き、モードとロケット種別を選びます。
2. 機体の寸法・重量と、フィン形状などを入力します。
3. 重心・空力中心・静安定余裕を確認し、設計を調整します。
4. パラシュートや飛行の計算へ進みます。水素ロケットの飛行計算は未対応です。

English:

1. Open the simulator and select a mode and rocket type.
2. Enter the rocket dimensions, component masses, and fin geometry.
3. Review the center of gravity, center of pressure, and static margin, then adjust the design.
4. Continue to parachute sizing or flight simulation. Hydrogen-rocket flight simulation is not supported.

## 計算モデルについて / Calculation model

PETモードの静安定計算では、旧iOS版と同じく、水の重心を胴体中央に置く簡略モデルを採用しています。ノーズ位置の係数には2/3を使用しています。計算値はモデルに基づく推定値です。

For PET-mode static stability, a simplified model places the water's center of gravity at the midpoint of the body, following the earlier iOS model. The nose-position coefficient remains 2/3. Results are model-based estimates.

## ローカルで実行する / Run locally

リポジトリを取得し、そのフォルダで以下を実行します。Node.js・npmとPython 3が必要です。

Download or clone the repository, then run the following command from its root directory. Node.js, npm, and Python 3 are required for these commands.

```sh
npm run serve
```

ブラウザで [http://localhost:8000](http://localhost:8000) を開きます。

Open [http://localhost:8000](http://localhost:8000) in your browser.

テストの実行 / Run tests:

```sh
npm test
```

## 開発者 / Developer

[kouyouman](https://github.com/kouyouman)
