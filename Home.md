# Public Access Login

Username: MOSOM<br/>
Password: c1t1z3n-$c13nc3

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

<img src="images/menu_help1.png" width = "100%" height = "auto">

### Data Inputs

1. **Data input:** Upload sample counts table of sequence variables (e.g., ASVs/OTUs) in required format. Select the checkbox for *Samples as columns* if your samples are columns.

2. **Data input:** Upload metadata file in required format.

3. **Data input:** Upload taxonomy table in one of two admissable format.

<img src="images/file_input_formats.png" width = "100%" alt="Help graphic for data input">

### Best Practices

Depending on your underlying research question and the metadata you have available, there are many ways to approach microbiome data using Pelorus. In general, the flowchart below provides guidance on some best practices users have often reported for exploratory analysis.

1. **Input:** Format and upload data files according to instructions above.<br/>**Data preparation** frequently involves loading input files, checking any warning/error notifications (discussed in the troubleshooting section), reformatting or modifying data files as required, or making several decisions about your data. Decisions include filtering samples based on metadata, selecting sequence variables based on a quantile range of abundance/prevalence/rarity, agglomeration of ASVs, decontamination, or exclusion of specific sets of variables based on their identity (e.g., specific taxa within a rank).<br/>
Note that the **quantile range type** has three options. *Abundance*  selects which variables have abundance in samples between the user specified range, *Prevalence* selects which variables have abundance >0 (presence) in samples between this range, and *Rarity* selects variables with relative abundance between this range in at least one sample (i.e., conditionally rare taxa). The **quantile range type** is only located in the PPCA tab but applies to all quantile range selections in Pelorus.<br/>
At this stage, users should also consider if their metadata is formatted in a way that is relevant to their research/operational questions. For example, additional metadata columns might be needed for discretizing the continuous numerical values of an existing variable column into categories/levels.

2. Visualize data using a PPCA ordination plot showing relationships and clusters within sample communities. Explore communities at the sample level via colour, shape, and hover-over labels from metadata. Explore communities at the genus level via plotting loadings with largest influence and relevant functions.

3. Select individual samples or clusters on the interactive PPCA plot to create indicators for sample groups of further investigation.

4. Run differential abundance (DA) diagnostics using *radEmu* and metadata sample categories, or PPCA selected groups, to compare DA genera to large loading genera from PPCA. The DA test can take longer to run so it is best practice to test a smaller number of variables with larger DA estimates and smaller errors from the initial *radEmu* assessment plot. Alternatively, a subset of taxa selected by quantile range can be used to reduce computation time.<br/><br/>
Alpha diversity assessments and tests provide useful summaries to establish trends in the number of different taxa present (richness) and how evenly abundances are distributed (Shannon index) within samples and sample groups.

5. Explore potential sub-communities and compare their composition to sets of taxa identified from PPCA and DA. Depending on samples size, comparing two to five assemblages with appropriate x- and y- axis metadata can reveal important community structures. In the absense of metadata, PPCA may provide interesting sample groups to visualize assemblages.

If biomarker discovery is a research objective, SuR(F) may additionally identify predictors from thousands of candidate sequence variables. SuRF can also take longer to run and requires more computational resources. Unless sample size is smaller (10<N<50), it is currently best practice to run Variable ranking (SuR) or Variable selection (SuRF) with a specific set of candidate taxa using the Exlusion data preparation menu.

6. Collate results from steps 2-6 and intepret if abundance data or metadata should be further filtered or modified to rerun a more targeted analysis

7. **Output:** Save or download results (tables and figures) directly from interactive plots or using the Save switches at the bottom of each tab.

<img src="images/best_practices_flowchart.png">

### Example Parameter Settings

