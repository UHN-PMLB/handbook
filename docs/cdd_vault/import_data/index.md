# Import your data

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
| `Model` | The standardized model ID, such as `XDO0379.TXO` or `EAC0052.TPO`. See the [Naming Convention](../../labguru/naming_convention/index.md). |
| `Passage` | The passage of the organoid when tested. Leave blank if unknown. |
| `Date` | The date of the assay. Leave blank if unknown. |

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
| `Model` | Model (readout) |
| `Passage` | Passage (readout) |

When you map `Luminescence`, choose your protocol and readout definition.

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
