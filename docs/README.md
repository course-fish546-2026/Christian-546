---
editor: 
  markdown: 
    wrap: sentence
---

Final Project Report - Fish 546

Grant Christian

**Genetic Differentiation of Annual and Perennial Seagrass (*Zostera marina*) in Willapa, Bay Washington**

Eelgrass (*Zostera marina*) is considered a foundation species as it provides structure to the ecosystems it inhabits and serves as a nursery for juvenile fishes and other aquatic organisms (Briones Ortiz 2026).
Found around the world, declines in eelgrass meadows are significant and pose a serious threat to worsening coastal erosion, increasing mortality of juvenile fish, and decreasing carbon uptake.
Conservation efforts are paramount for the species but are potentially hindered by a general lack of knowledge surrounding populations genetic diversity and adaptive variation with regards to important ecological traits (Procaccini et al. 2001).
Genetic population structure is heavily influenced by reproductive and dispersal strategies, split into two life histories: perennial and annual.
Most seagrasses are perennial and reproduce asexually through cloning.
However, there are populations of seagrass that undergo annual flowering and reproduce sexually.
The extent of clonality or sexual reproduction is closely related to population performance, as higher genetic diversity is correlated with better survival and recovery (Friedman 2020).

Spatial structure of eelgrass along the Pacific coast of the United States shows distinct genetic differentiation based upon limited gene flow and local adaptation (Yu et al. 2023).
Long distance gene flow could be achieved through rafting plants, but dispersal of both asexual and sexually reproducing plants is limited to about 30 meters from the parents' location (Hosokawa et al. 2015).
This limited gene flow is exacerbated by the increased geographical complexity found along the coast of Washington in semi enclosed bays and estuaries.
Better understanding of the genetic structure differentiation of eelgrass in these bays and estuaries could provide real benefits to conservation efforts aimed at increasing eelgrass resilience to climate change (Briones Ortiz et al. 2025).
Specifically, managers could betterThis report aims to provide preliminary analysis to visualize genetic differentiation between annual and perennial plants in the semi enclosed Willapa Bay along the Washington Coast.

**Methods**

Eelgrass samples were collected by Dr. Bryan Briones Ortiz as a part of his PhD dissertation at the University of Washington.
Data for this analysis were collected from four sites within Willapa Bay, Washington.
Sites A and B were chosen in the northern area of the estuary mouth and represent an annual and perennial bed about 200 m apart.
Sites D and E were chosen approximately 12km to the south and are also both a perennial and annual bed about 200m apart.
50 samples were collected from each site and prepared for analysis (Briones Ortiz 2026).

![](../output/project_output/Willapa%20Bay%20Map%20Bioinformatics.png)Figure 1.
Map of sampling locations in Willapa Bay.
Study sites were categorized as perennial or annual based upon the reproductive status of the eelgrass at that site.
Map data from the U.S.
Census Bureau.

The following process for processing samples is from his dissertation: "High molecular DNA was extracted using the DNeast Plant Pro Kit (Qiagen Inc., Valencia, CA, USA). A TissueLyser II (Qiagen Inc., Valencia, CA, USA) was used to homogenize frozen tissues immediately before DNA extraction. DNA quality was assessed using gel electrophoresis and the DNA concentrations for each sample were determined using a Qubit 76 4000 Fluorometer (ThermoFisher Scientific). Genomic libraries were constructed for restriction-site associated DNA sequencing (RAD-seq) (Ali et al., 2016) with the restriction enzyme Sbf1. The quality of libraries and fragment sizes were evaluated using gel electrophoresis and a Bioanalyzer (Agilent). The genomic libraries were sequenced using the Illumina NovaSeq 4000 (Northwest Genomics) and NovaSeq SP (Genewiz) platforms with 150 bp paired-end settings (Briones Ortiz 2026)."

Following the acquisition of FastQ files from Brian, SNP genotyping and filtering was conducted to produce visual analyses.
Raw sequences were first trimmed using Fastp and aligned to a published reference genome of *Zostera marina* using BWA.
Indexing of the BAM files produced by BWA was done using SAMtools.
Sequence files were then processed using STACKS.
Specifically, gstacks was used to build variant calls and populations was used to group samples by population based upon a reference library.
These SNPs were then further quality-controlled utilizing SNPfiltR to remove poor reads and filter for allelic balance.
Visual analyses were performed in R utilizing the packages vcFR and LEA.

