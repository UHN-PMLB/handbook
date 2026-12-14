# CDD Vault

[CDD Vault](https://www.collaborativedrug.com/) is a cloud database for drug screening data. PMLB uses it to store drug lists and plate-reader results, and to fit drug response curves for each model. The PMLB vault is called **PMLB Core**.

This page walks through the full workflow: set up a project and protocol, import your drug list, format and import your data, then view the results.

## Key terms

| Term | What it means |
|------|---------------|
| **Project** | A folder that groups data and controls who can see it, for example `colorectal_cancer` or `Lung_cancer`. |
| **Molecule** | A registered drug. Each molecule gets an ID such as `PMLB-0002127`. |
| **Batch** | One preparation or shipment of a molecule, numbered `001`, `002`, and so on. |
| **Protocol** | An experiment type. It defines what is measured. |
| **Readout definition** | One value measured in a protocol, such as luminescence. |
| **Run** | One set of data imported into a protocol, identified by its date. |
| **Control layout** | Which wells on a plate are controls. CDD uses them to calculate the percent of negative control. |

## Create a project

1. Go to **Explore Data**.
2. Open **Create a new ...** and choose **Project**.

## Create a protocol (readout)

1. Go to **Explore Data**, open **Create a new ...**, and choose **Protocol**.
2. Choose your project. You don't need to select a form.
3. Name the protocol after the readout, for example `Readout_Organ`.
4. Open the **Protocol Details** tab and select **Create a new readout definition**.

## Import your drug list

### Create the list

1. Check **Molecules** to see whether each drug already exists (see [Get batch 002](#get-batch-002)).
2. Make an Excel file with the header `Drug_Name` in the first column, and one drug per row below it.
3. Use the standard drug name, not a synonym or abbreviation. For example, use `Gemcitabine`, not `GEM`. To check a name (for example, AMG 510 is `Sotorasib`), search [Selleckchem](https://www.selleckchem.com/search.html).

### Import the list

1. Go to **Import Data**. Add your Excel file under **Choose File**, choose your project, set the parser type to **Tabular**, and select **Upload File**.
2. Choose **Register new molecules / batches**, then **Structure → without structures**.
3. Map the `Drug_Name` column to **Molecule Name or Synonym**, then select **Apply** and process the file.
4. If there are no errors, accept the import.

### Get batch 002

Drug wells use batch `002`.

<!-- TODO: Confirm whether the Batch column in the data file is entered as 2 or 002. -->

1. Go to **Explore Data → Molecules** and search for the drug.
2. Open the molecule and go to its **Batches** tab.
3. If batch `002` doesn't exist, select **Add a batch** and assign it to your project.
4. If batch `002` exists, select **Edit** and add it to your project.

!!! note "Can't find a molecule?"
    Molecules and batches can be hidden if their project is hidden or unchecked in the **Projects** list on the left.

## Format your data

Name the Excel file `PMLBID_p#`, using the model ID and passage, for example `CSC0421.TPO_p15`. Use `Pn` if the passage is unknown.

Each row is one well. Use these columns:

| Column | What it holds |
|--------|---------------|
| `file_name` | The original raw file the data came from, for tracking. |
| `Assay_Plate_Name` | The plate or experiment name used to group wells in CDD. |
| `Assay_Plate_Well` | The well location, such as `C3` or `D10`. |
| `Luminescence` | The raw plate-reader value for the well. |
| `Batch` | The drug batch (usually 002). Leave blank for negative controls. |
| `Compound1` | The main drug in the well. |
| `Concentration1` | The concentration of `Compound1`. |
| `Compound2` | The second drug for a combination treatment. Leave blank for single drugs. |
| `Concentration2` | The concentration of `Compound2`. |
| `Co-treatment` | The vehicle or control condition, usually `DMSO`. |
| `Model` | The standardized model ID, such as `XDO0379.TXO` or `EAC0052.TPO`. See the [Naming Convention](../labguru/naming_convention/index.md). |
| `Passage` | The passage of the organoid when tested. Leave blank if unknown. |
| `Date` | The date of the assay. Leave blank if unknown. |

## Import your data

### Upload the file

Go to **Import Data**. Add your Excel file under **Choose File**, choose your project, set the parser type to **Tabular**, and select **Upload File**.

### Create a mapping template

Map each column to a CDD field. Set `file_name` to **Do not import**. Map the rest as follows:

| Column | CDD field |
|--------|-----------|
| `Assay_Plate_Name` | Plate Name |
| `Assay_Plate_Well` | Well Location |
| `Luminescence` | Readout (your protocol's readout definition) |
| `Batch` | Batch Name |
| `Compound1` | Molecule Name or Synonym |
| `Concentration1` | Molecule 1 Concentration (uM) |
| `Model` | Model (readout) |
| `Passage` | Passage (readout) |

When you map `Luminescence`, choose your protocol and readout definition.

!!! tip "Save your template"
    Save the mapping template so you don't have to map the columns every time. If only one template applies, CDD selects it automatically.

### Create a new run

1. Next to your protocol, select **Create a new run**.
2. Fill in:
    - **Date**: the date of the run.
    - **Person**: your name.
    - **Conditions**: the file name, for example `CSC0421.TPO_p15`.
3. If everything is green, select **Process File**.
4. Commit the import if the records are accepted. Reject it if records are rejected, fix the file, and import again.

## View your data

### Open the readout

1. Go to **Explore Data → Protocols** and open your protocol.
2. Select the run date you used. If several runs share a date, use the conditions you entered to find yours.

### Assign controls

1. Open the run's **Run Details** tab.
2. Under **Add Control Layout for Plate**, select your plate. It matches `Assay_Plate_Name` in your file.
3. Click wells to mark them as a **positive control**, **negative control**, or **reference molecule**. Click a row or column header to mark the whole row or column.

### View readouts

1. Scroll back up and select **View readouts**.
2. Use **Customize your report** to change which columns are shown. See [Choose which values to show](#choose-which-values-to-show).

## Drug response curves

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

If a point or a curve fit looks wrong, see [Fix outliers and overrides](#fix-outliers-and-overrides).

### Choose which values to show

1. Go to **Explore Data → Protocols**, open your protocol, and select **View all readouts**.
2. Select **Customize your report**.
3. Under your readout (for example **Readout Colorectal**), tick the values you want to show and untick the ones you don't. Use **All** or **None** to change the whole section at once.
4. Select **Update report** at the bottom.

By default, the report shows readout % negative control, Molecule 1 Concentration, Model, IC50, IC99, Area under the curve, Hill slope, Maximum response, and the curve plot. Other useful options include **Passage**, **Run Date**, **R squared** (how well the curve fits), and the **IC50 CI** (confidence interval).

## Visualize and export curves

To compare curves, tick the molecules in the readout report and select **Launch Visualization**. The plot opens in **CDD Visualization**, with one curve per run. The legend lists each run by date.

### Curve details

The **Curve details** panel on the right shows one curve at a time. Use the arrows next to **Curve** to move between curves. For each curve it shows the molecule, batch, protocol, run, and the fitted values (IC50, IC99, EC50, Hill slope, R², minimum, maximum, curve class, and N).

Under **Settings** in the panel, you can change the curve's color, marker, and line style. Tick **Hide curve** to remove it from the plot.

### Fix outliers and overrides

Select **Edit Outliers & Override** at the bottom of the panel. For the selected curve, you can:

- **Override** the IC50, IC99, or EC50 instead of using the calculated value (**Do Not Override** keeps the calculated value).
- Fix the curve's **Min**, **Max**, or **Slope** instead of using the **best fit**.
- Add a **Comment** explaining the change.
- **Hide** the curve.

### Plot settings

Select the gear icon at the top left of the plot to:

- Switch to summary curves
- Hide the grid, intercepts, or outliers
- Show whiskers as standard deviation or SEM, or show individual replicates
- Add an arbitrary line
- Add a secondary axis from another protocol

### Change labels and download the plot

Select **PNG** or **PDF** at the top of the plot. In the **Download** window, you can:

- Add a **Plot title**.
- Rename the **X** and **Y** axis labels.
- Change the plot size, font sizes, and line weight.
- Choose which **Legend labels** to show, and rename them by editing the text boxes.
- Choose whether to include the CDD logo.

Then select **Download**.

<!-- TODO: Confirm where the axis scale option is in the export options and how to use it. -->
