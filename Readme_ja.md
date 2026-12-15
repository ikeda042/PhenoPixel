# PhenoPixel

[English](README.md) · [クイックスタート](#クイックスタート) · [操作手順](#操作手順) · [手法](#手法)

PhenoPixel は、顕微鏡の ND2 ファイルから細胞を抽出し、ラベルの修正、蛍光画像の観察、細胞集団の比較を行うための FastAPI / React アプリです。タイムラプス画像は専用の **Mother Machine** 画面で扱います。

![細胞 F7C3 の表示を Replot、蛍光の重ね合わせ、Phenotype map などに切り替える様子](docs/screen-records/cells.gif)

**画面例** · [単一細胞の表示](#単一細胞の表示) · [一括ラベル変更](#4-annotation) · [ヒートマップと Map256](#ヒートマップと-map256) · [集団の比較](#細胞集団の比較) · [GFP スポット](#gfp-spot-localization) · [サンプル CSV で試す Graph Engine](#6-graph-engine) · [マスクの作成](#mother-machine)

## 操作手順

**Home** には **Single-cell analysis** と **Mother Machine** の 2 つの入口があります。どちらにも **Cell Extraction** がありますが、ND2 ファイルとデータベースの保存先は別々です。

**ND2 ファイルなしで試す場合**は、**Single-cell analysis → Database Console** を開き、同梱の `test_database.db` の行で **Access** を選びます。以下の蛍光 2 チャンネルの画面例には、[参照データ](backend/autoannotation/testdata/autoannotation_testdata.db)に含まれる `microscope_data.db` 由来の細胞を使っています。

![Home の Single-cell analysis、Mother Machine、Resources、Activity](docs/screenshots/home.png)

**Resources** からは **File Manager**、**Documentation**、**GitHub** を開けます。Home を開くと、バックエンドに `git pull --ff-only` をリクエストします。ヘッダーの **Update** も同じ更新を実行し、成功するとページを再読み込みします。

### 1. ND2 Files

**Single-cell analysis → Cell Extraction** を開き、**Upload ND2** からファイルをアップロードします。ファイル名で検索し、対象の行で操作を選びます。

- **Metadata** でチャンネル構成などの撮影情報を確認します。
- **ND2 viewer** でフレームを確認し、指定した範囲を PNG で保存できます。
- **Extract cells** で抽出設定に進みます。

![ND2 Files の検索欄、アップロードボタン、ファイルごとの操作](docs/screenshots/nd2manager1.png)

ND2 ファイル一覧と抽出ジョブの応答には、画面例用のテストデータを使っています。プレビューと細胞画像は保存済みのデータを現行のフロントエンドで表示したものです。

### 2. Cell Extraction

**Extraction Settings** で次の項目を確認し、**Extract Cells** を押します。

| 設定 | 操作と初期値 |
| --- | --- |
| **Large Image Split** | 初期値は **Auto (metadata)**。手動で分割する場合は **Manual** を選び、**Columns (X)** と **Rows (Y)** を指定します。初期値は 4 列 × 4 行です。分割しない場合は **No split** を選びます。 |
| **Mode** | メタデータからチャンネル数を推定し、判定できない場合は **Dual Layer** になります。2 チャンネルの順序が逆の場合は **Dual Layer (Reversed)** を選びます。**Single Layer**、**Triple Layer**、**Quad Layer** にも対応しています。 |
| **Objective** | 初期値は **100x**（0.065 µm/px）。**60x**（0.108 µm/px）も選べます。 |
| **Param1** | 輪郭検出に使う Canny のしきい値です。初期値は `130` です。 |
| **Image Size** | 細胞ごとに切り出す画像の一辺です。初期値は `200` px です。 |
| **Auto Annotation** | 初期状態ではオンです。抽出時に単一細胞の候補を `1`、それ以外を `N/A` に分類します。[判定方法](#自動アノテーション)も参照してください。 |

![ND2 ファイルの選択、抽出設定、フレームごとの輪郭の確認](docs/screen-records/cell-extraction.preview.gif)

[自動アノテーションのプレビュー](docs/screenshots/cell_extraction2.png)は **Close** で閉じられます。[抽出後の画面](docs/screenshots/cell_extraction3.png)では **Extraction Preview** のスライダーを動かし、複数のフレームで緑色の輪郭を確認します。輪郭が合わない場合は[抽出設定](docs/screenshots/cell_extraction1.png)を調整し、**Re-extract** を押します。

> [!IMPORTANT]
> **Go to annotation** を押すと、サーバー上の元の ND2 ファイルを削除してから Annotation に移動します。アップロードしたファイルを残す場合は、**Go to database** を選び、データベース一覧から **Annotation** を開いてください。抽出しただけでは元ファイルは削除されません。

### 3. Database Console

Home の **Database Console** から **Databases** を開きます。手元の `.db` は **Upload DB** で追加できます。保存するときは、1 件なら行のダウンロードアイコン、複数ならチェックを入れて **Download ZIP** を使います。

同梱の `test_database.db` には **Protected** と表示され、削除、名前変更、アップロードによる上書きが制限されます。ラベルや輪郭の変更は保存されます。

![Databases の各行にある Access、Annotation、Bulk-engine と保護されたサンプル DB](docs/screenshots/database_manager1.png)

| 行のボタン | 移動先 | できること |
| --- | --- | --- |
| **Access** | Cells | 細胞を 1 つずつ表示し、画像と測定値を確認します。 |
| **Annotation** | Annotation | サムネイルを見ながら複数の細胞のラベルを修正します。 |
| **Bulk-engine** | Bulk Engine | ラベル別に集計し、複数のデータベースを比較します。 |

#### Cells

**Label Filter** で対象を絞り、**Previous**、**Next** またはスライダーで細胞を切り替えます。**Manual label** の変更はすぐに保存されます。入力欄や選択メニューにフォーカスがないときは、**Enter** で次へ、**Space** で前へ移動し、**N**、**1**、**2**、**3** でそれぞれ `N/A`、`1`、`2`、`3` に変更できます。

![Cells の PH、FLUO1、FLUO2 と、初期表示の Replot](docs/screenshots/database_manager2.png)

**Contour** は輪郭、**Scale** はスケールバーの表示を切り替えます。蛍光の初期色は FLUO1 が緑、FLUO2 がマゼンタです。**Gain** と **Optical boost** は表示のみに作用します。**Elastic contour** は変更した輪郭をデータベースに保存します。**Apply** は表示中の 1 細胞、**Apply bulk** は **Label Filter** に一致する全細胞が対象です。

**Function Panel → Draw mode** で表示を切り替えます。表のリンクから、同じ細胞 `F7C3` の画面例を比較できます。

| Draw mode | 表示内容と操作 |
| --- | --- |
| [Contour](docs/screenshots/cell-contour.png) | 保存されている細胞の輪郭を表示します。 |
| [Replot](docs/screenshots/database_manager2.png) | 長軸をそろえて画像を再描画します。**Mesh** で中心線に直交する線を表示できます。 |
| [e-means (spatial)](docs/screenshots/e-means-spatial.png) | **Clusters** に 1〜64 を指定し、**Calc** で細胞内の画素を座標に基づいて分類します。 |
| [e-means spots](docs/screenshots/e-means-spots.png) | FLUO1 または FLUO2 の蛍光スポットを検出します。 |
| [Phenotype map](docs/screenshots/database_manager3.png) | チャンネル、集団のラベル、横軸と縦軸を選びます。表示中の細胞は赤い点で示されます。 |
| [Overlay](docs/screenshots/cell-overlay.png) | 輪郭内の蛍光を位相差画像（PH）に重ねます。 |
| [Overlay Raw](docs/screenshots/database_manager4.png) | 輪郭の外側も含めて蛍光を PH に重ねます。 |
| [Overlay Fluo](docs/screenshots/database_manager5.png) | 黒い背景に蛍光チャンネルだけを重ねます。 |
| [Heatmap](docs/screenshots/database_manager6.png) | 中心線に沿った蛍光強度をヒートマップで表示します。 |
| [Map 256](docs/screenshots/database_manager7.png) | 細胞の曲がりを補正した画像を 1024 × 256 px にそろえ、Jet 表示と並べます。 |
| [Map Raw](docs/screenshots/cell-map-raw.png) | 同じ座標変換の結果を元の解像度で表示します。 |
| [Distribution](docs/screenshots/database_manager8.png) | 選んだチャンネルの輪郭内の輝度をヒストグラムで表示します。 |

#### 単一細胞の表示

`F7C3` のチャンネルを切り替えて、明るい部分がどこにあるかを見比べます。**Replot** では細胞を横切るメッシュを確認できます。**Map 256** では細胞の曲がりを補正し、長軸に沿った同じ位置で両チャンネルの蛍光を比較できます。

| Replot · PH、FLUO1、FLUO2、Overlay | Map 256 · FLUO1、FLUO2、Overlay |
| --- | --- |
| ![F7C3 のメッシュを表示したままチャンネルを切り替える](docs/screen-records/replot-channels.gif) | ![F7C3 の各チャンネルと重ね合わせをグレースケールと Jet で比較](docs/screen-records/map256-channels.gif) |

#### e-means によるスポット検出

**e-means spots** ではチャンネルを選び、**Auto** のまま **Calc** を押すと、細胞ごとに検出条件を決めます。**Manual** では **Min σ**、**Max σ**、**Min SNR** を調整できます。どちらも上限は 1 細胞あたり 10 個で、検出数が 0 個の場合もあります。緑の十字は中心、楕円は半値全幅（FWHM）を示します。

**e-means (spatial)** では、細胞内の画素を何グループに分けるかを指定します。**e-means spots** で同じ細胞を **Auto** で解析すると、検出数は FLUO1 で 0 個、[FLUO2](docs/screenshots/e-means-spots.png) で 3 個になります。

| e-means (spatial) · クラスタ数を 2 から 5 に変更 | e-means spots · FLUO1 と FLUO2 を比較 |
| --- | --- |
| ![F7C3 の画素を 2、3、4、5 グループに分けた結果](docs/screen-records/spatial-clusters.gif) | ![Auto で FLUO1 は 0 個、FLUO2 は 3 個のスポットを検出](docs/screen-records/spot-channels.gif) |

### 4. Annotation

データベース一覧の **Annotation** を開くと、左に `N/A`、右に選択中のラベルの細胞が並びます。右側では `1`（初期値）、`2`、`3` を選べます。

- **1 細胞ずつ変更する場合**は、サムネイルをクリックします。反対側のパネルへ移り、すぐに保存されます。[変更前](docs/screenshots/annotation1.png)と[1 回クリックした後](docs/screenshots/annotation2.png)で、左右の細胞数が変わります。
- **複数の細胞を変更する場合**は、**Shift** を押したまま対象のサムネイルにポインターを重ねていきます。**Shift** を離し、青枠の細胞を確認して **Apply (n)** を押すと、それぞれ反対側に移ります。

`test_database.db` のコピーで [3 細胞を選択](docs/screenshots/annotation3.png)し、**Apply (3)** を押すと、ラベル 1 は 92 から 89 細胞に減り、`N/A` は 139 から 142 細胞に増えます。

![Shift でサムネイルを 3 枚選び、一括変更すると左右の細胞数が変わる様子](docs/screen-records/annotation-batch.gif)

### 5. Bulk Engine

Annotation またはデータベース一覧で **Bulk-engine** を押します。[初期画面](docs/screenshots/bulk1.png)では **Analysis mode** を選び、**Parameter settings** の **Manual label** を確認します。

左側の **Preview panel** でラベルやチャンネルを切り替えても、右側の解析条件は変わりません。左側の **Export** は、選択した細胞を並べた画像を PNG で保存します。

初期表示の **Cell length** で **Calc length** を押すと[箱ひげ図と確率密度曲線](docs/screenshots/bulk2.png)が表示されます。蛍光の分布を見る場合は **Heatmap** を選び、ラベルとチャンネルを指定して **Bulk heatmap** を押します。

![左に PH のプレビュー、右にラベル 1 の FLUO1 ヒートマップを表示した Bulk Engine](docs/screenshots/bulk4.png)

| Analysis mode | 解析内容と出力 |
| --- | --- |
| [Phenotype map](docs/screenshots/bulk3.png) | 細胞の形状、輝度、蛍光局在の指標を 1 つまたは複数のデータベースで比較します。 |
| [GFP spot localization](docs/screenshots/gfp-spot-localization.png) | 細胞内の相対座標でスポットの位置を比較し、スポット別・細胞別の CSV とマップの SVG を出力します。 |
| [Cell length](docs/screenshots/bulk2.png) | 主軸方向の細胞長（px）を測定します。 |
| [Cell width](docs/screenshots/bulk-cell-width.png) | 細胞幅の平均値と中央値（px）を出力します。 |
| [Cell area](docs/screenshots/bulk-cell-area.png) | 輪郭内の面積（px²）を測定します。 |
| [Normalized median](docs/screenshots/bulk-normalized-median.png) | 細胞ごとの輝度の中央値を最大値で正規化します。 |
| [FITC aggregation ratio](docs/screenshots/bulk-fitc-aggregation.png) | **Threshold**（0〜1、初期値 `0.7414`）を指定し、**Calc ratio** で正規化中央値がしきい値未満の細胞の割合を表示します。 |
| [Entropy](docs/screenshots/bulk-entropy.png) | メニューに表示されますが、現行バックエンドにはこのモードの計算・出力用 API がありません。蛍光のエントロピーは **Phenotype map** の軸で **Intensity entropy** を選ぶと確認できます。 |
| [Heatmap](docs/screenshots/bulk4.png) | ベクトルの CSV / JSON 出力、**Bulk heatmap**、**Heatmap (rel)**、**HU Separation** を利用できます。 |
| [Contours](docs/screenshots/bulk5.png) | **Generate contours** で整列した輪郭を一覧表示し、**Export JSON** で座標を保存します。 |
| [Map256](docs/screenshots/bulk-map256.png) | **Generate map256** で細胞ごとの画像を帯状に並べ、**Map256 (contour)** で集団の等高線図を描きます。 |
| [Raw data](docs/screenshots/bulk-raw-data.png) | 輪郭内の生の画素値を CSV または JSON で出力します。 |

#### ヒートマップと Map256

以下の例では、`microscope_data.db` のラベル 1 の 198 細胞を使います。ヒートマップの 1 列が 1 細胞に対応し、FLUO1 の輝度を細胞ごとに正規化して色で示します。**Bulk heatmap** では細胞長（px）の順に並びます。**Heatmap (rel)** では長軸に沿った相対位置をそろえ、輝度プロファイルの合計値の順に並びます。左右の図で同じ列番号が同じ細胞を表すとは限りません。

| Bulk heatmap · 細胞長（px） | Heatmap (rel) · 細胞内の相対位置 |
| --- | --- |
| ![中心をそろえて左から長い順に細胞を並べたヒートマップ](docs/screenshots/heatmap-absolute.png) | ![同じ細胞の FLUO1 を共通の長さにそろえたヒートマップ](docs/screenshots/heatmap-relative.png) |

<details>
<summary>Map256 で 1 細胞ずつの蛍光と集団の平均をチャンネル別に比較する</summary>

**Generate map256** では、曲がりを補正した細胞を縦向きに並べます。上段は先頭 6 細胞です。下段の **Map256 (contour)** は、上下・左右に反転した画像も含めて集団全体の平均を取った等高線図です。カラーバーの目盛りはチャンネルごとに異なります。細胞の形は[輪郭の一覧](docs/screenshots/contours-grid.png)で確認できます。

| FLUO1 | FLUO2 |
| --- | --- |
| ![明るい領域が広がる FLUO1 の先頭 6 細胞](docs/screenshots/map256-strip-fluo1.png) | ![局所的に明るいスポットが見える FLUO2 の先頭 6 細胞](docs/screenshots/map256-strip-fluo2.png) |
| ![中央付近の平均輝度が高い FLUO1 の等高線図](docs/screenshots/map256-contour-fluo1.png) | ![両端付近に明るい領域がある FLUO2 の等高線図](docs/screenshots/map256-contour-fluo2.png) |

</details>

<details>
<summary>HU Separation で蛍光強度の曲線を見比べる</summary>

**Heatmap** で **HU Separation** を押します。灰色の帯は中心から左右に 15% ずつの範囲です。この例では FLUO1 の曲線のうち、帯の中に深さの条件を満たす極小点がある 16.7% が左に、残りが右に表示されます。

![HU Separation で曲線の極大点を赤、極小点を青で表示](docs/screenshots/heatmap-separation.png)

</details>

<details>
<summary>FITC のしきい値を動かし、正規化中央値の分布と照らし合わせる</summary>

FLUO1 で **Normalized median → Calc median** を実行します。箱ひげ図に重ねた各点が 1 細胞に対応します。**FITC aggregation ratio** に切り替え、**Threshold** を変更するたびに **Calc ratio** を押します。ここではしきい値を 0.30 から 0.50 に上げると、しきい値未満の細胞の割合が 0.490 から 0.848 に増えます。

| Normalized median | FITC aggregation ratio |
| --- | --- |
| ![ラベル 1 の細胞ごとの正規化中央値の分布](docs/screenshots/median-panel.png) | ![しきい値を 0.20 から 0.7414 まで 5 段階で変えて割合を再計算](docs/screen-records/fitc-threshold.gif) |

</details>

#### 細胞集団の比較

**Phenotype map** と **GFP spot localization** は画面全体を使い、各モード内でラベルを選びます。

**Phenotype map** では **Compare databases** で対象にチェックを入れ、**Apply databases (n)** を押します。共通の蛍光チャンネルと背景補正を選び、両軸と **Color by** を設定します。軸には 8 種類の局在指標、正規化中央値、4 種類の形状指標を使えます。

点をクリックすると細胞の画像と測定値が表示されます。散布図の余白からドラッグすると矩形範囲を選択でき、Shift を押しながら点をクリックすると選択を切り替えられます。**Open Cell Viewer** で細胞を開き、**Export selected CSV** で測定値を、**Export selection JSON** で解析条件を含む結果を保存できます。

下の例では 2 つのデータベースからラベル 1 の 290 細胞を表示し、そのうち 57 細胞を矩形で選んで **Zoom to selection** で拡大します。右側には `F0C2` の PH と FLUO1 が表示されます。

![Phenotype map で範囲をドラッグし、選択した 57 細胞を拡大](docs/screen-records/phenotype-zoom.gif)

<details>
<summary>選択した細胞の画像を確認し、3 種類の散布図で F7C3 の位置を追う</summary>

**Selected cells** のサムネイルを押すと、元のデータベース名、画像、測定値を確認できます。CSV と JSON の出力対象は選択した 57 細胞すべてです。

![選択した細胞のサムネイル一覧と CSV・JSON の出力ボタン](docs/screenshots/phenotype-selection.png)

[散布図全体](docs/screenshots/bulk3.png)で `F7C3` を選択し、**Concentration × poles**、**Poles × midcell**、**Spread × offset** の順に軸を切り替えると、同じ細胞がそれぞれの散布図でどこに位置するかを確認できます。

![右に F7C3 の詳細を表示したまま 3 種類のプリセットを切り替える](docs/screen-records/phenotype-presets.gif)

</details>

**Compare database distributions** の **Distribution metric** を選ぶと、累積分布、中央値、四分位数を比較できます。**Export database summary CSV** は、散布図の選択範囲にかかわらず、指定ラベルに一致する集団全体を対象にします。

<details>
<summary>輝度のエントロピー、極への集積、細胞長、面積の分布を比較する</summary>

[Cell length (px)](docs/screenshots/phenotype-length.png) を選んだときの中央値は、`microscope_data.db`（198 細胞）で 58.95 px、`test_database.db`（92 細胞）で 66.91 px です。累積分布はデータベースごとに最大値で 1 に達します。

![指標を切り替えると累積分布と四分位数が更新される様子](docs/screen-records/phenotype-distributions.gif)

</details>

#### GFP spot localization

**Spot manual label** と **GFP channel** を選び、**Calc** を押します。`microscope_data.db` の FLUO2 では、ラベル 1 の 198 細胞のうち 185 細胞から計 373 個のスポットを検出しました。

- **Position axis** では、最も近い極からの距離と長軸全体での位置を切り替えます。長軸表示の左右の端に極性の区別はありません。
- **Distribution measure** の **Cells with a spot (%)** では、同じ区間にスポットが複数あっても 1 細胞として数えます。**Spot count** ではスポットを 1 個ずつ数えます。

![最寄りの極からの距離を長軸全体での位置に切り替え、細胞の割合とスポット数を比較](docs/screen-records/spot-positions.gif)

<details>
<summary>個別の細胞画像と照合する、または FLUO1 の少数例を見る</summary>

ヒストグラムの下で細胞の行を選ぶと、PH と蛍光画像が表示されます。**Open cell viewer** を押すと、ほかの描画モードでも確認できます。

![F15C1 の行を選択し、スポットの位置と PH・FLUO2 画像を確認](docs/screenshots/spot-detail.png)

[FLUO1 の例](docs/screenshots/gfp-spot-localization.png)では、`260218_SK326_Gen_90min.db` のラベル 1 の先頭 40 細胞から 77 個のスポットを検出しています。

</details>

### 6. Graph Engine

**Bulk Engine → Heatmap → Export CSV** でベクトルを保存します。**Home → Single-cell analysis → Graph Engine** を開き、**Select CSV files** で 1 つ以上の CSV を選んで **Analyze** を押します。**HU aggregation ratio** では平均細胞長、ヒートマップ、分布を確認できます。**Nagg Rate** を計算するには **Select control CSV** で対照ファイルも指定します。対照を省略すると、この欄は `-` になります。

**ND2 ファイルなしで試す場合**は、以下のラベル 1 の CSV を GitHub の **Download raw file** からダウンロードするか、リポジトリの `docs/examples/` にあるファイルを使います。

| ヒートマップの CSV | 出力元 | 細胞数 |
| --- | --- | ---: |
| [reference-fluo1.csv](docs/examples/reference-fluo1.csv) | `microscope_data.db` · FLUO1 | 198 |
| [reference-fluo2.csv](docs/examples/reference-fluo2.csv) | `microscope_data.db` · FLUO2 | 198 |
| [test-fluo1.csv](docs/examples/test-fluo1.csv) | `test_database.db` · FLUO1 | 92 |

1. 3 ファイルをすべて選び、**Analyze** を押します。参照データの 2 行は平均細胞長がともに 3.93 µm で、蛍光の分布は異なります。
2. **Select control CSV** で `reference-fluo1.csv` をもう一度選び、**Analyze** を押します。各行の **Nagg Rate** に割合が表示されます。

ここでの対照ファイルの指定は操作例です。実験データを比較するときは、試料と蛍光チャンネルに合った対照を選んでください。

![Graph Engine で 3 件の CSV を解析し、対照を追加して再計算](docs/screen-records/graph-control.gif)

静止画 · [1 ファイル、対照なし](docs/screenshots/graph-engine.png) · [3 ファイル、対照あり](docs/screenshots/graph-multiple.png)

### Mother Machine

タイムラプス画像を扱う場合は **Home → Mother Machine** から始めます。

- **Cell Extraction** では **Upload ND2 → Extract cells** の順に進み、**Iteration number** を確認して **Extract** を押します。抽出済みのファイルは **Review cells** から視野、チャンネル、時刻を切り替えて確認できます。
- **Databases** では抽出結果の確認と SQLite ファイルのダウンロードができます。
- **Create dataset** では教師データ用のマスクを手作業で修正し、途中から再開できます。対応するチャンネル配置と保存内容は [Mother Machine のガイド](backend/app/mother_machine/README.md)を参照してください。

![Mother Machine 専用の ND2 一覧と Extract cells、Review cells、Re-extract](docs/screenshots/mother-machine.png)

**Create dataset** の [Existing teaching datasets](docs/screenshots/mother-datasets.png) で **Resume** を押します。**Trace** を選んで細胞の周囲を順にクリックし、**Finish contour** または **Enter** で輪郭を閉じます。色付きのマスクを確認して **Confirm & Next** を押します。最後のフレームまで確認すると、**Download SQLite** から教師データを保存できます。

この編集デモには、保存済みの `F7C3` の PH 画像から作った 1 フレームの練習用データを使い、元の輪郭に沿って点を打っています。

![F7C3 の輪郭をなぞり、マスクを確定して Download SQLite が表示されるまで](docs/screen-records/mother-machine-trace.gif)

### 出力例

以下は `microscope_data.db` のラベル 1 の細胞を並べた例です。1 枚目は表示色を FLUO1 がマゼンタ、FLUO2 が緑になるよう変更し、スケールバーを非表示にして細胞ごとに表示輝度を調整しています。2 枚目は Replot の画像です。

![ラベル 1 の細胞の蛍光チャンネルを重ねたモンタージュ](docs/images/manual-label1-overlay-fluo-montage.png)

![ラベル 1 の細胞の Replot モンタージュ](docs/images/manual-label1-replot-montage.png)

## 手法

PhenoPixel の定量ルーチンは、共通の単一細胞解析パイプラインに従う。すなわち、位相差画像から輪郭を検出し、細胞固有の座標系で細胞を再パラメータ化し、細胞間で直接比較可能な形状記述子や蛍光記述子を計算する。`C = {(x_i, y_i)}_{i=1}^n` を 1 細胞の輪郭点、`Ω_C` をその輪郭内部のピクセル集合とする。

### 自動アノテーション

通常は `backend/autoannotation/artifacts/autoannotator.pkl` に同梱された教師ありモデルを使う。このモデルは、単一の参照用 SQLite DB `backend/autoannotation/testdata/autoannotation_testdata.db`（合計 520 cells、`1` が 300、`N/A` が 220）から学習されている。特徴量には輪郭の area、perimeter、convexity、solidity、PCA、Hu moments と、PH / Fluo 画像の輪郭内外の輝度、contrast、edge density を使う。weighted kNN と L2 logistic regression の ensemble を 5-fold CV で選び、F1 `0.9608`、accuracy `0.9538`、precision `0.9423`、recall `0.9800` だった。

モデルファイルを読み込めない場合や特徴抽出に失敗した場合は、輪郭のみに基づく従来のヒューリスティックへ fallback する。別モデルを使う場合は `PHENOPIXEL_AUTOANNOTATION_MODEL=/path/to/autoannotator.pkl` を指定できる。fallback では、輪郭 `C = {(x_i, y_i)}_{i=1}^N` が抽出されると、バックエンドは 2 つの幾何学的スコアを計算し、その両方がしきい値を満たした場合にのみ `Label 1` を付与する。

まず、主軸に直交する方向における輪郭の太さを測定する。以下を定義する。

$$
\Sigma_C =
\frac{1}{N-1}
\sum_{i=1}^{N}
(\mathbf{p}_i - \bar{\mathbf{p}})
(\mathbf{p}_i - \bar{\mathbf{p}})^{\mathsf{T}},
\qquad
\mathbf{p}_i = (x_i, y_i)^{\mathsf{T}}.
$$

`Σ_C` の固有値を `λ₁ ≥ λ₂` とすると、自動アノテーションは小さい方の `λ₂` を幅 / 横方向への広がりの代理指標として用い、次を満たす輪郭のみを受理する。

$$
\lambda_2 \le 120.
$$

次に、輪郭の凸性を周長比から測定する。`P(C)` を輪郭周長、`P(Hull(C))` をその凸包の周長とすると、コード内では次を定義している。

$$
\kappa(C) = \frac{P(\mathrm{Hull}(C))}{P(C)}.
$$

不規則なデブリや結合した物体は、その凸包よりも輪郭周長がかなり長くなる傾向があるため、`κ` は小さくなる。この輪郭は、次を満たす場合にのみ受理する。

$$
\kappa(C) > 0.85.
$$

最終的な自動アノテーションスコアは次のように書ける。

$$
s(C) = \mathbf{1}[\lambda_2 \le 120] \, \mathbf{1}[\kappa(C) > 0.85].
$$

fallback では `s(C) = 1` のときに `Label 1` を付与し、それ以外では `N/A` を付与する。つまり、横方向にコンパクトで、かつ凸形状に近い輪郭を保持し、幅が広い・ギザギザしている・デブリらしい形状を手動レビュー前に除外する。

### 1. 輪郭抽出、主軸、基底変換

輪郭は Canny ベースのパイプラインにより位相差画像から抽出される。主たる伸長軸は輪郭座標の共分散から推定され、

$$
\Sigma =
\begin{pmatrix}
\mathrm{Var}[X_1] & \mathrm{Cov}[X_1, X_2] \\
\mathrm{Cov}[X_1, X_2] & \mathrm{Var}[X_2]
\end{pmatrix},
$$

主方向は次の解として与えられる。

$$
\mathbf{w}^* = \underset{\|\mathbf{w}\| = 1}{\mathrm{arg\,max}} \mathbf{w}^{\mathsf{T}} \Sigma \mathbf{w},
\qquad
\Sigma \mathbf{w} = \lambda \mathbf{w}.
$$

`Q = (v₁ v₂)` を正規直交固有ベクトル基底とすると、座標は次により細胞整列座標系へ変換される。

$$
\mathbf{u} = Q^{\mathsf{T}} \mathbf{x},
\qquad
\mathbf{x} = Q \mathbf{u}.
$$

これにより任意の画像回転の影響が除去され、曲がった細胞や糸状細胞も解析的に扱いやすくなる。

`Q` は正規直交行列であるため、この基底変換ではユークリッド長も保存される。任意のベクトル `x` と、その変換後座標 `u = Qᵀx` について、

$$
\|\mathbf{u}\|^2
= \mathbf{u}^{\mathsf{T}}\mathbf{u}
= (Q^{\mathsf{T}}\mathbf{x})^{\mathsf{T}} (Q^{\mathsf{T}}\mathbf{x})
= \mathbf{x}^{\mathsf{T}} Q Q^{\mathsf{T}} \mathbf{x}
= \mathbf{x}^{\mathsf{T}} \mathbf{x}
= \|\mathbf{x}\|^2,
$$

`QᵀQ = QQᵀ = I` であるため、基底変換の前後で測定される距離は同一である。

### 2. 中心線フィッティングと細胞長

整列座標系では、細胞中心線は `k` 次多項式で近似する。

$$
\hat{f}(u_1) = \theta^{\mathsf{T}} \phi(u_1),
\qquad
\theta = (W^{\mathsf{T}} W)^{-1} W^{\mathsf{T}} f.
$$

曲がった細胞について、学位論文での定式化では、細胞長は輪郭と中心線の 2 つの交点の間の弧長として定義する。

$$
L = \int_{u_{1,a}}^{u_{1,b}}
\sqrt{1 + (\frac{d\hat{f}}{du_1})^2}\,du_1.
$$

![中心線フィッティング](docs/images/method-centerline-fit.png)

現在のバックエンド実装では、`Cell length` は輪郭内部ピクセルの PCA による主軸方向の広がりを px 単位で返す。

$$
L_{\mathrm{px}} \approx \max_i \pi_i - \min_i \pi_i.
$$

### 3. 細胞面積と生ピクセルのエクスポート

細胞面積は輪郭で囲まれた面積

$$
A(C) = \iint_{\Omega_C} 1\,dA,
$$

として表され、抽出時に保存されて `Cell area` により報告される。`Raw data` は選択チャネルに対する未集約の強度集合

$$
\{ I(p) \mid p \in \Omega_C \}
$$

をエクスポートする。

### 4. 中心線に沿った蛍光ベクトル化

細胞内ピクセル `(p_i, q_i)` とその強度 `G(p_i, q_i)` ごとに、フィッティングされた中心線上の最近点を次で求める。

$$
u_{1,i}^* = \underset{u_1 \in [u_{1,a}, u_{1,b}]}{\mathrm{arg\,min}}
[(u_1 - p_i)^2 + (\hat{f}(u_1) - q_i)^2].
$$

この位置は弧長に変換される。

$$
\ell(u_1) = \int_{u_{1,a}}^{u_1} \sqrt{1 + (\hat{f}'(t))^2}\,dt,
\qquad
\ell_i^* = \ell(u_{1,i}^*).
$$

固定次元の記述子を得るために、弧長区間 `[0, L]` を `n` 個のビンに分割し、各ビンで max-pooling を行う。

$$
g_j = \max \{ G(p_i, q_i) \mid \ell_i^* \in I_j \}.
$$

投影されたピクセルが `I_j` に 1 つも入らない場合は `g_j = 0` とする。こうして得られる固定長の局在ベクトルは

$$
\mathbf{g} = (g_1, \dots, g_n)^{\mathsf{T}}.
$$

である。現在の実装では `n = 35`、多項式次数のデフォルト値は `k = 4` である。`Heatmap` は、これらのピークベクトルを絶対長座標または相対位置座標のいずれかで可視化する。

![ピークベクトルヒートマップの構築](docs/images/method-peak-vectorization.png)

### 5. 正規化中央値と凝集系スコア

選択した任意のチャネルについて、細胞内部の強度は細胞ごとの最大値で正規化される。

$$
\tilde{I}_i = \frac{I_i}{\max_{p \in \Omega_C} I(p)},
\qquad
m(C) = \mathrm{median}(\tilde{I}_i).
$$

このスカラー値は `Normalized median` として報告される。集団レベルの凝集スコアは次のように書ける。

$$
R(\tau) = \frac{1}{N} \sum_{c=1}^{N} \mathbf{1}[m(C_c) < \tau].
$$

現在の `FITC aggregation ratio` プロットは、この形式をデフォルトのカットオフ `τ = 0.7414` で用いている。学位論文の実験では、同じ正規化中央値の考え方が IbpA-GFP および TorA-GFP の異常局在判定にも使われており、それらのデータセットでは `m ≤ 0.6` がしきい値の例として用いられている。

### 6. 学位論文固有の表現型判定

HU-GFP compaction については、まず 35 ビンのピークベクトルを計算し、それを

$$
s(C) = \sum_{j=1}^{35} g_j.
$$

として要約する。

対照集団を用いて、異常性のしきい値は 5 パーセンタイルにより定義する。

$$
\tau_{\mathrm{HU}} = Q_{0.05}(\{ s(C_c^{\mathrm{ctrl}}) \}),
$$

HU aggregation ratio は `s(C) < τ_HU` を満たす細胞の割合である。

PI permeability については、細胞内 PI 強度の平均を

$$
\mu(C) = \frac{1}{|\Omega_C|} \sum_{p \in \Omega_C} I_{\mathrm{PI}}(p),
$$

とし、対照由来の陽性しきい値を

$$
\tau_{\mathrm{PI}} = Q_{0.95}(\{ \mu(C_c^{\mathrm{ctrl}}) \}).
$$

と定義する。PI 陽性率は、`μ(C) > τ_PI` を満たす細胞の比率である。

## 要件

- Python 3.x（起動には `python3.14` を使用）
- Node.js と npm（フロントエンドの開発 / ビルド用）
- SQLite（バックエンドで使用。細胞抽出で生成されるデータベース）

## クイックスタート

バックエンド:

```sh
python3.14 -m venv venv
source ./venv/bin/activate
cd backend
pip install -r requirements.txt
python main.py
```

フロントエンド:

```sh
cd frontend
npm install
npm run dev
```

- バックエンド: http://localhost:3000
- フロントエンド開発サーバー: http://localhost:3001
- ドキュメント: http://localhost:3001/docs/ （ポート 3002 に転送）

npm の依存関係が競合する場合は `npm install --legacy-peer-deps` を実行し、再度 `npm run dev` で起動します。

## ローカル URL

- API ベース: http://localhost:3000/api/v1
- Swagger UI（OpenAPI）: http://localhost:3000/api/v1/docs
- OpenAPI JSON: http://localhost:3000/api/v1/openapi.json
- ヘルスチェック: http://localhost:3000/api/v1/health

## Docker デプロイ（Traefik）

`docker/compose.yaml` を使って Traefik + バックエンドを起動する。

1. `backend/.env` を作成する（`backend/.env.template` を参照）
2. `SERVER_HOST` と `TRAEFIK_ACME_EMAIL` を設定する
3. 起動する:

```sh
cd docker
docker compose -f compose.yaml up -d --build
```

Traefik は `80/443` を使用する。`SERVER_HOST` に設定したホスト名へアクセスすると、API は `/api/v1` 配下で公開される。

## 技術スタック

バックエンド:

<p align="left">
  <a href="https://fastapi.tiangolo.com/" title="FastAPI">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" height="32" alt="FastAPI" />
  </a>
  <a href="https://www.sqlalchemy.org/" title="SQLAlchemy">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlalchemy/sqlalchemy-original.svg" height="32" alt="SQLAlchemy" />
  </a>
  <a href="https://numpy.org/" title="NumPy">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" height="32" alt="NumPy" />
  </a>
  <a href="https://opencv.org/" title="OpenCV">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/opencv/opencv-original.svg" height="32" alt="OpenCV" />
  </a>
  <a href="https://matplotlib.org/" title="Matplotlib">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/matplotlib/matplotlib-original.svg" height="32" alt="Matplotlib" />
  </a>
</p>

- API レイヤーには FastAPI、Uvicorn、Pydantic を使用
- SQLite アクセスには SQLAlchemy を使用
- 画像処理と描画には NumPy、OpenCV、Matplotlib を使用

フロントエンド:

<p align="left">
  <a href="https://react.dev/" title="React">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="32" alt="React" />
  </a>
  <a href="https://vitejs.dev/" title="Vite">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vite/vite-original.svg" height="32" alt="Vite" />
  </a>
  <a href="https://www.typescriptlang.org/" title="TypeScript">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="32" alt="TypeScript" />
  </a>
  <a href="https://chakra-ui.com/" title="Chakra UI">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/chakraui/chakraui-original.svg" height="32" alt="Chakra UI" />
  </a>
</p>

- UI には React + React Router を使用
- 開発 / ビルドツールには Vite を使用
- スタイリングとモーションには Chakra UI と Framer Motion を使用

## ドキュメント

- バルクエンジン API: [backend/app/bulk_engine/README.md](backend/app/bulk_engine/README.md)
- 細胞抽出 API: [backend/app/cellextraction/README.md](backend/app/cellextraction/README.md)
- フロントエンド: [frontend/README.md](frontend/README.md)

## ライセンス

PhenoPixel は MIT License の下で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
サードパーティ依存関係は、それぞれのライセンスに従います。
