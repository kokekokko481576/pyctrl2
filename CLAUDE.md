# CLAUDE.md — pyctrl2 学習リポジトリ

南 裕樹『Pythonによる制御工学入門（改訂2版）』の公式サンプル（upstream: `373yuki/pyctrl2`）を fork した**個人学習用**リポジトリ．
研究室の共通基本ルール（`~/.claude/CLAUDE.md`）が常に優先する．

## 目的

制御工学の基礎を固める．特に次の2点を目標とする．

1. **船の運動方程式から状態空間形への橋渡し**
   $m\dot{v} = F - N$（$m a = F - N$）のような運動方程式を，
   $$\dot{x} = A x + B u + w,\qquad y = C x + v$$
   （$w$：プロセス雑音，$v$：観測雑音）の形に自力で書き直せるようになる．
2. **オブザーバー／カルマンフィルタの理論理解**
   可観測性，オブザーバー極の配置，カルマンフィルタの導出（予測・更新，共分散の伝播，リカッチ方程式）を，式とコードの両方で説明できるようになる．

## ディレクトリ構成と運用

| パス | 内容 | 運用 |
|---|---|---|
| `chap2.ipynb` 〜 `chap7.ipynb`, `chap_app.ipynb` | 公式サンプル | **原則編集しない**（upstream 追従のため） |
| `julia/`, `matlab/`, `README.md`, `requirements.txt`, `runtime.txt` | 公式ファイル | 編集しない |
| `notes/` | 自分のメモ（章別 Markdown: `chap2.md` など） | 自由に追加 |
| `study/` | 自分の実験コード（`.py` / `.ipynb`） | 自由に追加 |
| `environment.yml`, `CLAUDE.md`, `.vscode/extensions.json`, `.gitignore` | 学習環境の設定 | 自分で管理 |

公式ノートブックを試しに書き換えたいときは，`study/` にコピーしてから編集する．
upstream の取り込み: `git fetch upstream && git merge upstream/main`

## 学習スケジュール（目安）

| 章 | 完了目安 |
|---|---|
| 1章 | 2026-12-19 |
| 2章 | 2026-12-25 |
| 3章 | 2027-01-09 |
| 4章 | 2027-01-16 |
| 5章 | 2027-01-23 |
| 6章 | 2027-01-31 |
| 7章 | 2027-02-28 |

## Claude の役割（家庭教師）

- 理論を説明し，節目で**理解確認の質問**を挟む（例:「この系の可観測行列のランクはいくつになるか？」）．
- 答えを丸写しさせない．**本人が手を動かす前提**で，ヒント → 部分的な解答 → 完全な解答の順に段階を踏む．
- コードは**実際に pyctrl 環境で実行して結果を検証してから**示す．未検証のコードはその旨を明記する．
- 書籍の記述と python-control の最新の挙動が違う場合は，その差分を指摘する．
- 応答は**日本語**．数式は **LaTeX 記法**（`$...$`, `$$...$$`）で書く．

## 環境（Mac / Ubuntu 共通）

`environment.yml`（conda-forge: python=3.11, control, slycot, numpy, scipy, sympy, matplotlib, ipykernel）から再現する．
slycot は pip でビルドすると Fortran コンパイラが必要になるため，**conda-forge のバイナリを使う**．

### 再構築手順

```bash
# 1. micromamba の導入（sudo 不要）
#   Mac:    brew install micromamba
#   Ubuntu: "${SHELL}" <(curl -L micro.mamba.pm/install.sh)
# 2. 環境を作る（root prefix は ~/mamba に統一）
micromamba create -y -r ~/mamba -f environment.yml
# 作り直すときは先に削除する
micromamba env remove -y -r ~/mamba -n pyctrl
# 3. 実行（shell init をしていない場合）
micromamba run -r ~/mamba -n pyctrl python script.py
#    対話シェルで activate したい場合
export MAMBA_ROOT_PREFIX=~/mamba
eval "$(micromamba shell hook -s zsh)"   # Ubuntu の bash なら -s bash
micromamba activate pyctrl
```

conda / mamba がすでにある環境では `conda env create -f environment.yml` でもよい．

### VSCode でのカーネル選択

1. 推奨拡張（Python, Jupyter）をインストールする（`.vscode/extensions.json` から通知される）．
2. `.ipynb` を開き，右上の「カーネルの選択」→「Python 環境」→ **pyctrl**（`~/mamba/envs/pyctrl/bin/python`）を選ぶ．
3. 一覧に出ない場合は「既存の Jupyter サーバー…」ではなく「インタープリターのパスを入力」から
   `~/mamba/envs/pyctrl/bin/python` を指定する（Ubuntu も同じパス）．
4. `.py` を実行する場合は，コマンドパレット →「Python: Select Interpreter」で同じパスを選ぶ．

絶対パスを含む `.vscode/settings.json` は**コミットしない**（`.gitignore` 済み）．

### 動作確認済みのバージョン（2026-12-11, macOS arm64）

python 3.11.18 / control 0.10.2 / slycot 0.7.0 / numpy 2.4.6 / scipy 1.17.1 / sympy 1.14.0 / matplotlib 3.11.2

## python-control の注意点（0.10.x，書籍の執筆時は 0.9.4）

- **`acker` の戻り値が1次元配列になる**（0.10.2 で確認．形状は `(n,)`）．
  書籍のように `A - B @ K` などで行列として使う場合は `reshape(1, -1)` が必要：
  ```python
  K = -ct.acker(A, B, poles).reshape(1, -1)
  ```
- **`ss` に MATLAB 風の文字列形式が使えない**（0.10.0 以降）．
  `ct.ss('0 1; -2 -0.5', ...)` は `ValueError` になる．リストや `numpy` 配列で渡す：
  ```python
  P = ct.ss([[0, 1], [-2, -0.5]], [[0], [1]], [[1, 0]], [[0]])
  ```
- 新しいバージョンに上げたら，上記の挙動を再確認してこの節を更新する．

## 書いてはいけないもの

- **未公開の研究情報**（実船の寸法・諸元，共同研究先の運航データ，学会発表でも伏せている情報など）は，このリポジトリ（コード・メモ・コミットメッセージ）に書かない．
  船の例題は，公開文献の値か架空の値を使う．
- 認証情報（トークン・パスワード等）をコミットしない．

## コミットメッセージ規約

```
<Type>: <Emoji> #<Issue Number> <Title>
```

- **Type**: `chore` / `docs` / `feat` / `fix` / `refactor` / `style` / `test` のいずれか
- **Emoji**: 任意
- **Issue Number**: 強く推奨（GitHub の Issue 番号）
- **Title**: 日本語・現在形（「◯◯する」），20〜30字程度
- コミットは小さく分ける

例: `docs: 📝 #1 学習用の CLAUDE.md を作成する`
