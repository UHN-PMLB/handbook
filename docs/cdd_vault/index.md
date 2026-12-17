# CDD Vault

[CDD Vault](https://www.collaborativedrug.com/) is a cloud database for drug screening data. PMLB uses it to store drug lists and plate-reader results, and to fit drug response curves for each model. The PMLB vault is called **PMLB Core**.

## Workflow at a glance

1. [Set up a project and protocol](setup/index.md)
2. [Import your drug list](drug_list/index.md)
3. [Import your data](import_data/index.md)
4. [View results](results/index.md): assign controls and read drug response curves
5. [Visualize and export curves](visualization/index.md)

## Key terms

| Term | What it means |
|------|---------------|
| **Project** | A folder that groups data and controls who can see it, for example `colorectal_cancer` or `Lung_cancer`. |
| **Molecule** | A registered drug. Each molecule gets an ID such as `PMLB-0002127`. |
| **Batch** | One preparation or shipment of a molecule, numbered `001`, `002`, and so on. |
| **Protocol** | An experiment type. It defines what is measured. |
| **Readout definition** | One value measured in a protocol, such as luminescence. |
| **Run** | One set of data imported into a protocol, identified by its date. |
| **Plate** | A group of wells created from the `Assay_Plate_Name` in your import file. Control layouts are set per plate. |
| **Control layout** | Which wells on a plate are controls. CDD uses them to calculate the percent of negative control. |
