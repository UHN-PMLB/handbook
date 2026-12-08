# How to upload data to Labguru

Use this guide to add PMLB cases, specimens, models, assay records, and banked stocks. Each section below covers adding one record with its Labguru form. To add or update many records at once, see [Bulk import or update records](#bulk-import-or-update-records-cases-specimens-models). See the [Naming Convention](../naming_convention/index.md) for record IDs and the [Labguru schema](../schema/index.md) for field definitions.

!!! note "Create parent records first"
    Follow **Case → Specimen → Model**. Search for the parent before creating a new record. For a model derived from another model, make sure the source model already exists. Assays and stocks can be added once the record they attach to exists.

!!! note "Check required fields where you enter the data"
    Labguru marks required fields on each form. The schema describes everything Labguru stores, including optional fields.

## Add a case if it doesn't exist

**Before you start.** The case is the first record for a patient; specimens and models all link back to it. Look up the case using its PMLB case alias or identifier. If the case is missing, create it.

**Where.** Go to **Dashboard → PMLB Case** and open the **Add New PMLB case** form.

**Required fields.** The form marks `Name`, `sex`, `oncotree_code`, `primary_tumor_site`, and `cancer_type_detailed` as required. See the [case schema](../schema/index.md#pmlb_case).

**Steps**

1. Enter the PMLB case name and relevant identifiers from the approved case record. The form has separate fields for `case_PPID`, `stem_PPID`, `primary_study_id`, `alias.id`, and `patient_ID`. Enter the identifiers that have already been assigned to the case.
2. Complete the required fields using the case information and select **Save**.
3. Reopen the case and verify the name and identifiers before adding a specimen.

**Linking.** The case has no parent in this workflow. Link its specimens from their own records.

## Add a specimen

**Before you start.** Confirm the source case exists and check for an existing specimen record.

**Where.** Go to **Dashboard → PMLB Specimen → Add New Specimen**.

**Required fields.** <!-- TODO: Verify the single-record form. --> Labguru marks `Name`, `sample_class`, `tumor_normal_designation`, `specimen_collection_site`, and the parent case as required. See the [specimen schema](../schema/index.md#pmlb_specimen).

**Steps**

1. Enter the specimen name using the [Naming Convention](../naming_convention/index.md).
2. Enter the specimen class, tumor or normal designation, and collection site from the specimen record.
3. Link the case, save the specimen, and confirm the saved record opens the correct case.

**Linking.** Select the existing `PMLB_case` record as the specimen's parent. <!-- TODO: Confirm how to select the case in the form. -->

## Add an organoid model

**Before you start.** Confirm the source specimen exists. For a xenograft-derived organoid (XDO), also find the source xenograft and confirm its model ID.

**Where.** Go to **Dashboard → PMLB Organoid → Add New Organoid**.

**Required fields.** <!-- TODO: Verify the single-record form. --> Labguru marks `Name`, `sample_class`, and the parent specimen as required. The form also has `organoid_PPID` and `primary_study_name`. See the [organoid schema](../schema/index.md#pmlb_organoid).

**Steps**

1. Search for the full model ID to check whether it already exists. Enter the model ID as the name, for example `PHLC0053.TXO1`. See the [Naming Convention](../naming_convention/index.md) for model and sample ID formats.
2. Set the sample class: `PO` for patient-derived organoids or `XO` for xenograft-derived organoids. <!-- TODO: Confirm the form labels and what to enter in `organoid_PPID` and `primary_study_name`. -->
3. Select the source specimen in **Parent PMLB_specimen**. For an XDO, also select the source xenograft in **Parent PMLB_xenograft**. Save and check the specimen and xenograft links on the saved record.

**Linking.** `Parent PMLB_specimen` is required for every organoid, including XDOs. For an XDO, `Parent PMLB_xenograft` links it to its source xenograft.

## Add a xenograft model

**Before you start.** Confirm the source specimen exists. For an organoid-derived xenograft (ODX), also find the source organoid and confirm its model ID.

**Where.** Go to **Dashboard → PMLB Xenograft → Add New Xenograft**.

**Required fields.** See the [xenograft schema](../schema/index.md#pmlb_xenograft). The schema field list includes `name`, `xenograft_PPID`, `primary_study_name`, `sample_class`, and `host_strain_name`. <!-- TODO: Verify which fields and parent links are required in the form and in the current Excel template. -->

**Steps**

1. Search for the model ID to check for an existing record. Enter the model ID as the name, following the [Naming Convention](../naming_convention/index.md).
2. Complete the required fields from the xenograft record. <!-- TODO: Confirm the sample class options and the expected PPID, study, and host strain values. -->
3. Select the source specimen in **Parent PMLB_specimen**. For an ODX, also select the source organoid in **Parent PMLB_organoid**. Save and check the specimen and organoid links on the saved record.

**Linking.** `Parent PMLB_specimen` is required for every xenograft, including ODXs. For an ODX, `Parent PMLB_organoid` links it to its source organoid.

## Add assay records

**Before you start.** Find the organoid or xenograft that the result belongs to, and confirm the passage.

**Where.** Open the collection for the assay. <!-- TODO: Confirm the collection names and click paths. -->

**Required fields.** Labguru marks `Name` and **Parent PMLB_organoid** as required. We recommend also filling in the fields below.

| Collection | Fields to check |
| --- | --- |
| [Flow](../schema/index.md#flow_assay), [growth](../schema/index.md#growth_assay), [histology](../schema/index.md#histology_assay), [STR](../schema/index.md#str_assay) | `name`, `passage_number`, assay-specific date |
| [Pathogen assay](../schema/index.md#pathogen_assay) | `name`, `passage_number`, `pathogen_assay_type`, `pathogen_assay_date` |

**Steps**

1. Open a new record in the relevant collection. Enter the assay information from the source data.
2. Link the record to the correct model. Save and check the link and passage on the saved record.

**Linking.** Every assay needs a **Parent PMLB_organoid**. Histology, pathogen, and STR records can also link to a **Parent PMLB_xenograft**. <!-- TODO: Verify how to enter the link for each collection. -->

## Add omics records

**Before you start.** Find the specimen, organoid, or xenograft that was sequenced.

**Where.** Open the collection for the sequencing type: RNAseq, WES, ATAC, or WGS (titled **WG** in Labguru). <!-- TODO: Confirm the collection names and click paths. -->

**Required fields.** Only `Name` is required. The forms share most fields, but WES has extra ones. See the [omics schema](../schema/index.md#omics-rnaseq-wes-atac-wgs).

**Steps**

1. Open a new record in the relevant collection. Enter the sequencing information from the source data.
2. Link the record to the sequenced specimen, organoid, or xenograft. Save and check the link on the saved record.

**Linking.** Select the parent in **Parent PMLB_specimen**, **Parent PMLB_organoid**, or **Parent PMLB_xenograft**. All three are optional, but link the record to whatever was sequenced.

## Inventory

Inventory records are the physical vials (stocks) banked for a model. Each vial has its own **Stock ID**, Labguru's system ID for that vial.

### Add new inventory

**Before you start.** Check that the case, specimen, and model the vials belong to already exist. If they don't, add them first using the steps above. Match each vial label to its passage, box, and position on the freezing or transfer sheet.

**Required fields.** Labguru marks `Stock name`, `Inventory collection`, and `collection_protocol` as required, and each stock needs a box or storage location. <!-- TODO: Verify the single-vial form and which collection protocol to select for each PMLB banking workflow. --> See the [Labguru schema](../schema/index.md) for model-level fields such as `PMLB_banked_location`, `PMLB_banked_date`, and `PMLB_banked_by`.

**Add individually**

1. Open the model record, go to the **Stocks** tab, and choose **Add Stock**. You can also add a stock from its box in storage.
2. Enter the stock name and set the stock type to **Vial**. Record the passage and collection protocol.
3. Choose the box and position for the vial. Confirm the box and slot against the physical inventory before saving.
4. Save and check the stock record against the inventory sheet. A stock added from a model record is linked to that model.

**Bulk add**

1. Download the Stocks template from the [Stocks import page](https://ca.labguru.com/system/json_imports/new?class=System%3A%3AStorage%3A%3AStock) (**Storage → Stocks → Import**).
2. Enter one row per vial and keep the column headers. Leave **Stock ID** blank for every new vial.
3. Enter the existing model’s **SysID** in `Inventory item sysID` to link each vial to its model.
4. Enter the exact **Box name** and numeric **Stock position**. A box name that doesn’t match an existing box can create a new one.
5. Import the file from the same page, then check the import summary and the new vials’ boxes and positions.

### Bulk update existing inventory

Use this when vials change, for example when they move from a temporary location to the biobank. We recommend a bulk update:

1. Go to **Storage → Stocks**, select the vials, and choose **Export** to download the current inventory. Keep an untouched copy.
2. Find the vials that need changing.
3. In a working copy, change only the location (box and position).
4. Keep each vial’s **Stock ID** unchanged. This is why you download the current inventory first: the Stock ID tells Labguru which vial to update.
5. Re-import the file from **Storage → Stocks** using **Import/Update**, then check that the new locations match where the vials physically are.

## Bulk import or update records (cases, specimens, models)

Use this when you have many cases, specimens, or models to add or change at once. Labguru provides an Excel template for each collection. For vials, see [Inventory](#inventory).

!!! note "Required columns"
    Required columns are marked with an asterisk in the template, and header notes explain what each column accepts.

**Import pages** (log in to Labguru first):

| Collection | Import page |
| --- | --- |
| Case | [PMLB_case import](https://ca.labguru.com/system/json_imports/new?class=Biocollections%3A%3AGeneric&collection_id=1) |
| Specimen | [PMLB_specimen import](https://ca.labguru.com/system/json_imports/new?class=Biocollections%3A%3AGeneric&collection_id=2) |
| Organoid | [PMLB_organoid import](https://ca.labguru.com/system/json_imports/new?class=Biocollections%3A%3AGeneric&collection_id=3) |
| Xenograft | [PMLB_xenograft import](https://ca.labguru.com/system/json_imports/new?class=Biocollections%3A%3AGeneric&collection_id=10) |
| Stocks | [Stocks import](https://ca.labguru.com/system/json_imports/new?class=System%3A%3AStorage%3A%3AStock) |

### Add new records

1. Open the import page for the collection (see the table above, or **⋯ → Import/Update** on the collection’s index page) and download the blank Excel template.
2. Enter one row per new record and keep the column headers. Leave **System ID** blank for new records.
3. Enter the parent's exact **Name** or **SysID** in the parent column: `Parent PMLB_case` for specimens, `Parent PMLB_specimen` for models, `Parent PMLB_xenograft` for an XDO's source xenograft, and `Parent PMLB_organoid` for an ODX's source organoid.
4. Import the file from the same page. Check the import summary and verify the IDs and parent links. When creating parent and child records in separate imports, check the parent import before starting the child import.

### Update existing records

1. Select the records to change in the relevant collection and choose **Export**. Keep an untouched copy of the export.
2. Edit only the values you need to change in a working copy. Keep each record’s **System ID** and the column headers. Values in the file can overwrite values currently in Labguru.
3. Re-import the file from the same collection using **Import/Update**. Check the import summary and the updated records.