A major purpose of Pelorus is to simplify parameter settings for non-expert users in microbiome statistical analysis. As new methods develop and replace older tools, settings will be adjusted but we will always strive to keep the interface accessible.<br/>
Although not a parameter, users can also choose to filter their variables by setting a quantile range of abundance, prevalence, or rarity of sequences. Abundance quantile values are displayed to help users determine appropriate cutoff thresholds. For example, for demonstration dataset DS1, the loaded abundance data only has OTUs with counts greater than one around the 35th percentile. Therefore, users seeking to explore taxa with more than a single count should set the abundance range to cover the quantile interval 0.35 to 1.

#### Community-Wide (PPCA)

* The default number of principal *components* (PCs) and *top contributing taxa* loadings is 10.
* PC Pairs are plotted for all PCs that explain more than 1% of variance of the data.
* PC pairs can be displayed with discretized continuous metadata covariates set by the PPCA colour label. For example, try setting the number of discrete levels to two for a high and low division or set it to four quartiles

#### Community Assembly (NMF)

* The default number of *most predominant taxa* is 10.

### Troubleshooting Common Problems

Most common problems encountered while using Pelorus trigger a notification warning or error message to appear on the header bar. Troubleshooting is usually as simple as understanding the cause. The following lists summarize some general and specific causes of problems.

#### General Problems

* Non-numeric entries in an abundance table of counts
* Incorrect input table dimensions (e.g., a single row or column
* Missing or non-unique identifiers for samples or variables (e.g., sampleId, asvId)
* Data not loaded in the correct order: 1) Abundance table, 2) Metadata, 3) Taxonomy
* Incorrect file formats (see above)
* Missing entire input file or analysis step (e.g., missing abundance table)
* No data remaining after filtering samples or variables
* Not enough samples. The lower limit of samples required depends on each tool, but as a general rule, a minimum of 10 samples should be uploaded for most analyses.
* Model failures are sometimes caused by specific issues with convergence or limited values in data even when loaded correctly.
* Out of memory: as Pelorus continues to grow and scale up with its user base this will no longer be an issue. However, occassionally it is possible to be disconnected from the server hosting Pelorus if memory runs out in a session. In this situation, users can reload the website to start a new session. The development team behind Pelorus are working to migrate the service to avoid this possibility.

#### Specific Problems

* Uploading abundance tables in which samples are columns without selecting the *Samples as columns* checkbox option
* Non-standard date format columns, standard is year, month, day (YYYY-MM-DD)
* Incorrect taxonomy file column names. See taxonomy input format above.
* PICRUSt input file must have columns named *pathway* , *description* and at least one column name in common with the sample identifiers (sampleId) of the abunance table.
* SuR(F) response variables must be binary or numeric valued. In addition, SuR variable ranking may not select any variables so you will not be able to proceed with SuRF variable selection.
* Too many variables to properly visualize (e.g., too many taxa bars in a bar chart to distinguish)

## Poisson Principal Component Analysis (PPCA) Map of Community-wide Variation

1. **Data input:** Upload sample counts table of sequence variables (e.g., ASVs/OTUs) in required format. Select the checkbox for *Samples as columns* if your samples are columns.

2. **Data input:** Upload metadata file in required format.

3. **Data input:** Upload taxonomy table in one of two admissable format.

4. Set the quantile range of count variables to filter. The default is to retain only the largest 10% of DNA sequence counts and remove the lowest 90%. This can be adjusted to include less abundant or conditionally rarer sequences (e.g., taxa). In the settings menu <img src=images/gear.png width=14>, data quantiles can be viewed and the number and selection of principal components to plot is also adjusted here.

5. Choose a colour label for sample points from metadata columns, optionally log transformed for larger scale positive metadata covariates.

6. Choose a shape label for sample points from a categorical metadata column, and up to five shapes

7. Click **Map Samples/Refresh to run PPCA with current settings from steps 1-6. In the scatterplot generated, points are individual samples and clusters of points represent more closely related communities. The X and Y axes in these figures are components composed of microorganisms that most contribute to differences between sample communities. The variation in the data explained by the plot is shown in the title at the top as a percentage (e.g, 76% variation captured) along with the number of samples, total and filtered number of sequences (e.g., ASVs).

