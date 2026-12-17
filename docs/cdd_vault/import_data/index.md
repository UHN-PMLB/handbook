# Import your data

## Format your data

Name the Excel file `PMLBID_p#`, using the model ID and passage, for example `CSC0421.TPO_p15`. Use `Pn` if the passage is unknown.

Each row is one well. Use these columns (see [Example](#example) below):

| Column | What it holds |
|--------|---------------|
| `file_name` | The original raw file the data came from, for tracking. |
| `Assay_Plate_Name` | The plate or experiment name used to group wells in CDD. Must be unique (see below). |
| `Assay_Plate_Well` | The well location, such as `C3` or `D10`. |
| `Luminescence` | The raw plate-reader value for the well. |
| `Batch` | `2` for drug wells (batch 002 in CDD). Leave blank for negative controls. |
| `Compound1` | The main drug in the well. |
| `Concentration1` | The concentration of `Compound1`. |
| `Compound2` | The second drug for a combination treatment. Leave blank for single drugs. |
| `Concentration2` | The concentration of `Compound2`. |
| `Co-treatment` | The vehicle or control condition, usually `DMSO`. |
| `Model` | The standardized model ID, such as `XDO0379.TXO` or `EAC0052.TPO`. See the [Naming Convention](../../labguru/naming_convention/index.md). |
| `Passage` | The passage of the organoid when tested. Leave blank if unknown. |
| `Date` | The date of the assay. Leave blank if unknown. |

!!! warning "Keep plate names unique"
    CDD creates one plate for each `Assay_Plate_Name`, and you choose the plate by that name when you assign controls. If you test the same model again in a different run or on a different plate, give it a new name (for example, add the run or date) so the data doesn't get mixed up. Use names you will recognize later.

### From the plate reader to the import file

The plate reader gives a file laid out like the plate: rows `A` to `P`, columns `1` to `24`, with one luminescence value per well. The import file lists the same wells as rows instead. Layouts can differ between experiments, so check your plate map.

1. Find your block of wells. The plate name is written above it (for example `CSC.421`), and becomes `Assay_Plate_Name`. One plate can hold blocks for more than one model, so copy only the wells for yours.
2. Make one row per well. `Assay_Plate_Well` is the row letter plus the column number (for example `C15`), and `Luminescence` is the value in that well.
3. Fill in the drug, `Batch`, and `Concentration1` for each well from your plate map. Leave them blank for the DMSO control wells.
4. Use the raw values, not the **Normalized data** block below the plate. CDD normalizes the data using the controls you assign.

### Example

In this layout, each drug fills two columns of the block. The first 21 wells (`C15` to `N15`, then `C16` to `K16`) hold the doses from highest to lowest, and the last three wells (`L16` to `N16`) are DMSO controls.

| Assay_Plate_Well | Luminescence | Batch | Compound1 | Concentration1 | Co-treatment | Model | Passage | Date |
|---|---|---|---|---|---|---|---|---|
| C15 | 24155 | 2 | 5-fluorouracil | 199.9547 | DMSO | CSC0421.TPO | 15 | 4/30/2026 |
| D15 | 54595 | 2 | 5-fluorouracil | 126.1686 | DMSO | CSC0421.TPO | 15 | 4/30/2026 |
| … | | | | | | | | |
| K16 | 272515 | 2 | 5-fluorouracil | 0.01488888 | DMSO | CSC0421.TPO | 15 | 4/30/2026 |
| L16 | 241175 | | | | DMSO | CSC0421.TPO | 15 | 4/30/2026 |
| M16 | 245173 | | | | DMSO | CSC0421.TPO | 15 | 4/30/2026 |
| N16 | 260810 | | | | DMSO | CSC0421.TPO | 15 | 4/30/2026 |

Every row also has the same `file_name` and `Assay_Plate_Name` (`CSC.421`). This file would be saved as `CSC0421.TPO_p15`.

## Upload the file

Go to **Import Data**. Add your Excel file under **Choose File**, choose your project, set the parser type to **Tabular**, and select **Upload File**.

## Create a mapping template

Map each column to a CDD field. Set `file_name` to **Do not import**. Map the rest as follows:

| Column | CDD field |
|--------|-----------|
| `Assay_Plate_Name` | Plate Name |
| `Assay_Plate_Well` | Well Location |
| `Luminescence` | Readout (your protocol's readout definition) |
| `Batch` | Batch Name |
| `Compound1` | Molecule Name or Synonym |
| `Concentration1` | Molecule 1 Concentration (uM) |
| `Compound2` | Molecule Name or Synonym (combinations only) |
| `Concentration2` | Molecule 2 Concentration (uM) (combinations only) |
| `Model` | Model (readout) |
| `Passage` | Passage (readout) |

![Mapping summary showing each column and the CDD field it maps to](../images/mapping-summary.png)

*A saved mapping template. Your protocol name will be different from "Readout Lung".*

When you map `Luminescence`, choose your protocol and readout definition. For a drug combination, put the second drug in `Compound2` and `Concentration2`.

!!! tip "Save your template"
    Save the mapping template so you don't have to map the columns every time. If only one template applies, CDD selects it automatically.

## Create a new run

1. Next to your protocol, select **Create a new run**.
2. Fill in:
    - **Date**: the date of the run.
    - **Person**: your name.
    - **Conditions**: the file name, for example `CSC0421.TPO_p15`.
3. If everything is green, select **Process File**.
4. Commit the import if the records are accepted. Reject it if records are rejected, fix the file, and import again.

## Fix or redo an import

Every uploaded file is listed under **Import Data**, with its date, project, and status (for example **Imported**).

- **Import with errors or cancelled:** expand the file and select **Delete** (shown in red), then fix the file and upload it again.
- **Replacing data that was already imported:** delete the run first, then import the new file.

To delete a run:

1. Go to **Explore Data → Protocols** and open your protocol.
2. On the **Run Data** tab, select the run date.
3. Open **Run Details** and select **Delete this run** on the left.

!!! warning "Delete the run, not the protocol"
    The protocol page also has **Delete this protocol**. That deletes the whole protocol with every run in it, not just yours.
