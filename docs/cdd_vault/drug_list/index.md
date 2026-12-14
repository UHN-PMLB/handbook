# Import your drug list

Register each drug as a molecule before importing plate data, so CDD can match the drug names in your data file.

## Create the list

1. Check **Molecules** to see whether each drug already exists (see [Get batch 002](#get-batch-002)).
2. Make an Excel file with the header `Drug_Name` in the first column, and one drug per row below it.
3. Use the standard drug name, not a synonym or abbreviation. For example, use `Gemcitabine`, not `GEM`. To check a name (for example, AMG 510 is `Sotorasib`), search [Selleckchem](https://www.selleckchem.com/search.html).

## Import the list

1. Go to **Import Data**. Add your Excel file under **Choose File**, choose your project, set the parser type to **Tabular**, and select **Upload File**.
2. Choose **Register new molecules / batches**, then **Structure → without structures**.
3. Map the `Drug_Name` column to **Molecule Name or Synonym**, then select **Apply** and process the file.
4. If there are no errors, accept the import.

## Get batch 002

Drug wells use batch `002`.

<!-- TODO: Confirm whether the Batch column in the data file is entered as 2 or 002. -->

1. Go to **Explore Data → Molecules** and search for the drug.
2. Open the molecule and go to its **Batches** tab.
3. If batch `002` doesn't exist, select **Add a batch** and assign it to your project.
4. If batch `002` exists, select **Edit** and add it to your project.

!!! note "Can't find a molecule?"
    Molecules and batches can be hidden if their project is hidden or unchecked in the **Projects** list on the left.