<img src = "images/PPCA_help1.png" width = "100%" alt = "Help graphic for PPCA">
<img src = "images/file_input_formats.png" width = "100%" alt = "Help graphic for PPCA"><br/><br/>
                                                                                        
### Optionally Filter samples by metadata category

Below the data inputs (steps 1-3), choose a metadata column. Set by which values to filter the data.

<h3>Explore functional capabilities of influential sequence variables (e.g., taxa) with respect to sample map</h3>

8. Choose the number of largest loading sequence variables from the settings <img src=images/gear.png width=14> menu (default 10). Then click **Plot sequences**. Loadings can be interpreted as the contribution of each sequence (e.g., ASV, OTU) to the X- and Y- axis components (e.g., PPC1 and PPC2). The largest loadings are therefore the most influential taxa in the current sample plot.

9. A tree figure is plotted showing the simple phylogenetic relationships among the largest loading taxa at each tip. Genus level taxonomic rank is indicated by the leading *G* and the taxa is identified by the first eight letters of its name followed by the first seven characters of its unique identifier (asvId).

10. An adjacent heatmap is plotted of loading values of each taxa for the principal components selected

11. Adjacent indicators are plotted for genus group functions corresponding to two databases of known metabolic capabilities.

12. Choose influential taxa with reported functions relevant to research questions or operational objectives from the plots in step 8-11. These taxa will be overlaid as arrows pointing to where they are more prevalent in the PPC map.

<img src="images/PPCA_help2.png" width = "100%" alt = "Help graphic for PPCA">

### Interactively select samples for integrated analysis

13. Select sample points of interest using interactive plot tools

14. Selected points are displayed and can be added as a metadata categorical variable grouping or cleared to start again.

15. Setting a visual label for \"PPCA Selected\" sample points displays the \"In\" and \"Out\" groups

<img src="images/PPCA_help3.png" width = "100%" alt = "Help graphic for PPCA">

## Differential Abundance (DA) Diagnostics

1. Set the quantile range of count variables to filter. The default is to retain only the largest 10% of sequence counts and remove the lowest 90%. This can be adjusted to include less abundant or conditionally rarer sequence variables (e.g., taxa). Alternatively, choose specific taxa with which to conduct DA tests from the bacteria symbol menu.

2. **Note:** From the sidebar, set the metadata grouping variable you want to use to test DA of sample groups. At any time you can also optionally filter data by categories or values.

3. Click **radEmu** to run the DA test and output a volcano plot of the estimated DA sequence variables. Log-scale positive (red) and negative (blue) estimates are on the x-axis corresponding to larger and smaller abundances relateive to the referece group. Standard errors are on the y-axis. Sequences closer to the lower left and right corners of the plot are more significant.

<img src="images/DA_help1.png" width = "100%" alt = "Help graphic for DA">

4. Hover over points to determine which sequences of interest to test for DA estimation.

5. Choose sequences (e.g., taxa) to test and from which group to test them. Click **radEmu Test** to obtain a table of variables names, group memberships, estimates, multiplicative difference in abundance, and p-values.

<img src="images/DA_help2.png" width = "100%" alt = "Help graphic for DA">

## Non-negative Matrix Factorization (NMF) Community Assembly Dynamics

1. Set the quantile range of count variables to filter. The default is to retain only the largest 10% of sequence counts and remove the lowest 90%. This can be adjusted to include less abundant or conditionally rarer sequence variables (e.g., taxa).

2. Set X-axis and Y-axis metadata covariates to visualize NMF assemblages. Both discrete and continuous variables can be selected. The positions of sample pie chart points within discrete categories are arbitrary and plotted to visually separate samples. Optionally log transform positive larger scale measurements

3. Choose the number of assemblages (k) into which the sample community should be factored. This can be thought of as potentially a number of subsystems or sub-communities of the microbiome with biological interpretations based on environmental metadata. Click \"Community Assembly\" to model.

4. Optionally, model and compare another number of assemblages k, different than step 3.

