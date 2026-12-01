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
3. Link the specimen. For an XDO, enter the source xenograft’s model ID in `source_xenograft_modeID`. Save and check the specimen and source details on the saved record.

**Linking.** Select the source specimen as the organoid's parent. This is required for every organoid, including XDOs. Labguru also has a separate `Parent PMLB_xenograft` link for an XDO's source xenograft. <!-- TODO: Confirm when PMLB fills this separate parent link and how staff select both records in the form. -->

## Add a xenograft model

**Before you start.** Confirm the source specimen exists. For an organoid-derived xenograft (ODX), also find the source organoid and confirm its model ID.

**Where.** Go to **Dashboard → PMLB Xenograft → Add New Xenograft**.

**Required fields.** See the [xenograft schema](../schema/index.md#pmlb_xenograft). The schema field list includes `name`, `xenograft_PPID`, `primary_study_name`, `sample_class`, and `host_strain_name`. <!-- TODO: Verify which fields and parent links are required in the form and in the current Excel template. -->

**Steps**

1. Search for the model ID to check for an existing record. Enter the model ID as the name, following the [Naming Convention](../naming_convention/index.md).
2. Complete the required fields from the xenograft record. <!-- TODO: Confirm the sample class options and the expected PPID, study, and host strain values. -->
3. Link the specimen. For an ODX, record the source organoid’s model ID. Save and verify the source details.

**Linking.** The specimen is the model’s source record. For an ODX, enter the source model ID in `source_organoid_modeID`. <!-- TODO: Confirm the specimen selector and whether the form has a separate parent organoid link. -->

## Add assay or sequencing records

**Before you start.** Find the specimen, organoid, or xenograft that the result belongs to. Confirm the passage where applicable.

**Where.** Open the collection for the assay or sequencing method. <!-- TODO: Confirm the collection names and click paths. -->

**Required fields.** Use the following field list to prepare the assay data. <!-- TODO: Verify the required markers for each form and import template. -->

| Collection | Fields to check |
| --- | --- |
| [Flow](../schema/index.md#flow_assay), [growth](../schema/index.md#growth_assay), [histology](../schema/index.md#histology_assay), [STR](../schema/index.md#str_assay) | `name`, `passage_number`, assay-specific date |
| [Pathogen assay](../schema/index.md#pathogen_assay) | `name`, `passage_number`, `pathogen_assay_type`, `pathogen_assay_date` |
| [ATAC, RNAseq, WGS, WES](../schema/index.md#atac-rnaseq-wgs-wes) | `name`, `passage_number`, `library_kit`, `sequencing_platform`, `read_length`, `single_or_paired_end` |

**Steps**

1. Open a new record in the relevant collection. Enter the assay or sequencing information from the source data.
2. Link the record to the correct specimen or model. Save and check the link and passage on the saved record.

**Linking.** Select the parent appropriate to the assay. <!-- TODO: Verify the parent choices and how to enter the link for each collection. -->

## Inventory

Inventory records are the physical vials (stocks) banked for a model. Each vial has its own **Stock ID**, Labguru's system ID for that vial.

### Add new inventory

**Before you start.** Check that the case, specimen, and model the vials belong to already exist. If they don't, add them first using the steps above. Match each vial label to its passage, box, and position on the freezing or transfer sheet.

**Required fields.** Labguru marks `Stock name`, `Inventory collection`, and `collection_protocol` as required, and each stock needs a box or storage location. <!-- TODO: Verify the single-vial form and which collection protocol to select for each PMLB banking workflow. --> See the [Labguru schema](../schema/index.md) for model-level fields such as `PMLB_banked_location`, `PMLB_banked_date`, and `PMLB_banked_by`.

**Add individually**

1. Open the model record and choose **Add Stock**.
2. Enter the stock name and set the stock type to **Vial**. Record the passage and collection protocol.
3. Choose the box and position for the vial. Confirm the box and slot against the physical inventory before saving.
4. Save and check the stock record against the inventory sheet. A stock added from a model record is linked to that model.

**Bulk add**

1. Download the Stocks template from **Storage → Stocks → Import**. <!-- TODO: Link the Stocks Excel template here once it is added to the handbook. -->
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

### Add new records

1. Download the blank Excel template from the relevant collection (**⋯ → Import/Update** on the collection’s index page).
2. Enter one row per new record and keep the column headers. Leave **System ID** blank for new records.
3. Enter the parent's exact **Name** or **SysID** in the parent column: `Parent PMLB_case` for specimens, `Parent PMLB_specimen` for models, and `Parent PMLB_xenograft` for an XDO's source xenograft.
4. Import the file from the same page. Check the import summary and verify the IDs and parent links. When creating parent and child records in separate imports, check the parent import before starting the child import.

### Update existing records

1. Select the records to change in the relevant collection and choose **Export**. Keep an untouched copy of the export.
2. Edit only the values you need to change in a working copy. Keep each record’s **System ID** and the column headers. Values in the file can overwrite values currently in Labguru.
3. Re-import the file from the same collection using **Import/Update**. Check the import summary and the updated records.
