# 機械学習のためのPyTorch入門

Jupyter Notebookでコードを動かしながら、PyTorchの基礎を学ぶ講座です。

## 目次

| 回 | ノートブック | 学ぶこと |
| --- | --- | --- |
| 1 | [テンソルと shape](01_tensor_basic/01_tensor_basic.ipynb) | スカラー・ベクトル・行列を作り、各軸の長さを読む |
| 2 | [テンソルの要素を取り出す](01_tensor_basic/02_tensor_indexing.ipynb) | 要素・行・列を取り出し、インデックスとスライスで形がどう変わるか確かめる |
| 3 | [テンソルの形を変える](01_tensor_basic/03_tensor_reshape.ipynb) | `reshape()` と `-1` を試し、`unsqueeze(0)` で軸を追加する |

## 実行方法

1. このリポジトリをクローンするか、ZIPでダウンロードして展開します。
2. 使用するPython環境に `python -m pip install torch ipykernel` でPyTorchとJupyterカーネルをインストールします。
3. VS CodeのJupyter拡張機能でノートブックを開き、手順2のPython環境をカーネルに選びます。
4. コードセルを上から順に実行します。第1〜3回はCPUで実行できます。
