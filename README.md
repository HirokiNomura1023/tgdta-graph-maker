# TG-DTA グラフメーカー

TG-DTA の測定データ（CSV・TXT・Excel）を読み込んで、TG／DTG／DTA のグラフ作成と CO<sub>2</sub>-TPD の塩基量計算までブラウザだけで行うツール。インストール不要で、`index.html` を開けば動く。

## できること

- **読み込み**：CSV・TSV・TXT・DAT・xlsx・xls（複数ファイル可）。文字コード（UTF-8／Shift_JIS）は自動判定。
  装置の ASCII 出力（TPASCII2 形式、`#GD` 行がデータ）は区間（昇温・保持・降温）・試料重量・雰囲気も読み取る。
- **2 種類の図**
  - CO<sub>2</sub>-TPD：最後の昇温で、温度が開始温度（初期値 30 ℃）を超えた点からの脱離区間を温度軸で表示
  - 全体：全工程を時間軸で表示（TG・DTA・温度プログラム）
- **軸**：横軸（温度／時間）と縦軸（TG・DTG・DTA・温度・未割り当ての列）を自由に選択。各軸の最小・最大を指定可。
- **表示**：上下分割／重ね（最大 4 軸）、カラー／白黒、マーカー、凡例はデータと重ならない位置に自動配置、化学式（CO2 → CO<sub>2</sub>）の自動下付き。
- **CO<sub>2</sub>-TPD 塩基量**：弱（〜200 ℃）・中（200〜400 ℃）・強（400 ℃〜）の脱離量 [mmol g-cat<sup>−1</sup>]。
  境界温度・モル質量・g-cat の基準（仕込み重量／前処理後／TPD 終了時）を変更可。
- **出力**：Excel（図・表・全データ・条件）、PDF（ベクター）、PowerPoint（図 2 枚＋表 2 枚）、CSV、PNG、SVG。

## 使い方

1. `index.html` をブラウザで開く（または GitHub Pages で公開した URL を開く）。
2. 左上の「データ読み込み」にファイルをドロップする。
3. 上部のボタンで「CO<sub>2</sub>-TPD」と「全体」を切り替え、左の「表示／軸／処理／ラベル」タブで調整する。
4. グラフ上の「出力」ボタンで保存する。

読み込んだデータと設定はブラウザ内（IndexedDB・localStorage）に保存され、次回開いたときに復元される。外部には送信しない。

## 計算方法（CO<sub>2</sub>-TPD）

- 脱離量 [mmol g-cat<sup>−1</sup>] = Δm [mg] ÷ M [g mol<sup>−1</sup>] ÷ 基準質量 [g]
- TG が % 表示の場合は、試料重量に対する変化率とみなして Δm = ΔTG [%] × 試料重量 [mg] ÷ 100
- 各温度での TG は線形補間。浮力・ブランク補正は行っていない。

## GitHub Pages で公開する場合

リポジトリの Settings → Pages → Branch を `main`／`/ (root)` にすると、`https://<ユーザー名>.github.io/<リポジトリ名>/` で使える。

## 構成

| ファイル | 内容 |
|---|---|
| `index.html` | ツール本体（HTML・CSS・JavaScript を 1 ファイルに収録） |
| `fonts/Tinos-Regular.ttf` | PDF 出力用の英数字フォント（Times New Roman 互換） |
| `fonts/NotoSansJP-Regular.ttf` | PDF 出力用の日本語フォント |
| `fonts/*-LICENSE.txt` | フォントのライセンス（SIL Open Font License 1.1） |

グラフ描画などのライブラリ（Plotly.js、SheetJS、ExcelJS、jsPDF、svg2pdf.js、PptxGenJS）は CDN から読み込むため、利用時はインターネット接続が必要。