5. Example plot of three NMF assemblages from demo dataset 1 showing sample assemblage compositions based on metadata categories of nutrient addition and sample source (free-floating planktonic vs sessile biofilms).

<img src="images/NMF_help1.png" width = "100%" alt = "Help graphic for NMF">
<img src="images/NMF_help2.png" width = "100%" alt = "Help graphic for NMF">

## Alpha and Beta Diversity Help

1. Select categorical metadata variable from the sidebar menu to group alpha and beta divsersity comparisons
                              
2. Click Alpha-Beta diversity button

3. Click Diversity tests button to run Kruskal-Wallis (KW), Dunn, and PERMANOVA tests on alpha and beta diversity results

4. Boxplot results of alpha diversity for metadata categories selected.
                              
5. Output of KW and Dunn tests. Dunn test is a non-parametric post-hoc test used to determine which specific pairs of groups differ significantly following a significant Kruskal-Wallis test with more than two groups.
                              
<img src="images/diversity_help1.png" width = "100%" alt = "Help graphic for Alpha Diversity">
                              
6. Non-metric Multi-dimensional Scaling (NMDS) plot output of beta diversity results using Bray-Curtis dissimilarity and labelled by metadata covariate levels.
                              
7. Results of PERMANOVA test using Bray-Curtis dissimilarity
<img src="images/diversity_help2.png" width = "100%" alt = "Help graphic for Beta Diversity">

## Subsampleing Ranking and Forward (SuRF) Selection Help

1. Select the response variable to predict from your metadata. Currently, only numeric or binary repsonse variables are admissible. Note that binary response groups should have at least 10 samples per group, but that this is only a minimum and quality of model results depends on adequate sample sizes for the users' underlying research objective. A *Log scale* checkbox is provided to optionally log transform numeric responses.

2. Click Variable ranking to perform subsampling and ranking (SuR).

3. Click Variable selection to perform forward selection with SuR results (SuRF).

4. SuR output table of sequence variables (e.g., taxa) ranked by the percentage of models in which they were selected. For example, from many microbe candidates, these are the taxa that are the best predictors of the response variable over 1000 LASSO regression models.
                                                                    
<img src="images/surf_help1.png" width = "100%" alt = "Help graphic for SuRF">
                                                                    
5. Relative abundance of ranked sequence variables is plotted against the metadata response variable to assess the predictor relationship (i.e., positive or negative, small or large changes in the response as predictor abundances increase). Like most Pelorus plots, it is interactive and individual sequences (ASVs/OTUs) can be selected by clicking the legend.
                                                                    
6. SuRF selected predictors are output in a table after the forward selection procedure with a p-value.
                                                                    
<img src="images/surf_help2.png" width = "100%" alt = "Help graphic for SuRF">

## Abundance Bar Chart (ABC) Help

1. From the sidebar, set the categorical metadata grouping variable you want to use to plot abundance bar charts (ABCs) of sample groups. At any time you can also optionally filter data by categories or values.

2. Specify taxonomic ranks and names from amplicon data to plot. For example, in the screenshot below, seven genera are selected (i.e., Bacillus, Enterococcus, etc...). The *Include other* checkbox is provided for users to include all abundances of sequences not specified in an *Other*  grouping.

3. Alternatively, a range of abundance quantiles can be plotting using the slider. **Note: plotting too many variables makes bar charts overly busy and difficult to read.** We recommend an upper limit around 12 which may contrain the range of abundances selected.<br/>
Click Plot bar chart.
    
4. A boxplot is displayed of relative abundances grouped by selected sequences and metadata categories.

<img src="images/abc_help1.png" width = "100%" alt = "Help graphic for ABC">                                                                    

5. Another option is to selected individual samples from the sidebar from which to plot relative abundances.

6. The Plot bar chart button also produces an bar chart of abundances averaged over each group of the metadata variable. However, if individual samples are selected as in step 5, then the relative abundances within each sample are plotted. **Note the Other bars (yellow) included in the plot and legend.**

<img src="images/abc_help2.png" width = "100%" alt = "Help graphic for ABC">       