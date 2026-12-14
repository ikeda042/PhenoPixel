# PhenoPixel

[日本語](Readme_ja.md) · [Quick start](#quick-start) · [Workflow](#workflow) · [Methods](#methods)

PhenoPixel is a FastAPI and React application for single-cell microscopy.
Extract cells from ND2 files, review labels, inspect fluorescence in individual
cells and compare populations across SQLite databases. The separate Mother
Machine workspace supports time-lapse imaging.

![Cell F7C3 in the viewer as Draw mode switches between plots, overlays and the phenotype map](docs/screen-records/cells.gif)

**Visual examples** · [Single-cell views](#single-cell-views) · [Batch labeling](#4-annotation) · [Heatmaps and Map256](#heatmaps-and-map256) · [Phenotype map](#compare-populations) · [GFP spots](#gfp-spot-localization) · [Graph Engine with sample CSVs](#6-graph-engine) · [Tracing masks](#mother-machine)

## Key Features

| Area | What PhenoPixel provides |
| --- | --- |
| ND2 management | Upload, list, inspect metadata, download, delete, and parse `.nd2` files. |
| Cell extraction | Generate cropped cell images, contours, preview frames, and SQLite databases. |
| Annotation | Review auto-detected cells and relabel single cells or debris in bulk. |
| Cell viewer | Inspect phase, fluorescence, overlays, replot views, fluorescent spots, heatmaps, map views, distributions, and raw images per cell. |
| Bulk analysis | Export and visualize cell length, area, fluorescence intensity summaries, heatmap vectors, contours, Map256 strips, raw intensities, and JSON/CSV data. |
| Graph Engine | Analyze heatmap CSV files and compare distributions with an optional control. |
| Mother Machine | Review time-lapse images by field, channel and time frame, and prepare training datasets. |

## Requirements

| Component | Notes |
| --- | --- |
| Python | Local launch examples use `python3.14`; the Docker backend image uses Python 3.11. |
| Node.js / npm | Required for the React frontend, Docusaurus docs build, and Storybook screenshots. Dependency versions are locked in `frontend/package-lock.json`. |
| SQLite | Used for extracted cell databases through SQLAlchemy. |
| OpenCV system libraries | Local installs use `opencv-python-headless`. Docker also installs `libgl1` and `libglib2.0-0`. |

## Quick Start

Run the backend and frontend from the repository root in separate terminals.
The local quick-start path uses `python3.14`; the Docker backend image uses
Python 3.11.

### Backend

```sh
python3.14 -m venv venv
source ./venv/bin/activate
cd backend
pip install -r requirements.txt
python main.py
```

### Frontend

```sh
cd frontend
npm install
npm run dev
```

If npm reports peer dependency conflicts around Vite and Storybook, use:

```sh
npm install --legacy-peer-deps
```

### Local URLs

| Service | URL |
| --- | --- |
| Backend | http://localhost:3000 |
| Frontend dev server | http://localhost:3001 |
| Documentation | http://localhost:3001/docs/ (proxied to port 3002) |
| API base | http://localhost:3000/api/v1 |
| Swagger UI | http://localhost:3000/api/v1/docs |
| OpenAPI JSON | http://localhost:3000/api/v1/openapi.json |
| Health check | http://localhost:3000/api/v1/health |

## Input Data

| Item | Notes |
| --- | --- |
| Primary input | `.nd2` files. Upload through the UI or place them under `backend/app/nd2files/`. |
| Filename rules | Only `.nd2` is accepted; path components are stripped and dots in stems are normalized during processing. |
| Mode | **Single Layer**, **Dual Layer**, **Dual Layer (Reversed)**, **Triple Layer** or **Quad Layer**. |
| Metadata | On **ND2 Files**, choose **Metadata**. Cell Extraction uses the channel count to suggest a mode. |
| Time/Z data | The parser can expose ND2 frame metadata, but cell extraction expects the selected layer mode to match the frame/channel organization. Validate previews before running large jobs. |

## Workflow

On **Home**, choose **Single-cell analysis** for individual cells or
**Mother Machine** for time-lapse experiments. Each section has its own
**Cell Extraction** link, files and databases.

**Try the viewer without an ND2 file.** Open **Database Console** and click
**Access** on the bundled `test_database.db` row. The two-channel fluorescence
examples below use the `microscope_data.db` cells from the
[reference dataset](backend/autoannotation/testdata/autoannotation_testdata.db).

![Home with Single-cell analysis, Mother Machine, Resources and Activity](docs/screenshots/home.png)

**Resources** links to **File Manager**, **Documentation** and **GitHub**.
Home requests a `git pull --ff-only` on the backend when it opens. The header's
**Update** button requests the same update and reloads the page on success.

### 1. ND2 Files

Choose **Single-cell analysis → Cell Extraction → Upload ND2**. Find the file
by name, then choose **Metadata** to check its channels, **ND2 viewer** to
inspect frames and export a crop, or **Extract cells** to configure extraction.

![ND2 Files with search, Upload ND2 and actions for each file](docs/screenshots/nd2manager1.png)

The ND2 file lists and extraction job responses in these examples are simulated.
The running frontend displays saved preview frames and cell images.

### 2. Cell Extraction

In **Extraction Settings**, check the suggested **Mode** against the channel
order and select the **Objective**. **Large Image Split** uses metadata by
default. Choose **Manual** to set **Columns (X)** and **Rows (Y)**, or
**No split** to keep each frame intact.

Set **Param1** (Canny threshold) and **Image Size** (crop width in pixels).
Leave **Auto Annotation** checked to [assign initial labels](#auto-annotation-model),
then click **Extract Cells**. Use **Close** to skip the rest of the
[automatic label preview](docs/screenshots/cell_extraction2.png).

![Extraction settings and the frame slider in Extraction Preview](docs/screen-records/cell-extraction.preview.gif)

Use the slider in **Extraction Preview** to check the green contours on several
frames. Compare the [settings](docs/screenshots/cell_extraction1.png) and
[completed extraction](docs/screenshots/cell_extraction3.png).
Adjust the settings and click **Re-extract** if needed.

> [!IMPORTANT]
> **Go to annotation** deletes the source ND2 on the server before opening
> Annotation. To keep the uploaded file, choose **Go to database**, then
> **Annotation** on the database row. Extraction itself keeps the source file.

### 3. Database Console

**Database Console** opens **Databases**. Use **Upload DB** for a local `.db`
file, the download icon for one database, or **Download ZIP** for a selection.
The **Protected** badge on `test_database.db` means you cannot delete, rename
or overwrite it by upload. Label and contour edits still persist.

![Databases with Access, Annotation and Bulk-engine on each row](docs/screenshots/database_manager1.png)

Each row has three entry points.

| Action | Opens | Use it to |
| --- | --- | --- |
| **Access** | Cells | Inspect images and measurements for one cell at a time. |
| **Annotation** | Annotation | Review thumbnails and move cells between labels. |
| **Bulk-engine** | Bulk Engine | Analyze a population or compare databases. |

#### Cells

Use **Label Filter** to choose a population and **Previous**, **Next** or the
slider to browse it. **Manual label** saves changes immediately. Outside input
fields, **Enter** advances, **Space** goes back, and **N**, **1**, **2** or
**3** set the label to `N/A`, `1`, `2` or `3`.

![Cells showing PH, FLUO1, FLUO2 and the default Replot with Mesh on](docs/screenshots/database_manager2.png)

**Contour** and **Scale** toggle the outline and scale bar. The default
fluorescence colors are green for FLUO1 and magenta for FLUO2. **Gain** and
**Optical boost** change the display. **Elastic contour** saves changes to the
database. **Apply** edits the current cell and **Apply bulk** edits every cell
matching **Label Filter**.

Choose a **Draw mode** in the **Function Panel**. Each link below shows the
same cell, `F7C3`, so you can compare views.

| Draw mode | What it shows |
| --- | --- |
| [Contour](docs/screenshots/cell-contour.png) | The stored cell outline. |
| [Replot](docs/screenshots/database_manager2.png) | A channel or overlay aligned to the cell's long axis. **Mesh** adds cross sections. |
| [e-means (spatial)](docs/screenshots/e-means-spatial.png) | Spatial groups of intracellular pixels. Set **Clusters** (1–64) and press **Calc**. |
| [e-means spots](docs/screenshots/e-means-spots.png) | Fitted fluorescence peaks in FLUO1 or FLUO2. |
| [Phenotype map](docs/screenshots/database_manager3.png) | The current cell in red against a population. Choose the fluorescence channel, population label and both axes. |
| [Overlay](docs/screenshots/cell-overlay.png) | Fluorescence inside the contour over the PH image. |
| [Overlay Raw](docs/screenshots/database_manager4.png) | Fluorescence across the entire PH crop, including signal outside the contour. |
| [Overlay Fluo](docs/screenshots/database_manager5.png) | The fluorescence channels together on a black background. |
| [Heatmap](docs/screenshots/database_manager6.png) | Fluorescence intensity along the fitted centerline. |
| [Map 256](docs/screenshots/database_manager7.png) | A straightened intensity map resized to 1024 × 256 pixels, with a Jet view. |
| [Map Raw](docs/screenshots/cell-map-raw.png) | The same spatial mapping at native resolution. |
| [Distribution](docs/screenshots/database_manager8.png) | A histogram of intensities inside the contour for the selected channel. |

#### Single-cell views

Follow the same bright region in `F7C3` as you switch channels. **Replot**
shows where the mesh crosses the cell. **Map 256** straightens the cell so
you can compare the two channels at the same position along its length.

| Replot · PH, FLUO1, FLUO2, Overlay | Map 256 · FLUO1, FLUO2, Overlay |
| --- | --- |
| ![The mesh stays aligned with F7C3 as the image channel changes](docs/screen-records/replot-channels.gif) | ![Grayscale and Jet maps of F7C3 for each channel and their overlay](docs/screen-records/map256-channels.gif) |

#### Detect fluorescent spots with e-means

Select **e-means spots**, choose a channel, leave tuning on **Auto** and
press **Calc**. Green crosses mark fitted centers and ellipses show the full
width at half maximum (FWHM). The plot reports the settings chosen for the cell.
The viewer accepts up to **10 spots per cell** in both tuning modes.

In **e-means (spatial)**, you choose how many groups to divide the pixels into.
In **e-means spots**, the detector finds zero spots in FLUO1 and three in
[FLUO2](docs/screenshots/e-means-spots.png) for this cell with **Auto** tuning.

| e-means (spatial) · 2 to 5 clusters | e-means spots · FLUO1 and FLUO2 |
| --- | --- |
| ![F7C3 divided into two, three, four and five spatial clusters](docs/screen-records/spatial-clusters.gif) | ![Auto detects zero spots in FLUO1 and marks three fitted peaks in FLUO2](docs/screen-records/spot-channels.gif) |

| Control | Default | Meaning |
| --- | --- | --- |
| Channel | `FLUO1` | Fluorescence image to analyze; `FLUO2` is also supported when available. |
| Tuning | `Auto` | Estimate the width range, minimum SNR, and BIC requirement for each cell. `Manual` exposes width and SNR inputs. |
| Max spots | `10` (fixed) | Upper limit on the number of accepted spots. It does not force the detector to find this many spots. |
| Min σ / Max σ (Manual) | `1` / `4` px | Allowed Gaussian width along each fitted principal axis. Set `0.5 ≤ Min σ < Max σ ≤ 10`. FWHM is approximately `2.355σ`. |
| Min SNR (Manual) | `4` | Minimum fitted peak amplitude above the local background, divided by the estimated noise standard deviation. Allowed range: 2–30. |

For example, **Min SNR = 4** requires a fitted peak amplitude at least four
times the estimated noise level. Increasing it favors clearer peaks but may
miss dim spots; decreasing it admits weaker peaks and can admit more noise.
Width, roundness, and model-fit criteria must also pass. **Zero detected spots
is a valid result.** If more candidates pass than the maximum allows, the
detector retains those with the largest fitted amplitudes after removing
nearby duplicates. Press **Calc** again after changing settings or cells.

The spot image displays background-corrected intensity scaled to 0–1 using
the cell's 99.5th percentile and clipped for display. The fit uses the original
fluorescence values; display Gain and this clipping do not affect detection.
The color scale therefore does not compare absolute brightness across cells.
See the [mathematical model and acceptance criteria](#8-e-means-spots-model)
below.

### 4. Annotation

Open **Annotation** on a database row. The left panel shows `N/A` and the right
panel shows the chosen label (`1`, `2` or `3`). The default is `1`.

- **One cell** — Click a thumbnail to move it to the other panel and save
  immediately. Compare [before](docs/screenshots/annotation1.png) and
  [after one click](docs/screenshots/annotation2.png).
- **Several cells** — Hold **Shift** and move the pointer across thumbnails.
  Release **Shift**, check the highlighted cells and press **Apply (n)**.
  Each selected cell moves to the opposite panel.

On a copy of `test_database.db`, [selecting three cells](docs/screenshots/annotation3.png)
and pressing **Apply (3)** reduces the label-1 count from 92 to 89 and
increases the `N/A` count from 139 to 142.

![Shift-selecting three thumbnails, then applying the label changes to both panels](docs/screen-records/annotation-batch.gif)

### 5. Bulk Engine

Click **Bulk-engine** in Annotation or on a database row. In the
[initial view](docs/screenshots/bulk1.png), choose **Analysis mode** and
check **Manual label** under **Parameter settings**. The **Preview panel**
has independent label and channel selectors. Its **Export** button saves a
PNG montage. Changing the preview does not change which cells are analyzed.

To start, leave **Cell length** selected and click **Calc length** to see
the [box plot and density curve](docs/screenshots/bulk2.png). For a fluorescence
example, choose **Heatmap**, set the label and channel, then click **Bulk heatmap**.

![Bulk Engine with the PH preview and FLUO1 heatmap for label 1](docs/screenshots/bulk4.png)

| Analysis mode | Result or action |
| --- | --- |
| [Phenotype map](docs/screenshots/bulk3.png) | Compare localization, intensity and shape measurements across one or more databases. |
| [GFP spot localization](docs/screenshots/gfp-spot-localization.png) | Plot spot positions in cell-relative coordinates. Export spots or cells as CSV and the map as SVG. |
| [Cell length](docs/screenshots/bulk2.png) | Measure the major-axis extent in pixels. |
| [Cell width](docs/screenshots/bulk-cell-width.png) | Export mean and median full-width estimates in pixels. |
| [Cell area](docs/screenshots/bulk-cell-area.png) | Measure the area inside the contour in pixels². |
| [Normalized median](docs/screenshots/bulk-normalized-median.png) | Calculate each cell's median intensity divided by its maximum. |
| [FITC aggregation ratio](docs/screenshots/bulk-fitc-aggregation.png) | Set **Threshold** (0–1, default `0.7414`) and use **Calc ratio** to plot the fraction below it. |
| [Entropy](docs/screenshots/bulk-entropy.png) | Listed in the menu, but the current backend lacks its calculation and export endpoints. For fluorescence entropy, select **Intensity entropy** on a **Phenotype map** axis. |
| [Heatmap](docs/screenshots/bulk4.png) | Export vectors as CSV or JSON, plot **Bulk heatmap** or **Heatmap (rel)**, or run **HU Separation**. |
| [Contours](docs/screenshots/bulk5.png) | Use **Generate contours** for the aligned grid and **Export JSON** for the coordinates. |
| [Map256](docs/screenshots/bulk-map256.png) | Choose **Generate map256** for a strip or **Map256 (contour)** for a population contour plot. |
| [Raw data](docs/screenshots/bulk-raw-data.png) | Export the original pixel intensities inside each contour as CSV or JSON. |

#### Heatmaps and Map256

These plots use the same 198 label-1 cells from `microscope_data.db`.
Each column shows one cell in FLUO1, with colors normalized per cell.
**Bulk heatmap** orders cells by length in pixels. **Heatmap (rel)** aligns
profiles by relative position and orders them by summed profile intensity.
The same column number can therefore refer to different cells in the two plots.

| Bulk heatmap · cell length in pixels | Heatmap (rel) · shared relative positions |
| --- | --- |
| ![Longer cells on the left and shorter cells on the right, aligned at the center](docs/screenshots/heatmap-absolute.png) | ![The same FLUO1 profiles rescaled to a common length](docs/screenshots/heatmap-relative.png) |

<details>
<summary>Compare FLUO1 and FLUO2 in individual Map256 strips and population averages</summary>

**Generate map256** places one straightened cell in each vertical strip.
The top row shows the first six strips. **Map256 (contour)** averages the
whole population with horizontal and vertical reflections. Read the color
scale separately for each channel. To check the original cell shapes, open
the [aligned contour grid](docs/screenshots/contours-grid.png).

| FLUO1 | FLUO2 |
| --- | --- |
| ![First six FLUO1 strips with broad bright regions](docs/screenshots/map256-strip-fluo1.png) | ![First six FLUO2 strips with localized bright spots](docs/screenshots/map256-strip-fluo2.png) |
| ![FLUO1 mean intensity is highest near the middle](docs/screenshots/map256-contour-fluo1.png) | ![FLUO2 mean intensity has bright regions near both ends](docs/screenshots/map256-contour-fluo2.png) |

</details>

<details>
<summary>Inspect fitted profiles with HU Separation</summary>

In **Heatmap**, choose **HU Separation**. The shaded band spans the middle
30% of the profile. With the default settings, 16.7% of these FLUO1 profiles
have a fitted minimum in that band that passes the depth criterion (left).
The remaining profiles appear on the right.

![HU Separation overlays with fitted maxima in red and minima in blue](docs/screenshots/heatmap-separation.png)

</details>

<details>
<summary>Change the FITC threshold and check the fraction against the median distribution</summary>

Run **Normalized median → Calc median** for FLUO1. Each dot represents one
cell. Switch to **FITC aggregation ratio** and press **Calc ratio** after
each change. Raising **Threshold** from 0.30 to 0.50 increases the fraction
below it from 0.490 to 0.848 in this example.

| Normalized median | FITC aggregation ratio |
| --- | --- |
| ![Distribution of normalized median intensities for label 1](docs/screenshots/median-panel.png) | ![Ratio recalculated at five thresholds from 0.20 to 0.7414](docs/screen-records/fitc-threshold.gif) |

</details>

#### Compare populations

**Phenotype map** and **GFP spot localization** use the full page and have
their own label controls. In **Phenotype map**, check the sources under
**Compare databases** and click **Apply databases (n)**. Choose a shared
fluorescence channel and background correction. Set the axes and **Color by**
or choose a plot preset. The axes include eight localization measurements,
normalized median intensity and four shape measurements.

Click a point to see its images and measurements. Drag from empty plot space
to select a rectangle or Shift-click to toggle points. Use **Open Cell Viewer**
to inspect a cell, **Export selected CSV** to save the measurements, or
**Export selection JSON** to include the analysis settings.

Here, a rectangle selects 57 of 290 label-1 cells across two databases.
**Zoom to selection** enlarges the cluster. The panel on the right shows
the PH and FLUO1 images for `F0C2`.

![Dragging a rectangle on the phenotype map and zooming into the 57 selected cells](docs/screen-records/phenotype-zoom.gif)

<details>
<summary>Inspect the selected cells and follow F7C3 across three plot presets</summary>

Click a thumbnail in **Selected cells** to inspect its source database,
images and measurements. The export buttons apply to all 57 selected cells.

![Thumbnails from the selection with CSV and JSON export controls](docs/screenshots/phenotype-selection.png)

Click `F7C3` in the [full plot](docs/screenshots/bulk3.png). Switch between
**Concentration × poles**, **Poles × midcell** and **Spread × offset** to
see where the same cell falls on each pair of axes.

![Three phenotype map presets with F7C3 in the detail panel](docs/screen-records/phenotype-presets.gif)

</details>

Under **Compare database distributions**, choose a **Distribution metric** to
compare cumulative curves, medians and quartiles. **Export database summary CSV**
uses the entire label-filtered population, even when only a few points are selected.

<details>
<summary>Compare intensity entropy, polar enrichment, length and area</summary>

For [Cell length (px)](docs/screenshots/phenotype-length.png), the medians
are 58.95 px for `microscope_data.db` (198 cells) and 66.91 px for
`test_database.db` (92 cells). Each curve reaches 1 at its own maximum.

![Cumulative distributions and quartiles updating as the metric changes](docs/screen-records/phenotype-distributions.gif)

</details>

#### GFP spot localization

Choose **Spot manual label** and **GFP channel**, then click **Calc**.
For FLUO2 in `microscope_data.db`, 185 of 198 label-1 cells have at least
one detected spot, with 373 spots in total.

- **Position axis** folds positions toward the nearest pole or shows the
  full length. The two ends in the full-length view have no assigned polarity.
- **Distribution measure** counts each cell once per bin in **Cells with a spot (%)**.
  **Spot count** counts every spot, including multiple spots in one cell.

![Switching from nearest pole to full length, then from cell frequencies to spot counts](docs/screen-records/spot-positions.gif)

<details>
<summary>Check a spot against the cell images or compare a smaller FLUO1 example</summary>

Select a row below the histogram to view the PH and fluorescence crops.
Use **Open cell viewer** to inspect the cell in other draw modes.

![Cell F15C1 selected in the spot rows with its PH and FLUO2 images](docs/screenshots/spot-detail.png)

This [FLUO1 example](docs/screenshots/gfp-spot-localization.png) shows
77 spots in the first 40 label-1 cells from `260218_SK326_Gen_90min.db`.

</details>

### 6. Graph Engine

In **Bulk Engine → Heatmap**, use **Export CSV**. From **Home**, open
**Single-cell analysis → Graph Engine**. Use **Select CSV files** to load one
or more exports, then click **Analyze**. **HU aggregation ratio** shows mean length,
heatmaps and distributions. To calculate **Nagg Rate**, also supply a control
with **Select control CSV**. Without a control the rate appears as a dash.

**Try it without an ND2 file.** Download the three label-1 exports below
using **Download raw file** on GitHub, or use the copies in `docs/examples/`.

| Heatmap CSV | Source | Cells |
| --- | --- | ---: |
| [reference-fluo1.csv](docs/examples/reference-fluo1.csv) | `microscope_data.db` · FLUO1 | 198 |
| [reference-fluo2.csv](docs/examples/reference-fluo2.csv) | `microscope_data.db` · FLUO2 | 198 |
| [test-fluo1.csv](docs/examples/test-fluo1.csv) | `test_database.db` · FLUO1 | 92 |

1. Select all three files and click **Analyze**. The two reference rows
   show the same mean length (3.93 µm) but different fluorescence profiles.
2. Choose `reference-fluo1.csv` again under **Select control CSV** and rerun
   **Analyze**. **Nagg Rate** now shows a percentage for each row.

The control here demonstrates the interface. For experimental comparisons,
choose a control matched to your samples and fluorescence channel.

![Graph Engine analyzing three CSVs, first without a control and then with reference-fluo1.csv](docs/screen-records/graph-control.gif)

Still images · [One file without a control](docs/screenshots/graph-engine.png) · [Three files with a control](docs/screenshots/graph-multiple.png)

### Mother Machine

For time-lapse ND2 files, start at **Home → Mother Machine**.

- **Cell Extraction** opens a separate ND2 list. Use **Upload ND2**, then
  **Extract cells**. Check **Iteration number** and press **Extract**. Once
  extraction finishes, use **Review cells** to browse fields, channels and time frames.
- **Databases** lets you review results and download the SQLite database.
- **Create dataset** starts or resumes manual correction of training masks.
  See the [Mother Machine guide](backend/app/mother_machine/README.md) for the
  supported channel layout and stored data.

![Mother Machine ND2 files with Extract cells, Review cells and Re-extract](docs/screenshots/mother-machine.png)

In **Create dataset**, click **Resume** under
[Existing teaching datasets](docs/screenshots/mother-datasets.png).
Choose **Trace**, click around the cell and press **Finish contour** or
**Enter**. Check the colored mask, then press **Confirm & Next**. After the
last frame, **Download SQLite** saves the reviewed dataset.

This editor demo uses a one-frame teaching dataset made from the saved PH
crop of `F7C3`. The clicks follow its stored outline.

![Tracing the outline of F7C3, confirming the mask and reaching Download SQLite](docs/screen-records/mother-machine-trace.gif)

### Example outputs

These montages show label-1 cells from `microscope_data.db`. The fluorescence
montage uses custom colors (FLUO1 magenta, FLUO2 green), hides scale bars
and balances display intensity per cell. The second montage shows Replot views.

![Label-1 fluorescence overlays](docs/images/manual-label1-overlay-fluo-montage.png)

![Label-1 Replot montage](docs/images/manual-label1-replot-montage.png)

## Output Data

| Output | Location / format |
| --- | --- |
| Uploaded ND2 files | `backend/app/nd2files/` |
| Cell databases | `backend/app/databases/<nd2_stem>.db` |
| Extracted contour previews | `backend/app/extracted_data/<nd2_stem>/<frame>.png` |
| Cell table | SQLite table `cells`, including `cell_id`, `manual_label`, `perimeter`, `area`, `img_ph`, `img_fluo1`, `img_fluo2`, `contour`, center coordinates, objective, and pixel size. |
| Bulk exports | CSV, JSON, plots and SVG maps, depending on the selected mode. |
| Mother Machine files | `backend/app/mother-machine-nd2files/` and `backend/app/mother-machine-databases/` |
| Frontend production build | `frontend/dist/`; the backend serves this folder when it exists. |

## Default Parameters

| Parameter | Default / current behavior |
| --- | --- |
| Param1 (Canny threshold) | `130` |
| Image Size | `200` px |
| Mode | Suggested from ND2 metadata, with **Dual Layer** as the fallback. Select **Dual Layer (Reversed)** manually for reversed channel order. |
| Large Image Split | **Auto (metadata)**. **Manual** starts at 4 columns × 4 rows. |
| Auto Annotation | Checked. Uses the bundled model by default. |
| Fallback width screen | Second PCA variance `lambda_2 <= 120` |
| Fallback convexity screen | `hull_perimeter / perimeter > 0.85` |
| Extraction concurrency | `CELLEXTRACTION_MAX_CONCURRENCY`, default `2` |
| Objective | **100x** (0.065 µm/px) by default, or **60x** (0.108 µm/px) |
| Heatmap vector bins | `35` |
| Centerline polynomial degree | `4` unless a request overrides it |
| FITC aggregation cutoff | `0.7414` |

## Methods

The quantitative routines in PhenoPixel follow a common single-cell analysis
pipeline: detect a contour from the phase-contrast image, re-parameterize the
cell in its intrinsic coordinate system, and compute shape or fluorescence
descriptors that are directly comparable across cells. Let
$C = \{(x_i, y_i)\}_{i=1}^n$ be the contour points of one cell and let
$\Omega_C$ be the set of pixels inside that contour.

### Auto Annotation Model

When **Auto Annotation** is checked, an additional post-processing step runs after
extraction to automatically separate single-cell candidates from debris and
merged cells. The default backend path loads a bundled supervised model from
`backend/autoannotation/artifacts/autoannotator.pkl` and assigns `Label 1` when
the predicted probability is above the trained threshold; otherwise it assigns
`N/A`.

The model was trained from the bundled reference SQLite dataset
`backend/autoannotation/testdata/autoannotation_testdata.db` (520 labeled cells:
300 label `1`, 220 `N/A`). The dataset is a single merged DB built from
`microscope_data.db` and `test_database (1).db`, with `source_db` and
`source_cell_id` provenance columns. Training compares a small set of
dependency-light classifiers and selects the best 5-fold stratified
cross-validation result. The bundled model is an ensemble of weighted
k-nearest neighbors and L2-regularized logistic regression using 96 features
from:

- contour geometry: area, perimeter, circularity, convexity, solidity,
  bounding box extent, PCA axis variances, eccentricity, and Hu moments.
- cropped images: PH/Fluo contour-inside and outside-ring intensity
  quantiles, contrast, gradient, and edge-density descriptors.

The selected model achieved F1 `0.9608`, accuracy `0.9538`, precision `0.9423`,
and recall `0.9800` in 5-fold CV. The previous contour-only rule remains as a
safe fallback when the model file cannot be loaded or feature extraction fails.
Set `PHENOPIXEL_AUTOANNOTATION_MODEL=/path/to/autoannotator.pkl` to use a
different trained model.

The fallback contour screen computes two geometric scores. After a contour
$C = \{(x_i, y_i)\}_{i=1}^N$ is extracted, the backend computes the smaller PCA
axis variance and convexity, and assigns `Label 1` only when both pass their
thresholds. First, it measures how thick the contour is in the direction
orthogonal to the major axis. Let

$$
\Sigma_C =
\frac{1}{N-1}
\sum_{i=1}^{N}
(\mathbf{p}_i - \bar{\mathbf{p}})
(\mathbf{p}_i - \bar{\mathbf{p}})^{\mathsf{T}},
\qquad
\mathbf{p}_i = (x_i, y_i)^{\mathsf{T}}.
$$

If the eigenvalues of $\Sigma_C$ are $\lambda_1 \ge \lambda_2$, Auto Annotation
uses the smaller one, $\lambda_2$, as a width / lateral-spread proxy and accepts
only contours satisfying

$$
\lambda_2 \le 120.
$$

Second, it measures contour convexity from perimeter ratios. If $P(C)$ is the
contour perimeter and $P(\mathrm{Hull}(C))$ is the perimeter of its convex hull,
the code defines

$$
\kappa(C) = \frac{P(\mathrm{Hull}(C))}{P(C)}.
$$

Because irregular debris or merged objects tend to have a perimeter much longer
than their convex hull, they produce smaller $\kappa$. The contour is accepted
only when

$$
\kappa(C) > 0.85.
$$

The final Auto Annotation score can be written as

$$
s(C) = \mathbf{1}[\lambda_2 \le 120] \, \mathbf{1}[\kappa(C) > 0.85].
$$

The fallback assigns `Label 1` when $s(C) = 1$ and `N/A` otherwise. In other
words, it keeps contours that are both laterally compact and close to convex.

### 1. Contour Extraction, Principal Axis, and Basis Transform

Contours are extracted from phase-contrast images with a Canny-based pipeline.
The major elongation axis is estimated from the covariance of contour
coordinates,

$$
\Sigma =
\begin{pmatrix}
\mathrm{Var}[X_1] & \mathrm{Cov}[X_1, X_2] \\
\mathrm{Cov}[X_1, X_2] & \mathrm{Var}[X_2]
\end{pmatrix},
$$

and the principal direction is the solution of

$$
\mathbf{w}^* = \underset{\|\mathbf{w}\| = 1}{\mathrm{arg\,max}} \mathbf{w}^{\mathsf{T}} \Sigma \mathbf{w},
\qquad
\Sigma \mathbf{w} = \lambda \mathbf{w}.
$$

If $Q = (\mathbf{v}_1\ \mathbf{v}_2)$ is the orthonormal eigenvector basis,
coordinates are transformed to the cell-aligned frame by

$$
\mathbf{u} = Q^{\mathsf{T}} \mathbf{x},
\qquad
\mathbf{x} = Q \mathbf{u}.
$$

This removes arbitrary image rotation and makes bent or filamentous cells easier
to model analytically.

Because $Q$ is orthonormal, this basis conversion also preserves Euclidean
length. For any vector $\mathbf{x}$ and its transformed coordinate
$\mathbf{u} = Q^{\mathsf{T}}\mathbf{x}$,

$$
\|\mathbf{u}\|^2
= \mathbf{u}^{\mathsf{T}}\mathbf{u}
= (Q^{\mathsf{T}}\mathbf{x})^{\mathsf{T}} (Q^{\mathsf{T}}\mathbf{x})
= \mathbf{x}^{\mathsf{T}} Q Q^{\mathsf{T}} \mathbf{x}
= \mathbf{x}^{\mathsf{T}} \mathbf{x}
= \|\mathbf{x}\|^2,
$$

since $Q^{\mathsf{T}}Q = QQ^{\mathsf{T}} = I$. Therefore distances measured
before and after the basis transform are identical.

### 2. Centerline Fitting and Cell Length

In the aligned frame, the cell centerline is approximated by a $k$-th order
polynomial

$$
\hat{f}(u_1) = \theta^{\mathsf{T}} \phi(u_1),
\qquad
\theta = (W^{\mathsf{T}} W)^{-1} W^{\mathsf{T}} f.
$$

For a curved cell, the thesis formulation defines cell length as the arc length
between the two contour-centerline intersection points:

$$
L = \int_{u_{1,a}}^{u_{1,b}}
\sqrt{1 + (\frac{d\hat{f}}{du_1})^2}\,du_1.
$$

![Centerline fitting](docs/images/method-centerline-fit.png)

In the current backend implementation, `Cell length` is returned as the PCA
major-axis extent of pixels inside the contour, in pixels:

$$
L_{\mathrm{px}} \approx \max_i \pi_i - \min_i \pi_i.
$$

### 3. Cell Area and Raw Pixel Export

Cell area is the area enclosed by the contour,

$$
A(C) = \iint_{\Omega_C} 1\,dA,
$$

which is stored during extraction and reported by `Cell area`. `Raw data`
exports the unaggregated intensity set

$$
\{ I(p) \mid p \in \Omega_C \}
$$

for the selected channel.

### 4. Fluorescence Vectorization Along the Centerline

For each intracellular pixel $(p_i, q_i)$ with intensity $G(p_i, q_i)$, the
nearest point on the fitted centerline is found by

$$
u_{1,i}^* = \underset{u_1 \in [u_{1,a}, u_{1,b}]}{\mathrm{arg\,min}}
[(u_1 - p_i)^2 + (\hat{f}(u_1) - q_i)^2].
$$

This position is converted to arc length,

$$
\ell(u_1) = \int_{u_{1,a}}^{u_1} \sqrt{1 + (\hat{f}'(t))^2}\,dt,
\qquad
\ell_i^* = \ell(u_{1,i}^*).
$$

To obtain a fixed-dimensional descriptor, the arc-length interval $[0, L]$ is
divided into $n$ bins and max-pooled:

$$
g_j = \max \{ G(p_i, q_i) \mid \ell_i^* \in I_j \}.
$$

If no projected pixel falls into $I_j$, we set $g_j = 0$. The resulting
fixed-length localization vector is

$$
\mathbf{g} = (g_1, \dots, g_n)^{\mathsf{T}}.
$$

The current implementation uses $n = 35$ and a default polynomial degree of
$k = 4$. `Heatmap` visualizes these peak vectors either in absolute-length
coordinates or in relative-position coordinates.

![Peak-vector heatmap construction](docs/images/method-peak-vectorization.png)

### 5. Map256 Spatial Intensity Mapping

`Map 256` keeps more spatial information than the 35-bin heatmap vector. It uses
the same cell-aligned coordinate system and polynomial centerline, but instead
of reducing each longitudinal bin to a single peak value, it remaps every
intracellular fluorescence pixel onto a two-dimensional long-axis / lateral-axis
image.

Before mapping, the selected fluorescence image is converted to grayscale and
background-subtracted with a morphological opening:

$$
I_{\mathrm{bg}} = I - \mathrm{open}_{21 \times 21}(I).
$$

For each pixel $\mathbf{u}_i = (u_{1,i}, u_{2,i})$ inside the contour, the
nearest point on the fitted centerline $\hat{f}$ is found as

$$
t_i^{\star} =
\underset{t \in [u_{1,a}, u_{1,b}]}{\mathrm{arg\,min}}
\left[(t - u_{1,i})^2 + (\hat{f}(t) - u_{2,i})^2\right].
$$

The projected long-axis coordinate is the centerline arc length,

$$
p_i =
\int_{u_{1,a}}^{t_i^{\star}}
\sqrt{1 + (\hat{f}'(t))^2}\,dt,
$$

and the signed lateral coordinate is

$$
d_i =
\mathrm{sign}(u_{2,i} - \hat{f}(t_i^{\star}))
\sqrt{(t_i^{\star} - u_{1,i})^2 + (\hat{f}(t_i^{\star}) - u_{2,i})^2}.
$$

These coordinates define a high-resolution map
$H \in \mathbb{R}^{h \times w}$, where

$$
w = \lceil \max_i p_i - \min_i p_i \rceil + 1,
\qquad
h = \lceil \max_i d_i - \min_i d_i \rceil + 1.
$$

Each intracellular pixel is assigned to integer map coordinates

$$
x_i = \lfloor p_i - \min_j p_j \rfloor,
\qquad
y_i = \lfloor d_i - \min_j d_j \rfloor,
$$

and intensities are max-pooled into the mapped image:

$$
H(y_i, x_i) =
\max\left(H(y_i, x_i), I_{\mathrm{bg}}(\mathbf{u}_i)\right).
$$

The implementation also writes the same value to the four direct neighbors
$(y_i \pm 1, x_i)$ and $(y_i, x_i \pm 1)$ when they are inside the map. This
small local expansion reduces holes caused by integer projection.

For `Map 256`, the high-resolution map is resized by nearest-neighbor
interpolation to a fixed display size:

$$
M_c \in \mathbb{R}^{256 \times 1024}
= \mathrm{resize}_{\mathrm{nearest}}(H_c).
$$

The display image is then converted to 8-bit intensity,

$$
\tilde{M}_c =
255 \cdot
\frac{M_c - \min(M_c)}
{\max(M_c) - \min(M_c)},
$$

with a zero image used when the map has no intensity range. `Map Raw` keeps the
native high-resolution map before the fixed-size resize. The Jet view applies a
pseudocolor map to the same normalized intensity image.

For population-level Map256 contour plots, the backend first builds one map per
cell. To make the population summary less sensitive to arbitrary left/right or
top/bottom orientation, each cell contributes four symmetric variants: the
original map, left-right flip, top-bottom flip, and both flips. The population
mean map is

$$
\bar{M} =
\frac{1}{4N}
\sum_{c=1}^{N}
\left[
M_c + F_x(M_c) + F_y(M_c) + F_y(F_x(M_c))
\right],
$$

where $F_x$ and $F_y$ denote horizontal and vertical flips. In `relative` mode,
each cell map is normalized before averaging; in `absolute` mode, the
background-subtracted raw intensities are averaged. This makes Map256 useful for
summarizing subcellular localization patterns, such as Nucleoid positioning,
across a labeled cell population. The square montage below was generated from
all `Label 1` cells in the current `microscope_data.db`.

![Population Map256 nucleoid localization](docs/screenshots/Map256.png)

### 6. Normalized Median and Aggregation-Style Scores

For any selected channel, intensities inside a cell are normalized by the
cellwise maximum,

$$
\tilde{I}_i = \frac{I_i}{\max_{p \in \Omega_C} I(p)},
\qquad
m(C) = \mathrm{median}(\tilde{I}_i).
$$

This scalar is reported by `Normalized median`. A population-level aggregation
score can then be written as

$$
R(\tau) = \frac{1}{N} \sum_{c=1}^{N} \mathbf{1}[m(C_c) < \tau].
$$

The current `FITC aggregation ratio` plot uses this form with a default cutoff
$\tau = 0.7414$. In the thesis experiments, the same normalized-median idea was
also used for IbpA-GFP and TorA-GFP abnormal-localization calls, with an example
threshold of $m \le 0.6$ for those datasets.

### 7. Thesis-Specific Phenotype Calls

For HU-GFP compaction, a 35-bin peak vector is first computed and summarized as

$$
s(C) = \sum_{j=1}^{35} g_j.
$$

Using the control population, the abnormality threshold is defined by the 5th
percentile,

$$
\tau_{\mathrm{HU}} = Q_{0.05}(\{ s(C_c^{\mathrm{ctrl}}) \}),
$$

and the HU aggregation ratio is the fraction of cells with
$s(C) < \tau_{\mathrm{HU}}$.

For PI permeability, the mean intracellular PI intensity is

$$
\mu(C) = \frac{1}{|\Omega_C|} \sum_{p \in \Omega_C} I_{\mathrm{PI}}(p),
$$

with a control-derived positivity threshold

$$
\tau_{\mathrm{PI}} = Q_{0.95}(\{ \mu(C_c^{\mathrm{ctrl}}) \}).
$$

The PI-positive fraction is then the proportion of cells satisfying
$\mu(C) > \tau_{\mathrm{PI}}$.

### 8. e-means Spots Model

This comparison shows the FLUO1 Replot (left) and fitted spots (right) for
`F0C5` in `260218_SK326_Gen_90min.db`. The archived run used a three-spot cap
and accepted three spots (σ range 0.75–4.30 px, minimum SNR 4.75, ΔBIC ≥ 11.41).
The current viewer fixes the cap at 10. Both panels use cell-aligned pixel
coordinates with different zoom and intensity scales.

![Replot and fitted centers with FWHM ellipses for three FLUO1 spots in F0C5](docs/images/e-means-spots-f0c5-comparison.png)

The detector combines three steps:

1. Estimate background by morphological opening, then find local maxima of
   the scale-normalized Laplacian of Gaussian (LoG) response over the selected
   spot-width range. Candidate centers must lie inside the cell contour.
2. Sample nearby Replot coordinates with probability proportional to positive,
   background-corrected intensity. Run e-means on these samples to initialize
   centers (5 epochs, fixed seed 1234). This sampling makes bright pixels more
   influential during initialization.
3. Fit each candidate's local, original fluorescence values to an elliptical
   Gaussian plus a background plane:

$$
\widehat I(\mathbf r)
= b_0 + \mathbf g^{\mathsf T}\mathbf r
+ A\exp\!\left[-\frac12(\mathbf r-\boldsymbol\mu)^{\mathsf T}
\Sigma^{-1}(\mathbf r-\boldsymbol\mu)\right].
$$

Here $\boldsymbol\mu$ is the spot center, $A$ is its peak amplitude above the
background plane, and the square roots of the eigenvalues of $\Sigma$ are its
two Gaussian widths, $\sigma_1$ and $\sigma_2$. Fitted centers and shapes are
transformed back into the Replot coordinate system for display. These
coordinates remain in pixels; they are not normalized to 0–1.

A candidate is accepted only if the fit converges, its center remains inside
the contour, both widths fall within the selected range, and the following
conditions hold:

$$
\frac{\max(\sigma_1,\sigma_2)}{\min(\sigma_1,\sigma_2)}\leq 1.6,
\qquad
\mathrm{SNR}=\frac{A}{\widehat\sigma_{\mathrm{noise}}}
\geq \mathrm{Min\ SNR}.
$$

The noise estimate is the larger of two robust estimates: one from adjacent
intracellular pixel differences and one from the local fit residuals, both
based on median absolute deviation (MAD). The spot model must also improve on
a background-plane-only model by at least $T_{\mathrm{BIC}}$ BIC units
(10 in Manual; selected per cell in Auto):

$$
\Delta\mathrm{BIC}
= n\log\!\left(\frac{\mathrm{RSS}_{\mathrm{background}}}
{\mathrm{RSS}_{\mathrm{spot}}}\right)-6\log n
\geq T_{\mathrm{BIC}}.
$$

Both residual sums of squares use the same $n$ local pixels. The background
model has 3 parameters and the spot model has 9, so the penalty accounts for
6 additional parameters. e-means supplies initial centers; the fluorescence
fit and acceptance criteria determine the final detections.

#### Automatic acceptance settings

Auto recomputes settings from the current cell at each calculation. It uses
the largest distance $R$ from an intracellular pixel to the outside of the
contour, measured with a [Euclidean distance transform](https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.distance_transform_edt.html),
to set the width range:

$$
\sigma_{\min}=0.75\ \mathrm{px},\qquad
\sigma_{\max}=\mathrm{clip}(R/2,\,1.5,\,10)\ \mathrm{px}.
$$

This is a compact-spot prior relative to cell thickness. Widths are still
estimated individually by each Gaussian fit. For $N$ intracellular pixels
and $L=9$ search scales, the SNR reference is

$$
T_{\mathrm{SNR}}=\max\!\left(3,\Phi^{-1}\!\left(1-\frac{0.01}{NL}\right)\right),
\qquad
T_{\mathrm{BIC}}=\max\!\left(10,2\log\frac{\max(1,M)}{0.01}\right),
$$

where $\Phi$ is the standard normal CDF and $M$ is the number of LoG proposals
retained for fitting (up to 64). Larger searches require stronger evidence.
The absolute amplitude cutoff also follows the robust noise estimate, which
is recomputed from the cell and each fit's residuals. The proposal limit is
independent of the fixed **Max spots** limit, which only caps the accepted
results in Auto. Thresholds are never lowered just to fill the requested count.

Auto reduces user inputs; it is not parameter-free. The compact-width prior,
axis-ratio limit of 1.6, and internal reference budget of 0.01 remain fixed.
The Gaussian-tail and BIC rules are application heuristics, **not a guarantee
of a 1% false-positive rate**, especially for correlated or non-Gaussian noise.
The API enables Auto with `auto_tune=true` on `get-cell-e-means-spots`; omitted
or false retains Manual behavior for existing API clients.

These are approximate Gaussian-noise/model-selection criteria, not calibrated
detection probabilities or significance levels. Candidates are fitted
individually, so closely overlapping spots may be missed or merged; diffuse
or elongated signals can fail the width or roundness criteria. Implementation:
[`spot_detection.py`](backend/app/database_manager/spot_detection.py).

## Research Use / Citation

This repository is maintained to support reproducible reporting in research
papers. If you cite this software in a manuscript, include:

- **Software name**: PhenoPixel
- **Author**: Yunosuke Ikeda
- **Contact**: d263846@hiroshima-u.ac.jp
- **Repository URL**: this repository URL
- **Version evidence**: Git commit hash used in the analysis
- **Access date**: date you accessed the repository

Recommended citation:

```text
Ikeda, Y. PhenoPixel: microscopy single-cell extraction and batch phenotype analysis software.
GitHub repository. URL: <repository-url> (accessed <YYYY-MM-DD>), commit <commit-hash>.
```

For reproducibility, report OS/Python/Node versions, dependency snapshots, ND2
metadata or acquisition conditions, extraction parameters, labeling criteria,
Bulk Engine modes, thresholds, export settings, and the exact commit hash.

### Cellpose-SAM

The Mother Machine workflow uses Cellpose `4.2.1.1` with the updated
`cpsam_v2` Cellpose-SAM model for cell segmentation. Analyses that use this
workflow should also cite the Cellpose-SAM paper:

> Pachitariu, M., Rariden, M., & Stringer, C. (2025). Cellpose-SAM:
> superhuman generalization for cellular segmentation. *bioRxiv*,
> 2025.04.28.651001. https://doi.org/10.1101/2025.04.28.651001

Software resources:

- Cellpose package: https://pypi.org/project/cellpose/
- Cellpose source code: https://github.com/MouseLand/cellpose
- Cellpose documentation: https://cellpose.readthedocs.io/

## Development And Quality Checks

Backend checks:

```sh
source ./venv/bin/activate
PYTHONPATH=backend python -m unittest discover backend/tests
```

Frontend checks:

```sh
cd frontend
npm run build
npm run lint
```

To regenerate the Storybook images under `docs/images/`, run the following
script. The README uses separate screenshots and recordings of the running app
in `docs/screenshots/` and `docs/screen-records/`.

```sh
./docs/make_screenshots.sh
```

## Production Build

Build the frontend before serving the app from the backend:

```sh
cd frontend
npm install --legacy-peer-deps
npm run build
cd ../backend
source ../venv/bin/activate
python main.py
```

When `frontend/dist/index.html` exists, `backend/main.py` serves the SPA and
static assets alongside the `/api/v1` API.

## Docker Deploy (Traefik)

`docker/compose.yaml` starts Traefik and the backend container. The current
compose file exposes the backend under `/api/v1/` and mounts persistent backend
data directories.

Create `backend/.env` first:

```sh
cp backend/.env.template backend/.env
```

Environment variables used by local/Docker deployment:

| Variable | Used by | Meaning |
| --- | --- | --- |
| `SLACK_WEHBOOK_URL` | Backend | Optional Slack webhook URL for job notifications. The variable name intentionally matches the current code/template spelling. |
| `BASE_PATH` | Backend | Optional frontend base URL used in Slack notification links. |
| `CELLEXTRACTION_MAX_CONCURRENCY` | Backend | Optional extraction job concurrency limit; defaults to `2`. |
| `SERVER_HOST` | Docker compose / Traefik | Hostname routed to the backend; compose defaults to `localhost` when unset. |
| `TRAEFIK_ACME_EMAIL` | Docker compose / Traefik | Email address for Let's Encrypt certificate registration. |

Start the stack:

```sh
cd docker
docker compose -f compose.yaml up -d --build
```

Traefik uses ports `80` and `443`. Access the hostname set in `SERVER_HOST`;
the API is exposed under `/api/v1`.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Port already in use | Backend defaults to `3000`, frontend to `3001`, docs dev server to `3002`; stop the existing process or change the port. |
| `eslint: command not found` | Install frontend dependencies with `npm install` or `npm install --legacy-peer-deps`. |
| npm peer dependency conflict | Use `npm install --legacy-peer-deps`, matching `docs/make_screenshots.sh`. |
| ND2 upload is rejected | Confirm the file extension is `.nd2` and the filename does not rely on path components. |
| No contours or poor contours | Check layer mode, `param1`, crop size, and preview frames before annotating. |
| OpenCV import/runtime errors | Use the project venv and install `backend/requirements.txt`; Docker also installs `libgl1` and `libglib2.0-0`. |
| SQLite permission errors | Ensure `backend/app/databases/`, `backend/app/extracted_data/`, `backend/app/nd2files/`, and `backend/app/tempdata/` are writable. |

## Tech Stack

Backend:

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

- FastAPI, Uvicorn, and Pydantic for the API layer
- SQLAlchemy and SQLite for database access
- NumPy, OpenCV, Pillow, and Matplotlib for image processing and plotting
- FastMCP for repository/context tooling

Frontend:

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

- React + React Router for the UI
- Vite for dev/build tooling
- Chakra UI and Framer Motion for styling and motion
- Docusaurus docs build under `frontend/docs-site`

## Docs

- [Cell Extraction API](backend/app/cellextraction/README.md)
- [Database Manager API](backend/app/database_manager/README.md)
- [Mother Machine](backend/app/mother_machine/README.md)
- [Bulk Engine API](backend/app/bulk_engine/README.md)
- [Frontend](frontend/README.md)
- [Contributing](CONTRIBUTING.md)

## License

PhenoPixel is released under the MIT License. See [LICENSE](LICENSE) for
details. Third-party dependencies remain under their respective licenses.
