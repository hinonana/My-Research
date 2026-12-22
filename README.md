# My-Research

## 概要
機械学習モデルのロバスト性に関する研究・実装コードを管理するリポジトリです。

敵対的サンプル（Adversarial Examples）に関する手法の理解と実装を通じて、機械学習モデルの安全性・信頼性について検討しています。

## 研究目的
機械学習モデルは、入力に微小な摂動を加えることで誤分類を引き起こされる場合があります。

本研究では、敵対的サンプルの生成手法や防御手法を実装・評価し、ノイズや外乱に対して頑健な機械学習モデルの構築を目指します。

## Contents

| File | Description |
|---|---|
| `l-bfgs.ipynb` | L-BFGS法および関連アルゴリズムの実装・検証 |

## Environment
- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- PyTorch（機械学習関連の実装で使用）

## Usage
1. 本リポジトリをCloneする
2. 必要なPythonライブラリをインストールする
3. Jupyter Notebookを起動する
4. 各Notebookを実行して実装・検証を行う

## References
- Szegedy et al., Intriguing Properties of Neural Networks
- Nocedal and Wright, Numerical Optimization

## Future Work
- 敵対的サンプル生成手法の実装
- 生成した敵対的サンプルを用いたモデルの評価
- 敵対的学習によるモデルのロバスト性向上
