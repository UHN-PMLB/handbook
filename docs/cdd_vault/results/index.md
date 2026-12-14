# View results

## Open the readout

1. Go to **Explore Data → Protocols** and open your protocol.
2. Select the run date you used. If several runs share a date, use the conditions you entered to find yours.

## Assign controls

1. Open the run's **Run Details** tab.
2. Under **Add Control Layout for Plate**, select your plate. Make sure it is the same name as the `Assay_Plate_Name` in your file, so the controls go on the right plate.
3. Click wells to mark them as a **positive control**, **negative control**, or **reference molecule**. Click a row or column header to mark the whole row or column. In the layout from [the import example](../import_data/index.md#example), the negative controls are the DMSO wells in rows L to N of every second column.

![384-well control layout with negative controls marked in rows L to N of columns 16, 18, 20, and 22](../images/control-layout.png)

*Negative controls (blue) in rows L to N of every second column. `M` marks wells with a drug.*

## View readouts

1. Scroll back up and select **View readouts**.
2. Use **Customize your report** to change which columns are shown. See [Choose which values to show](#choose-which-values-to-show).

## Drug response curves

![A dose-response curve with the 50% line crossing the curve at the IC50](../images/dose-response-curve.png)

*A typical curve. The horizontal line marks 50%, and where it meets the curve is the IC50.*

For each drug, CDD plots the **readout % negative control** against **Molecule 1 Concentration (uM)** and fits an S-shaped dose-response curve (a four-parameter Hill fit). The controls you assign set what counts as 100%, so assign them before reading the results.

### What the values mean

We mostly use **IC50**. Turn on the other values when you need them.

| Value | What it means |
|-------|---------------|
| **IC50 (uM)** | The concentration that reduces the signal to 50% of the negative control. A lower IC50 means a more potent drug. |
| IC99 (uM) | The concentration that reduces the signal to 1% of the negative control. |
| Area under the curve | The overall response across all tested doses. |
| Hill slope | How steep the curve is. |
| Maximum response (%) | The largest effect the fitted curve reaches. |

!!! note "IC50 shown as \"> 200\""
    A value such as `> 200` means the curve never dropped to 50% within the tested doses, so the IC50 is above the highest concentration tested.

If a point or a curve fit looks wrong, see [Fix outliers and overrides](../visualization/index.md#fix-outliers-and-overrides).

### Choose which values to show

1. Go to **Explore Data → Protocols**, open your protocol, and select **View all readouts**.
2. Select **Customize your report**.
3. Under your readout (for example **Readout Colorectal**), tick the values you want to show and untick the ones you don't. Use **All** or **None** to change the whole section at once.
4. Select **Update report** at the bottom.

In our protocols, the report usually shows readout % negative control, Molecule 1 Concentration, Model, IC50, IC99, Area under the curve, Hill slope, Maximum response, and the curve plot. Other useful options include **Passage**, **Run Date**, **R squared** (how well the curve fits), and the **IC50 CI** (confidence interval).

## Export to Excel

1. Use **Customize your report** to choose the columns. The export includes only the columns that are ticked.
2. Export the readouts and choose Excel:
    - **Every run:** on the protocol page, select **Export readouts for this protocol**.
    - **One run:** open the run's **Run Details** and select **Export readouts**.
    - **Selected molecules:** in the readout report, tick the molecules and select **Export**.

Each row in the export is one well, so the curve values (such as IC50) repeat on every row for the same drug. If the plot column is ticked, each row also includes the curve image. Values CDD couldn't calculate appear as text, for example `(IC99 could not be calculated)`.

