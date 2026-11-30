# Systems Biology & Protein-Protein Interaction (PPI) Network Analysis of Plant Innate Immunity

## Overview
Plant defense against biotrophic and necrotrophic pathogens relies on tightly coordinated molecular signaling cascades—primarily **Systemic Acquired Resistance (SAR)** and **Salicylic Acid (SA) / Jasmonic Acid (JA)** crosstalk. This bioinformatics study reconstructs the high-confidence **Protein-Protein Interaction (PPI)** network of core plant defense regulators to identify central hub proteins and enriched immune pathways.

## Methodology
* **Target Defense Regulators:** Analyzed key immune signaling proteins (`NPR1`, `PR1`, `PR2`, `PR5`, `EDS1`, `PAD4`, `ICS1`, `TGA2`, `WRKY70`, and `PDF1.2`) curated from established plant immunology literature and pathway databases for the model plant *Arabidopsis thaliana*.
* **Network Construction:** Queried [STRING v12.0](https://string-db.org) using a **high-confidence interaction score threshold (`>= 0.700`)** across experimental, co-expression, and curated database evidence.
* **Functional Enrichment:** Evaluated Gene Ontology (GO) biological processes and KEGG defense signaling pathways.

## Key Outputs
![Plant Immunity PPI Network](Plant_Immunity_PPI_Network.png)

* **`Plant_Immunity_PPI_Network.png`**: High-confidence protein-protein interaction network illustrating central hub regulators (`NPR1`, `EDS1`, `PAD4`).
* **`Plant_Immunity_Interactions.tsv`**: Pairwise interaction confidence scores and evidence channels.
* **`Plant_Immunity_Pathways.tsv`**: Functional enrichment summary of plant defense signaling pathways.

## References & Data Sources
* **Pathway & Gene Curation:** [TAIR (The Arabidopsis Information Resource)](https://arabidopsis.org) & [KEGG Plant-Pathogen Interaction Pathway (ath04626)](https://genome.jp).
* **Literature Basis:**
  * Spoel, S. H., & Dong, X. (2012). How do plants achieve immunity? Defence without specialized immune cells. *Nature Reviews Immunology*, 12(2), 89–100.
  * Pieterse, C. M., et al. (2012). Hormonal modulation of plant immunity. *Annual Review of Cell and Developmental Biology*, 28, 489–521.