**Results**

Some samples didn't sequence correctly and had to be removed from the analysis.
After removing these corrupted files, the sample size shrank from 200 to 155.
Filtering using SNPfiltR dropped the SNPs used in the analysis from 7026 to 3020.
These SNPs were then plotted in a principal component graph and an admixture plot to visualize genetic differentiation between the sample sites.
Fig 1 shows some grouping by life history that could be indicative of genetic differentiation between perennial and annual life histories, but the correlation is not as tight after filtering steps.
Fig 2 clearly shows genetic lineage differences between perennial and annual samples, although there are samples in each population that seem to be outliers within their sample site.

![](../output/project_output/pca/pca_plot.png)Figure 2.
Principal component analysis of 3020 SNP genotypes from 155 eelgrass samples collected from Willapa Bay, Washington.
Each point represents one sample.
PC1 and PC2 explain 5.3% and 4.2% of the genetic variation respectively.

![](../output/project_output/admix/admixture_K3.png)Figure 3.
Admixture plot analysis based on 3020 SNPs from 155 eelgrass samples collected in Willapa Bay, Washington.Analysis conducted with sNMF in LEA where K=2.Each vertical bar represents a sample, and the color represents the estimated proportion of ancestry assigned from each of the two genetic clusters.

**Discussion**

The aim of this report was to visualize genetic differentiation between co-occurring perennial and annual seagrass meadows in Willapa Bay, Washington.
Our findings showed visual differences in ancestry and fine-scale genetic adaptive differentiation between the two life history strategies.
These visualizations hint at the potential idea that, even in proximity, flowering and nonflowering plants are two genetically distinct populations.
If proven by more rigorous statistical analysis, this differentiation will prove incredibly important for eelgrass management efforts aimed towards building resilience to changing oceanographic conditions.
Next steps include conducting statistical tests to quantify the genetic differences between the two groups and expand the scope of the project to more sites in differing locations along the coast for a more robust and representative analysis.

**References**

Briones Ortiz, B. A.
2026.
Evolution of Population Structure and Life History Types in Eelgrass (Zostera marina).
PhD Thesis.

Briones Ortiz, B. A., F. C. Boardman, J. L. Ruesink, and K.
A. Naish.
2025.
Adaptive Genetic Differentiation Between Spatially Proximate Annual and Perennial Life History Types of a Marine Foundation Species.
Molecular Ecology 34(8):e17730.

Friedman, J.
2020.
The Evolution of Annual and Perennial Plant Life Histories: Ecological Correlates and Genetic Mechanisms.
Annual Review of Ecology, Evolution, and Systematics 51:461--481.

Hosokawa, S., M. Nakaoka, E. Miyoshi, and T.
Kuwae.
2015.
Seed dispersal in the seagrass Zostera marina is mostly within the parent bed in a protected bay.
Marine Ecology Progress Series 523:41--56.

Procaccini, G., L. Orsini, M. V. Ruggiero, and M.
Scardi.
2001.
Spatial patterns of genetic diversity in Posidonia oceanica, an endemic Mediterranean seagrass.
Molecular Ecology 10(6):1413--1421.

Yu, L., M. Khachaturyan, M. Matschiner, A. Healey, D. Bauer, B. Cameron, M. Cusson, J. Emmett Duffy, F. Joel Fodrie, D. Gill, J. Grimwood, M. Hori, K. Hovel, A. R. Hughes, M. Jahnke, J. Jenkins, K. Keymanesh, C. Kruschel, S. Mamidi, D. M. Menning, P.-O. Moksnes, M. Nakaoka, C. Pennacchio, K. Reiss, F. Rossi, J. L. Ruesink, S. T. Schultz, S. Talbot, R. Unsworth, D. H. Ward, T. Dagan, J. Schmutz, J. A. Eisen, J. J. Stachowicz, Y. Van de Peer, J. L. Olsen, and T.
B. H. Reusch.
2023.
Ocean current patterns drive the worldwide colonization of eelgrass (Zostera marina).
Nature Plants 9(8):1207--1220.
