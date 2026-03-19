---
title: "NGS"
output: html_document
date: "2026-03-19"
---


# Help Guide

Welcome to the help section. For consolidated documentation covering all Pelorus help sections in one page, please see the [Microscape Observatory](https://github.com/MicroscapeObservatory) Github Wiki.

**For individual tool guidance with screenshot walkthroughs, info-graphics, and step-by-step instructions, please see the *Help* icons in each tool tab.**

This section provides help with the overall workflow of Pelorus including formatting, best practices, example parameter settings, and troubleshooting common problems. Interpretation of results is provided on the Wiki, in individual **Help** icons, and in the full paper for Pelorus, currently under peer-review. We employed three novel microbiome datasetd (DS1-3), available from the [Borealis Dataverse](https://doi.org/10.5683/SP3/X0TKAF), to demonstrate technical application of Pelorus tools in diverse microbiome environments with varied metadata. Demonstration datasets are used as template examples that users can download and use to analagously match formatting of their own data.

***

## Pelorus Inputs, Layout, and Data Preparation

Pelorus uses three data inputs in the context of amplicon sequence data, and optionally, a fourth input of functional trait prediction results (e.g. predicted pathways and gene families). First, the user provides the abundance table of taxa counts for each sample in a standard format that only requires unique identifiers for samples (“sampleId”) and taxa (“asvId” or “otuId”). Abundance tables can be loaded with samples as rows (the default expected) or with samples indicated as columns via a checkbox. Second, users input metadata observations/measurements paired with sample abundance data via the sampleId identifier. Metadata should include any characteristics relevant to the underlying research questions and objectives, and individual variables can be selected as either categorical or continuous inputs. Third, users supply the taxonomy table as a separate input to link ASV identifiers with their full taxonomic classification assigned via post-sequencing bioinformatics processing. The taxonomy input file can be loaded with separate columns for taxonomic ranks or one column of semicolon-delimited ranks and an adjacent column of ASV/OTU unique identifiers (“asvId”/“otuId”). This single column taxonomy header must be “taxonomy”. Finally, an output table from Phylogenetic Investigation of Communities by Reconstruction of Unobserved States (PICRUSt2) can additionally be uploaded to annotate samples with predicted functional abundances based only on marker gene sequences. The figure below displays a simple graphic summary of these inputs for quick reference.

Comma separated values (.csv) and tab separated values (.tsv or .txt) are acceptable delimiters for all file inputs. Within these, there must be a single header row at the top with unique, non-empty column names (no duplicates or missing values). Missing CSV and TSV entries such as “,,” or “\t\t” are converted to NA values and names and identifiers are case-sensitive (e.g., “sampleId” and “SampleID” are different names). Spaces are allowed in column names but are converted to periods (“.”), it is best practice to avoid using spaces in identifiers.  Metadata covariates are automatically determined to be categorical or continuous based on whether all values are numeric, excluding missing values (NAs). Data entries “<LOD” or “<LOQ”, which commonly denote values below limits of detection or quantification, are replaced with 0. Any selected variable named “date” is also automatically formatted as a date. A warning notification is given if date variables are not correctly input as standard year, month, day format (YYYY-MM-DD). Covariates with non-numeric values default to categorical designation. Missing values can be left as blanks or encoded as “NA”.

The Pelorus layout is structured such that the left sidebar displays a navigation menu, sample data inputs, and sample settings (i.e., selection, filtering, and sorting) that update the input datasets in real time. The Metadata menu allows modification of associated metadata. The top header bar displays error and warning messages for data inputs and formatting as well as settings for sequence variable preparation including agglomeration of taxa, decontamination of sequences, exclusion or selection of specific sequences (e.g., via taxonomic rank), and generation of result files and visualizations. The main body of the interface contains tabs and sub-tabs for analysis tools as well as settings and options for each method, explained in the next sections and Help windows.

***

1. The **Welcome** menu **(You are here)** contains an *About* tab for Pelorus, *Demonstration Data*, and *Contact* information.<br/>
The **Exploration** menu is the main interface for data exploration and analysis tools.

2. The **Metadata** menu displays uploaded metadata in a table viewer.<br/>
Forthcoming version updates of Pelorus will include tools in the **Dynamics** and **Prediction** menus.<br/>
A ChatGPT AI assistant (AI Chat) is also available from the sidebar, pre-prompted to serve as a search engine for quickly and concisely summarizing information from multiple cross-referenced sources about taxa, genes, pathway functions, etc. in a microbiological framing. 

3. Agglomerate ASVs/OTUs at a selected taxonomic rank

4. The decontamination menu contains options for decontamination based on negative control (NC) samples via simple subtraction of NC counts from non-control observations or the R , *decontam* package. The latter uses NC samples and/or DNA concentrations for identification and removal of contaminant sequences from the abundance table. Use the dropdown menus to select your metadata column specifying NCs or sample DNA concentration measurements. Then select the method for decontamination (e.g., Simple Subtraction) and click *Decontaminate* . 

5. Exclude specified ASVs at any taxonomic level or select only those ASVs specified, to the exclusion of all others. For example, the screenshot shows genera *Bacillus, Enterococcus, Escherichia-Shinhella, etc...* selected. Use the switches at the bottom of the menu to execute this selection. 

6. The header contains a display of the working dataset (e.g., Raw counts, Agglomerated data, Decontaminated data), and a *Reset* button to reset the working dataset to the initial raw data uploaded. 

7. The right side header menu identifies the user account being used and has buttons for downloading zip files of result tables and figures produced. Use the *Save* switches at the bottom of each tool tab to include results in the downloadable zip file. Alternatively, most plots can be saved directly from the interactive plot interfaces. 

[[images/abc_help1.png]]

<img width="1280" height="720" src="https://github.com/user-attachments/assets/84071492-72b7-445d-b9ac-823c17f84043" />

### Data Inputs

1. **Data input:** Upload sample counts table of sequence variables (e.g., ASVs/OTUs) in required format. Select the checkbox for *Samples as columns* if your samples are columns.

2. **Data input:** Upload metadata file in required format.

3. **Data input:** Upload taxonomy table in one of two admissable format.

<img width="1280" height="720" alt="Help graphic for data input" src="https://github.com/user-attachments/assets/35ae9c3b-2a0a-48a5-84bf-31325c90eadb" />

### Best Practices

Depending on your underlying research question and the metadata you have available, there are many ways to approach microbiome data using Pelorus. In general, the flowchart below provides guidance on some best practices users have often reported for exploratory analysis.

1. **Input:** Format and upload data files according to instructions above.<br/>**Data preparation** frequently involves loading input files, checking any warning/error notifications (discussed in the troubleshooting section), reformatting or modifying data files as required, or making several decisions about your data. Decisions include filtering samples based on metadata, selecting sequence variables based on a quantile range of abundance/prevalence/rarity, agglomeration of ASVs, decontamination, or exclusion of specific sets of variables based on their identity (e.g., specific taxa within a rank).<br/>
Note that the **quantile range type** has three options. *Abundance*  selects which variables have abundance in samples between the user specified range, *Prevalence* selects which variables have abundance >0 (presence) in samples between this range, and *Rarity* selects variables with relative abundance between this range in at least one sample (i.e., conditionally rare taxa). The **quantile range type** is only located in the PPCA tab but applies to all quantile range selections in Pelorus.<br/>
At this stage, users should also consider if their metadata is formatted in a way that is relevant to their research/operational questions. For example, additional metadata columns might be needed for discretizing the continuous numerical values of an existing variable column into categories/levels.

2. Visualize data using a PPCA ordination plot showing relationships and clusters within sample communities. Explore communities at the sample level via colour, shape, and hover-over labels from metadata. Explore communities at the genus level via plotting loadings with largest influence and relevant functions.

3. Select individual samples or clusters on the interactive PPCA plot to create indicators for sample groups of further investigation.

4. Run differential abundance (DA) diagnostics using *radEmu* and metadata sample categories, or PPCA selected groups, to compare DA genera to large loading genera from PPCA. The DA test can take longer to run so it is best practice to test a smaller number of variables with larger DA estimates and smaller errors from the initial *radEmu* assessment plot. Alternatively, a subset of taxa selected by quantile range can be used to reduce computation time.

Alpha diversity assessments and tests provide useful summaries to establish trends in the number of different taxa present (richness) and how evenly abundances are distributed (Shannon index) within samples and sample groups.

5. Explore potential sub-communities and compare their composition to sets of taxa identified from PPCA and DA. Depending on samples size, comparing two to five assemblages with appropriate x- and y- axis metadata can reveal important community structures. In the absense of metadata, PPCA may provide interesting sample groups to visualize assemblages.

If biomarker discovery is a research objective, SuR(F) may additionally identify predictors from thousands of candidate sequence variables. SuRF can also take longer to run and requires more computational resources. Unless sample size is smaller (10<N<50), it is currently best practice to run Variable ranking (SuR) or Variable selection (SuRF) with a specific set of candidate taxa using the Exlusion data preparation menu.

6. Collate results from steps 2-6 and intepret if abundance data or metadata should be further filtered or modified to rerun a more targeted analysis

7. **Output:** Save or download results (tables and figures) directly from interactive plots or using the Save switches at the bottom of each tab.

<img width="1280" height="720" src="https://github.com/user-attachments/assets/e4c01a9e-bf8a-4557-8ec3-347b69c2025d" />

### Example Parameter Settings

A major purpose of Pelorus is to simplify parameter settings for non-expert users in microbiome statistical analysis. As new methods develop and replace older tools, settings will be adjusted but we will always strive to keep the interface accessible.<br/>
Although not a parameter, users can also choose to filter their variables by setting a quantile range of abundance, prevalence, or rarity of sequences. Abundance quantile values are displayed to help users determine appropriate cutoff thresholds. For example, for demonstration dataset DS1, the loaded abundance data only has OTUs with counts greater than one around the 35th percentile. Therefore, users seeking to explore taxa with more than a single count should set the abundance range to cover the quantile interval 0.35 to 1.

#### Community-Wide (PPCA)

