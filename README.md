# 機械学習のためのPyTorch入門

Jupyter Notebookでコードを動かしながら、機械学習に必要な数学とPyTorchの基礎を段階的に学ぶ講座です。

## 学習テーマ

| ディレクトリ | テーマ | 学習内容 | 進捗 |
| --- | --- | --- | --- |
| [01_tensor_basic](01_tensor_basic/) | Tensorの基礎 | Tensorの生成、shape、インデックス、スライス、reshape、unsqueeze | 第1〜3回 |
| [02_autograd](02_autograd/) | 微分と自動微分 | 微分、接線の傾き、PyTorchの自動微分、偏微分、勾配、連鎖律、計算グラフ | 第4〜8回（完了） |
| [03_optimization](03_optimization/) | 勾配降下法と最適化 | 勾配降下法、学習率、損失関数、SGD、最適化手法の比較 | 第9回まで作成済み |

※ 各ディレクトリの学習内容は、講座の進行に合わせて順次追加します。

現在は第9回「勾配降下法（Gradient Descent）」まで作成済みです。第3章「勾配降下法と最適化」を開始しました。次回は学習率を扱います。

## 実行環境

- Python 3
- PyTorch
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## ライブラリのインストール

```bash
python -m pip install torch matplotlib ipykernel
```

## 実行方法

1. このリポジトリをクローン、またはダウンロードします。
2. 必要なPythonライブラリをインストールします。
3. VS CodeでJupyter Notebook（`.ipynb`）を開きます。
4. Pythonカーネルを選択します。
5. セルを上から順番に実行します。

## 学習方針

- 数学的な原理を理解する。
- Pythonで計算し、動作を確認する。
- PyTorchの機能と数学的な原理を結びつける。
- 実際にコードを動かしながら理解を深める。

