# 課題演習A2: ポジトロニウムの寿命測定

6 回の予備実験から、ポジトロニウム (o-Ps) 寿命の本測定と pick-off 補正までを説明する学生向け資料です。
1〜6 節は検出器と回路の説明と予備実験からなり、実際に手を動かす小節だけ「2.5 予備実験2-1: …」のように予備実験の番号を付けています（`main.tex` の `\prelimsubsection{ラベル}{タイトル}` で書き、本文からは `予備実験\ref{ラベル}` で参照）。

- 1 節: 実験の紹介（Ps と QED）、先行研究（o-Ps lifetime puzzle）、オシロスコープの要点、NIM 規格、ディバイダー、ディスクリミネータ、スケーラー、計数率の距離依存性、2 台の NaI のコインシデンス、線源の放射能
- 2 節: NaI と PMT、Na-22 のガンマ線とガンマ線と物質の相互作用、コインシデンス、511 keV の角度相関、ADC を使ったエネルギー分布とコンプトン散乱
- 3 節: ADC の使い方、遅延とゲートジェネレータでゲートを作る、OR / AND、ADC のエネルギー較正
- 4 節: TDC の使い方と遅延モジュールによる時間較正
- 5 節: プラスチックシンチレータと PMT（ダークレート、遮光、アンプ、光学接着）
- 6 節: 薄いプラスチックシンチレータの検出効率と貫通率

続いて本実験のセットアップ（シリカエアロゲルの役割、配置、電子回路）、解析（TQ 補正、時間分布のフィット、pick-off 補正）、Geant4 シミュレーション、および以下の付録を含みます。

- 付録A: CAMAC 規格の概要
- 付録B: オシロスコープの基礎
- 付録C: インピーダンスの基礎
- 付録D: 計数データの統計的取り扱い (指数分布の最尤推定, χ², 誤差伝播)
- 付録E: Linux / Python / ROOT のチュートリアル（[Google Colab のノートブック](https://colab.research.google.com/drive/1d6KmkqBvPbq1af88WcErD_Msuzaky-Gc) へのリンクのみ、`appendix-tutorial.tex`）
- 付録F: 実験室マニュアル: 装置の使い方とデータ取得 (`appendix-manual.tex`)
- 付録G: 問の解答 (`appendix-answers.tex`)

本文は `main.tex`、付録E〜Gは `appendix-*.tex` (`main.tex` から `\input`)、画像や図版は `figures/` にあります。
`figures/*-a2report25b.png` は 2025 年度後期レポートの図、それ以外の解析図は 2026 年度前期のデータと
[G4Simulation_a2](https://github.com/HiggsIsBoson/G4Simulation_a2) の出力から作成したものです。

## ビルド

```sh
latexmk main.tex
```

生成物は `main.pdf` です (uplatex + dvipdfmx)。

クリーンアップする場合は以下を使います。

```sh
latexmk -C
```
