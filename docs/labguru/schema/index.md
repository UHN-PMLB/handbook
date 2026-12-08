# Labguru Schema

This page lists every field in PMLB’s Labguru collections: what each field holds, its data type, and whether it is required.
Use it when preparing data to upload, to check that your file has the right columns, that required fields are filled in, and that categorical fields use the allowed values.

**Collections on this page**

| Collection | What it is |
|---|---|
| [`PMLB_case`](#pmlb_case) | Case-level (patient) information |
| [`PMLB_specimen`](#pmlb_specimen) | Material collected from a case |
| [Organoid tissue processing](#organoid-tissue-processing) | How a specimen was processed for organoid culture |
| [`PMLB_organoid`](#pmlb_organoid) | Organoid model record |
| [Organoid media](#organoid-media) | Organoid propagation records for each medium |
| [`PMLB_xenograft`](#pmlb_xenograft) | Xenograft model record |
| [Stocks](#stocks) | Physical vials banked from a specimen or model |
| [Assays](#flow_assay) | Flow, growth, histology, pathogen, STR |
| [Omics](#omics-rnaseq-wes-atac-wgs) | RNAseq, WES, ATAC, WGS |

For how these records link to each other, see the [Labguru overview](../index.md).

**Key fields to know**

- **`sysid`**: Labguru's unique ID for every record.
- **`name`**: the record's name in Labguru.
- **Parent link**: organoids and xenografts link to their parent `PMLB_specimen`, and specimens link to their `PMLB_case`.
- **`sample_class`** (organoid/xenograft): the model code, such as `PO`, `XO` or `OX`.
- **Source model links**: an XDO links to its source xenograft through `Parent PMLB_xenograft`, and an ODX links to its source organoid through `Parent PMLB_organoid`.

Columns:  
- **Required**: Is this field mandatory? (`Yes/No`)  
- **Field Type**: Data type (e.g., string, integer, date)  
- **Input Hint**: Guidance for data entry  
- **Permissible Values**: Allowed controlled vocabulary, if any  

---

## PMLB_case

**Children:** `PMLB_specimen`

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique identifier | |
| name | Yes | string | Case name | |
| case_PPID | No | string | Patient PPID | |
| stem_PPID | No | string | Stem PPID if applicable | |
| primary_study_id | No | string | Study ID | |
| sex | Yes | categorical | Male/Female/Other | Male, Female |
| oncotree_code | Yes | string | Oncotree cancer code | Oncotree codes |
| primary_tumor_site | Yes | string | Tumor site | |
| cancer_type_detailed | Yes | string | Detailed cancer type | |
| smoke_history | No | categorical | Smoking history | Yes/No |
| smoke_pack_year(PY) | No | numeric | Pack-years smoked | |
| ethnicity_self_assessed | No | string | Self-reported | |
| ethnicity_genome | No | string | Genomic inferred | |
| alias.id | No | string | Alternate identifier | |
| patient_ID | No | numeric | Patient number | |

---

## PMLB_specimen

**Parent:** `PMLB_case`  
**Children:** `PMLB_organoid`, `PMLB_xenograft`, `WGS`, `WES`, `RNAseq`, `ATAC`

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique specimen ID | |
| name | Yes | string | Specimen name | |
| associate_study | No | string | Related study | |
| alias.id | No | string | Alternate identifier | |
| sample_class | Yes | categorical | Sample class | Tumor, Normal |
| tumor_normal_designation | Yes | categorical | Tumor/Normal | Tumor, Normal |
| primary_recurrence_metastasis | No | categorical | Clinical designation | Primary, Recurrence, Metastasis |
| TNM_stage | No | string | TNM staging | |
| specimen_collection_site | Yes | categorical | Collection site | Abdomen, Adrenal Gland, Ampulla of Vater, Ascites, Axillary Node, Biliary Duct, Brain, Breast, Chest Wall, Colon, Duodenum, Esophagus, GE Junction, Gastric, Liver, Lung, Lymph Node, Mesothelium, NA, Neck, Omentum, Oral, Ovary, Pancreas, Peritoneum, Pleural Fluid, Rectum, blood, update |
| specimen_collection_date | No | date | yyyy-mm-dd | |
| procedure | No | string | Collection procedure | |
| distributed_specimen_label | No | string | Label | |
| specimen_barcode | No | string | Barcode | |
| specimen_processor | No | string | Person/role | |
| SNAP_status | No | categorical | Frozen in SNAP | Yes/No |
| history_blockID | No | string | Block ID | |
| specimen_weight(g) | No | numeric | Weight in grams | |
| specimen_volume(mL) | No | numeric | Volume in mL | |
| cell_yield(x10^6) | No | numeric | Cell count in million | |
| specimen_comment | No | text | Free text | |

---

## Organoid tissue processing

Records how a specimen was processed for organoid culture.

**Parent:** `PMLB_specimen` (required)

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique ID (assigned by Labguru) | |
| name | Yes | string | Record name | |
| processor | No | string | Person who processed the tissue | |
| date | No | date | yyyy-mm-dd | |
| SNAP_status | No | categorical | Snap-frozen sample made | Y, N |
| SNAP_comment | No | text | Any comments, such as if the SNAP is in other labs | |
| histology_id | No | string | Histology ID | |
| histology_comment | No | text | Any comments, such as if the histology is in other labs | |
| sample_type | No | categorical | Sample type | PDX, patient_biopsy, patient_fluid, patient_tissue |
| weight (g) | No | numeric | Weight in grams | |
| volume (ml) | No | numeric | Volume in ml | |
| cell_yield(x10^6) | No | numeric | Cells × 10^6 | |
| viability (pct) | No | numeric | Percent viable | |
| specimen_label | No | string | Specimen label | |
| pdx_implantation | No | categorical | Tissue was also implanted into a mouse (PDX) | Y, N, NA |

---

## PMLB_organoid

**Parent:** `PMLB_specimen`; also `PMLB_xenograft` for an XDO  
**Children:** `growth_assay`, `pathogen_assay`, `flow_assay`, `STR_assay`, `histology_assay`, `WGS`, `WES`, `RNAseq`, `ATAC`

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique organoid ID | |
| name | Yes | string | Organoid name | |
| organoid_PPID | No | string | Organoid PPID | |
| primary_study_name | No | string | Study name | |
| associate_studies | No | string | Related studies | |
| alias.id | No | string | Alternate ID | |
| sample_class | Yes | categorical | Sample class | |
| source_xenograft_modeID | No | string | Outdated: use `Parent PMLB_xenograft` instead | |
| source_xenograft_passage | No | numeric | Passage number | |
| source_xenograft_collection_date | No | date | yyyy-mm-dd | |
| source_xenograft_collection_note | No | text | Notes | |
| sample_SNAP_status | No | categorical | SNAP frozen | Yes/No |
| sample_histo/blockID | No | string | Block ID | |
| sample_weight(g) | No | numeric | Weight in g | |
| sample_volume(mL) | No | numeric | Volume in mL | |
| sample_cell_yield(x10^6) | No | numeric | Cell count (million) | |
| model_generated_by | No | string | Lab/PI | |
| model_generation_date | No | date | yyyy-mm-dd | |
| media | No | string | Culture medium | |
| split_ratio | No | numeric | Ratio | |
| passage_interval(day) | No | numeric | Days | |
| culture_note | No | text | Notes | |
| long_term_organoid | No | categorical | Stored long term | Yes/No |
| stock_T1_passage# … stock_T10_passage# | No | numeric | Passage number of each stock (T1–T10) | |
| Tier1 | No | categorical | Tier 1 model | Y, N, NA |
| model_category | No | categorical | Model category | DNI, long-term, short-term, pending |
| PMLB_banked_status | No | categorical | Banking status | Banked, Not Banked |
| PMLB_banked_location | No | string | Location | |
| PMLB_banked_comments | No | text | Notes | |
| PMLB_banked_date | No | date | yyyy-mm-dd | |
| PMLB_banked_by | No | string | Person | |
| deposit_distribution_permission | No | categorical | Permission flag | Yes/No |
| tumor_normal_designation | No | categorical | Tumor/Normal | |
| organoid_comment | No | text | Notes | |

---

## Organoid media

Each medium has its own collection, for example **organoid propagation B39**, **O63 (SB)**, **O63 (SB) NRG1**, and **O63 (SB) W R**. All media share the same passage fields. The O63 forms also have product fields.

**Parent:** `PMLB_organoid` (required)

### Shared fields (all media)

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique ID (assigned by Labguru) | |
| name | Yes | string | Record name | |
| p1_date … p10_date | No | date | Date of each passage (p1–p10) | |
| p1_note … p10_note | No | categorical | Outcome of each passage | fail, success |
| p1_ratio … p10_ratio | No | string | Split ratio from the previous passage (e.g. p0:p1 for `p1_ratio`) | |

### Extra fields (O63 media only)

<!-- TODO: Ask Guanqiao whether the O63 product fields are used. -->

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| Manufacturer | Yes | categorical | Select from the list | |
| Catalog number | Yes | string | Maximum 50 characters | |
| Web page | No | string | Product link | |
| Size | No | numeric | Amount, with a unit (e.g. Kg) | |
| Units remarks | No | string | Notes on units | |
| Price | No | numeric | Amount, with a currency | |
| Description | No | text | Notes | |

---

## PMLB_xenograft

**Parent:** `PMLB_specimen`; also `PMLB_organoid` for an ODX  
**Children:** `pathogen_assay`, `STR_assay`, `histology_assay`, `WGS`, `WES`, `RNAseq`, `ATAC`

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique xenograft ID | |
| name | Yes | string | Xenograft name | |
| xenograft_PPID | Yes | string | Xenograft PPID | |
| primary_study_name | Yes | string | Study name | |
| associate_studies | No | string | Related studies | |
| alias.id | No | string | Alternate ID | |
| sample_class | Yes | categorical | Sample class | |
| source_organoid_modeID | No | string | Outdated: use `Parent PMLB_organoid` instead | |
| source_organoid_passage | No | numeric | Passage number | |
| source_organoid_collection_date | No | date | yyyy-mm-dd | |
| sample_SNAP_status | No | categorical | SNAP frozen | Yes/No |
| sample_histo/blockID | No | string | Block ID | |
| sample_weight(g) | No | numeric | Weight in g | |
| model_generated_by | No | string | Lab/PI | |
| model_generation_date | No | date | yyyy-mm-dd | |
| host_strain_name | Yes | string | Host strain | |
| host_strain_nomenclature | No | string | Standard strain name | |
| engraftment_site | No | string | Engraftment site | |
| engraftment_type | No | string | Engraftment type | |
| engraftment_material | No | string | Material used | |
| engraftment_material_status | No | string | Status | |
| pubmed_ID | No | string | PubMed reference | |
| certis_id | No | string | Vendor ID | |

---

## Stocks

Each stock is one physical vial. **Collection** sets the record type (for example PMLB organoid, PMLB specimen, or a cell line), and **Content** selects the record the vial belongs to.

### PMLB fields

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| collection_protocol | Yes | categorical | Banking protocol. `PMLB_tmp` is the PMLB biobank and the most common choice | DNA_Geneaid, PMLBO, PMLB_tmp, RNA_Qiagen, snap_freezing_nitrogen, viable_cryopreservation |
| passage_number | No | integer | Passage of the vial | |
| note | No | text | Notes | |
| inventory_type | No | categorical | What the vial holds | DNA, RNA, tissue |
| frozen_by | No | categorical | Who froze the vial. Choose from the list or type a name | |
| consumed_by | No | string | Who used up the vial | |
| consumed_reason | No | categorical | Why the vial was used up | biobanking, distribution, expansion, failed_QC |

### Standard Labguru fields

- **Required:** Name, Content
- **Optional:** Collection; Type (Tube, Package, Bottle, Vial, Slide, Envelope, Block, Other, Culture box); Concentration, Volume, and Weight (each with a unit and remarks); Units; Stock Color; Barcode; Expiry date; Lot; Owner; Stored/Frozen By; Stored/frozen on; Description

---

## flow_assay

**Parent:** `PMLB_organoid` (required)

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique ID | |
| name | Yes | string | Assay name | |
| passage_number | No | integer | Passage | |
| flow_assay_date | No | date | yyyy-mm-dd | |
| flow_assay_technician | No | string | Technician | |
| CD326 | No | numeric | Expression | |
| mH2K | No | numeric | Expression | |
| CD133 | No | numeric | Expression | |
| flow_assay_comment | No | text | Notes | |

---

## growth_assay

**Parent:** `PMLB_organoid` (required)

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique ID | |
| name | Yes | string | Assay name | |
| passage_number | No | integer | Passage | |
| doubling_rate | No | numeric | Rate | |
| growth_assay_date | No | date | yyyy-mm-dd | |
| growth_assay_technician | No | string | Technician | |
| growth_assay_comment | No | text | Notes | |

---

## histology_assay

**Parent:** `PMLB_organoid` (required), `PMLB_xenograft`

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique ID | |
| name | Yes | string | Assay name | |
| passage_number | No | integer | Passage | |
| histology_assay_date | No | date | yyyy-mm-dd | |
| block_number | No | string | Block ID | |
| histology_results | No | text | Results | |
| IHC | No | string | Immunohistochemistry | |
| histology_assay_technician | No | string | Technician | |
| histology_assay_comment | No | text | Notes | |

---

## pathogen_assay

**Parent:** `PMLB_organoid` (required), `PMLB_xenograft`

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique ID | |
| name | Yes | string | Assay name | |
| passage_number | No | integer | Passage | |
| pathogen_assay_order_number | No | string | Order number | |
| pathogen_assay_type | No | categorical | Type | 9_clear, c.bovis, mycoplasma, others |
| pathogen_assay_date | No | date | yyyy-mm-dd | |
| pathogen_assay_technician | No | string | Technician | |
| pathogen_result | No | categorical | Result (Labguru spells borderline as `boardline`) | NA, boardline, negative |
| pathogen_assay_comment | No | text | Notes | |

---

## STR_assay

**Parent:** `PMLB_organoid` (required), `PMLB_xenograft`

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique ID | |
| name | Yes | string | Assay name | |
| passage_number | No | integer | Passage | |
| STR_assay_date | No | date | yyyy-mm-dd | |
| control | No | string | Control used | |
| control_type | No | string | Control type | |
| %match | No | numeric | Match percentage | |
| STR_assay_technician | No | string | Technician | |
| STR_assay_comment | No | text | Notes | |

---

## Omics (RNAseq / WES / ATAC / WGS)

**Parent:** `PMLB_specimen`, `PMLB_organoid`, `PMLB_xenograft` (all optional)

The four omics forms share most fields. Shared fields are listed first, followed by the extra fields on each form.

### Shared fields

| Field | Required | Field Type | Input Hint | Permissible Values |
|-------|----------|------------|------------|--------------------|
| sysid | Yes | string | Unique ID (assigned by Labguru) | |
| name | Yes | string | Record name | |
| passage_number | No | integer | Passage | |
| library_kit | No | string | Library prep kit | |
| sequencing_platform | No | string | Platform used | |
| sequencing_company | No | string | Vendor | |
| quote_number | No | string | Quote reference | |
| expected_depth | No | numeric | Expected sequencing depth | |
| actual_depth | No | numeric | Achieved sequencing depth | |
| human_genome_depth | No | numeric | Coverage (spelled `humam_genome_depth` on the ATAC form) | |
| read_length | No | numeric | Read length | |
| single_or_paired_end | No | categorical | Single- or paired-end | se, pe (WES: NA, paired, single) |
| sequencing_submitter | No | string | Person who submitted the sample for sequencing | |
| sequencing_submission_date | No | date | yyyy-mm-dd | |
| sequence_pass_qc | No | categorical | QC flag | Y, N, NA |
| fastq_directory | No | string | Directory | |
| fastq_path | No | string | Path | |
| sequence_sample_id | No | string | Sample ID | |

### Extra fields by type

| Type | Field | Field Type | Input Hint | Permissible Values |
|------|-------|------------|------------|--------------------|
| RNAseq | omics_type | categorical | Omics type | RNASeq |
| RNAseq | batch_info | string | Batch information | |
| RNAseq, ATAC, WGS | note | text | Notes | |
| WES | public_database | string | Public database name | |
| WES | public_database_sample_name | string | Sample name in the public database | |
| WES | public_database_sample_accession | string | Sample accession in the public database | |
| WES | mouse_id | string | Mouse ID for a xenograft | |
| WES | DOI | string | e.g. `https://doi.org/10.1158/0008-5472.CAN-17-0582` | |
| WES | is_baseline | categorical | Baseline sample | Y, N, NA |
| WES | intervention_description | string | Intervention description | |

All extra fields are optional. In Labguru, the WGS form is titled **WG**.

---
