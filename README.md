# The Visual World of Martí Massafont
## Using Multimodal AI to Analyse Commercial Street Photography in Girona, 1947–1997

**Author:** Dr. Thomas Smits  
**Affiliation:** Amsterdam School for Historical Studies, University of Amsterdam  
**ORCID:** [0000-0001-8579-824X](https://orcid.org/0000-0001-8579-824X)  
**Article:** *[full citation to be added upon publication]*  
**Zenodo:** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20847435.svg)](https://doi.org/10.5281/zenodo.20847435)

---

## Overview

This repository contains the code used to produce the analysis and figures in the article *The Visual World of Martí Massafont: Using Multimodal AI to Analyse Commercial Street Photography in Girona, 1947–1997*. The article applies a distant viewing methodology — combining multimodal AI embeddings and hierarchical density-based clustering (HDBSCAN) — to all 9,021 digitised photographs in the Fons Martí Massafont Costals collection, held by the Centre for Image Research and Dissemination (CRDI) of Girona City Council and made publicly available through Europeana.

The analysis identifies 108 fine-grained visual clusters and four broad visual domains, revealing a commercial grammar of purchasable moments: a shared understanding between the photographer and his customers about which social occasions were worth commemorating.

---

## Repository structure

```
streetphotography-visual-grammar/
├── README.md                                    # This file
├── requirements.txt                             # Python dependencies
├── notebooks/
│   ├── 01_MassafontDataDownload.ipynb           # Download metadata and images from Europeana
│   ├── 02_MassafontMetadataAndEmbeddings.ipynb  # Metadata analysis and embedding extraction
│   ├── 03_MassafontSearch.ipynb                 # Text-to-image search (Figure IV)
│   └── 04_MassafontClustering.ipynb             # UMAP, HDBSCAN clustering, all figures
└── data/
    └── massafont_metadata.csv                   # Metadata for all 9,021 photographs
```

---

## Data

### Metadata
The metadata CSV (`massafont_metadata.csv`) is included in this repository. It contains 9,021 records downloaded from the Europeana API, with the following fields:

| Field | Description |
|---|---|
| `europeana_id` | Unique Europeana record identifier |
| `title` | Title in English and Catalan (semicolon-separated) |
| `description_en` | Description in English |
| `description_ca` | Description in Catalan |
| `creator` | Always "Martí Massafont Costals" |
| `date` | Date of photograph (ISO format where available) |
| `place` | One or more place names (semicolon-separated) |
| `rights` | Rights statement (CC BY-NC-ND 4.0) |
| `image_url` | Direct URL to JPEG image |
| `source_url` | URL to record in CRDI archive |
| `europeana_url` | URL to record on Europeana |

### Images
The 9,021 JPEG images (~800KB each) are **not included** in this repository due to size. They can be downloaded in two ways:

1. **Using notebook 01** (`01_MassafontDataDownload.ipynb`) — downloads all images directly from the CRDI server via the Europeana API. Requires a free Europeana API key.
2. **Manually** — all images are publicly available through Europeana at `https://www.europeana.eu/en/collections/topic/48-photography` (search for "Massafont").

### Embeddings and derived data
The following data files are available on Zenodo at [https://doi.org/10.5281/zenodo.20847435](https://doi.org/10.5281/zenodo.20847435):

| File | Description | Shape |
|---|---|---|
| `massafont_clip_features_vitl14P_l2b.npy` | OpenCLIP ViT-L/14 embeddings | (9021, 768) |
| `reduced_10d.npy` | 10-dimensional UMAP reduction used for clustering | (9021, 10) |
| `reduced_2d.npy` | 2-dimensional UMAP projection used for visualisation | (9021, 2) |
| `hdbscan_labels.npy` | HDBSCAN cluster labels (-1 = noise) | (9021,) |

All embeddings are L2-normalised. The order of rows matches the sorted order of image filenames in the local image folder.

---

## Notebooks

### 01 — Data download (`01_MassafontDataDownload.ipynb`)
Downloads all metadata records and images from the Europeana API. Run this notebook first if you want to reproduce the full pipeline from scratch.

**Requires:** A free Europeana API key. Register at [https://apis.europeana.eu/api/key-manager](https://apis.europeana.eu/api/key-manager) and fill in the `API_KEY` variable at the top of the notebook.

**Produces:**
- `massafont_metadata.csv` — metadata for all 9,021 records
- `images/massafont/` — folder of downloaded JPEG images

**Runtime:** Approximately 2–3 hours on a standard internet connection.

---

### 02 — Metadata analysis and embedding extraction (`02_MassafontMetadataAndEmbeddings.ipynb`)
Produces the metadata visualisations (Figures II and III in the article), matches metadata to local image paths, and extracts OpenCLIP embeddings from all 9,021 images.

**Requires:**
- `massafont_metadata.csv`
- Images in `images/massafont/`
- A GPU is strongly recommended for embedding extraction

**Produces:**
- `fig2_massafont_photos_per_year.png` — Figure II
- `fig3_massafont_top15_places.png` — Figure III
- `massafont_clip_features_vitl14P_l2b.npy` — OpenCLIP embeddings
- `massafont_metadata_matched.csv` — metadata with local image paths

**Model:** OpenCLIP ViT-L/14 pretrained on LAION-2B. Downloaded automatically on first run (~1.7GB).

---

### 03 — Text-to-image search (`03_MassafontSearch.ipynb`)
Demonstrates multimodal text-to-image search on the collection and produces Figure IV in the article. Also includes an interactive search cell for running your own queries.

**Requires:**
- `massafont_clip_features_vitl14P_l2b.npy`
- Images in `images/massafont/`

**Produces:**
- `fig4_multi_query_results.png` — Figure IV

---

### 04 — UMAP, clustering, and figures (`04_MassafontClustering.ipynb`)
The main analysis notebook. Performs UMAP dimensionality reduction, HDBSCAN clustering, tree climbing, noise analysis, and produces all clustering figures (Figures V–XIV) and the appendix PDF.

**Requires:**
- `massafont_clip_features_vitl14P_l2b.npy` (from notebook 02 or Zenodo)
- `massafont_metadata_matched.csv` (from notebook 02)
- Images in `images/massafont/`

**Produces:** All clustering figures as PNG files, plus:
- `reduced_10d.npy` — 10-dimensional UMAP reduction
- `reduced_2d.npy` — 2-dimensional UMAP projection
- `hdbscan_labels.npy` — cluster labels
- `appendix_all_clusters.pdf` — all 108 clusters with sample images

**Runtime:** Approximately 5–15 minutes for UMAP and clustering on a standard laptop.

---

## Installation

Python 3.9 or higher is recommended. Install all dependencies with:

```bash
pip install -r requirements.txt
```

### Key dependencies

| Package | Version | Purpose |
|---|---|---|
| `open_clip_torch` | ≥2.20 | OpenCLIP embedding extraction |
| `umap-learn` | ≥0.5 | UMAP dimensionality reduction |
| `hdbscan` | ≥0.8 | HDBSCAN clustering |
| `numpy` | ≥1.24 | Array operations |
| `pandas` | ≥2.0 | Metadata handling |
| `matplotlib` | ≥3.7 | Figure generation |
| `Pillow` | ≥10.0 | Image loading |
| `scikit-learn` | ≥1.3 | ARI metric, k-NN distance |
| `scipy` | ≥1.11 | Linkage matrix and dendrogram |
| `tqdm` | ≥4.65 | Progress bars |
| `requests` | ≥2.31 | Europeana API calls |

---

## Reproducing the analysis

**Full pipeline from scratch:**

1. Register for a free Europeana API key
2. Run `01_MassafontDataDownload.ipynb`
3. Run `02_MassafontMetadataAndEmbeddings.ipynb`
4. Run `03_MassafontSearch.ipynb`
5. Run `04_MassafontClustering.ipynb`

**Clustering figures only** (skipping download and embedding extraction):

1. Download data files from Zenodo: [https://doi.org/10.5281/zenodo.20847435](https://doi.org/10.5281/zenodo.20847435)
2. Download images from Europeana or run notebook 01
3. Run `04_MassafontClustering.ipynb`

---

## A note on AI-assisted development

A significant portion of the code in these notebooks was developed with the assistance of Claude. Claude was used as a collaborative coding partner throughout the project: suggesting implementations, debugging errors, refining visualisations, and helping translate analytical intentions into working code. All code was reviewed, tested, and adapted by the author.

---

## Licence

The code in this repository is released under the MIT licence. The photographs and metadata from the Fons Martí Massafont Costals collection are available under CC BY-NC-ND 4.0 via Europeana and the CRDI Girona. The derived data files on Zenodo are released under CC BY 4.0.

---

## Citation

If you use this code or data in your own work, please cite the article:

> Smits, T. (*forthcoming*). The Visual World of Martí Massafont: Using Multimodal AI to Analyse Commercial Street Photography in Girona, 1947–1997. *[Journal name]*.

And the Zenodo data deposit:

> Smits, T. (2026). Data and embeddings for "The Visual World of Martí Massafont: Using Multimodal AI to Analyse Commercial Street Photography in Girona, 1947–1997". Zenodo. https://doi.org/10.5281/zenodo.20847435
