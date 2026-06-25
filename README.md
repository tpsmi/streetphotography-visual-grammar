# The Visual World of Martí Massafont
## Using Multimodal AI to Analyse Commercial Street Photography in Girona, 1947–1997

**Author:** Dr. Thomas Smits  
**Affiliation:** Amsterdam School for Historical Studies, University of Amsterdam  
**ORCID:** [0000-0001-8579-824X](https://orcid.org/0000-0001-8579-824X)  
**Article:** *[full citation to be added upon publication]*  
**Zenodo:** *[DOI to be added upon publication]*

---

## Overview

This repository contains the code used to produce the analysis and figures in the article *The Visual World of Martí Massafont: Using Multimodal AI to Analyse Commercial Street Photography in Girona, 1947–1997*. The article applies a distant viewing methodology — combining multimodal AI embeddings and hierarchical density-based clustering (HDBSCAN) — to all 9,021 digitised photographs in the Fons Martí Massafont Costals collection, held by the Centre for Image Research and Dissemination (CRDI) of Girona City Council and made publicly available through Europeana.

The analysis identifies 108 fine-grained visual clusters and four broad visual domains, revealing a commercial grammar of purchasable moments: a shared understanding between the photographer and his customers about which social occasions were worth commemorating.

---

## Repository structure

```
massafont/
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
├── notebooks/
│   ├── 01_MassafontDataDownload.ipynb     # Download metadata and images from Europeana
│   ├── 02_MassafontDataAnalysis.ipynb     # Metadata analysis and embedding extraction
│   └── 03_MassafontClustering.ipynb       # UMAP reduction, HDBSCAN clustering, all figures
├── data/
│   └── massafont_metadata.csv         # Metadata for all 9,021 photographs (included)
└── figures/                           # Output figures as produced by the notebooks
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

### Embeddings
The OpenCLIP embeddings (`massafont_clip_features_vitl14P_l2b.npy`) are available on Zenodo [DOI to be added]. This file contains a numpy array of shape `(9021, 768)` — one 768-dimensional embedding per photograph, in the same order as `massafont_metadata.csv`.

**Note:** The order of images in the embeddings file must match the order of images in the local image folder. Notebook 02 produces the embeddings file; if you run it yourself, ensure the image folder is sorted consistently.

---

## Notebooks

### 01 — Data download (`01_MassafontDataDownload.ipynb`)
Downloads all metadata records and images from the Europeana API. Run this notebook first if you want to reproduce the full pipeline from scratch.

**Requires:** A free Europeana API key. Register at [https://apis.europeana.eu/api/key-manager](https://apis.europeana.eu/api/key-manager) and fill in the `API_KEY` variable at the top of the notebook.

**Produces:**
- `massafont_metadata.csv` — metadata for all 9,021 records
- `images/massafont/` — folder of downloaded JPEG images

**Runtime:** Approximately 2–3 hours on a standard internet connection (9,021 images at 0.5s delay each).

---

### 02 — Data analysis and embedding extraction (`02_MassafontDataAnalysis.ipynb`)
Produces the metadata visualisations (Figures II and III in the article) and extracts OpenCLIP embeddings from all 9,021 images.

**Requires:**
- `massafont_metadata.csv` (from notebook 01 or included in this repository)
- Images in `images/massafont/` (from notebook 01)
- A GPU is strongly recommended for embedding extraction; on CPU, this may take several hours

**Produces:**
- `fig2_massafont_photos_per_year.png` — temporal distribution figure
- `fig3_massafont_top15_places.png` — place metadata figure
- `massafont_clip_features_vitl14P_l2b.npy` — OpenCLIP embeddings (768-dimensional)

**Model:** OpenCLIP ViT-L/14 trained on LAION-2B (`open_clip` library). The model is downloaded automatically on first run (~1.7GB).

---

### 03 — UMAP, clustering, and figures (`03_MassafontClustering.ipynb`)
The main analysis notebook. Performs UMAP dimensionality reduction, HDBSCAN clustering, and produces all clustering figures (Figures V–XIV in the article). Also contains the parameter selection analysis (ARI stability across `min_samples` values).

**Requires:**
- `massafont_clip_features_vitl14P_l2b.npy` (from notebook 02 or Zenodo)
- `massafont_metadata.csv`
- Images in `images/massafont/`

**Produces:** All clustering figures as PNG files, plus intermediate numpy arrays:
- `reduced_10d.npy` — 10-dimensional UMAP reduction used for clustering
- `reduced_2d.npy` — 2-dimensional UMAP projection used for visualisation
- `hdbscan_labels.npy` — cluster labels for all 9,021 images (-1 = noise)

**Runtime:** UMAP reduction and HDBSCAN clustering together take approximately 5–15 minutes on a standard laptop. The ARI stability analysis (grid search over `min_samples`) takes longer and can be skipped if you use the recommended settings directly.

---

## Installation

### Requirements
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
| `tqdm` | ≥4.65 | Progress bars |
| `requests` | ≥2.31 | Europeana API calls |

---

## Reproducing the analysis

To reproduce the full analysis from scratch:

1. Register for a free Europeana API key
2. Run `01_MassafontDataDownload.ipynb` to download metadata and images
3. Run `02_MassafontDataAnalysis.ipynb` to extract embeddings and produce metadata figures
4. Run `03_MassafontClustering.ipynb` to produce all clustering figures

To reproduce only the clustering figures (skipping download and embedding extraction):

1. Download the embeddings file from Zenodo [DOI to be added]
2. Download the images from Europeana or use the download notebook
3. Run `03_MassafontClustering.ipynb`

---

## A note on AI-assisted development

A significant portion of the code in these notebooks was developed with the assistance of [Claude](https://claude.ai), Anthropic's AI assistant. Claude was used as a collaborative coding partner throughout the project: suggesting implementations, debugging errors, refining visualisations, and helping translate analytical intentions into working code. All code was reviewed, tested, and adapted by the author. This acknowledgement is included in the spirit of transparency about the tools used in computational humanities research.

---

## Missing from this repository

The following elements referenced in the article are not yet included and will be added before final publication:

- **Appendix** — six random images for all 108 clusters (to be generated from notebook 03)
- **Embeddings file on Zenodo** — the numpy embeddings file is too large for GitHub and will be deposited separately
- **Figure for the exploration section** — the text-to-image search code (Figure IV) is not currently in the notebooks and needs to be added to notebook 02 or 03
- **Matched metadata file** — the notebook uses `massafont_metadata_matched.csv` (a version of the metadata matched to local image paths) which is not currently produced by any of the three notebooks; this matching step needs to be added to notebook 02

---

## Licence

The code in this repository is released under the MIT licence. The photographs and metadata from the Fons Martí Massafont Costals collection are available under CC BY-NC-ND 4.0 via Europeana and the CRDI Girona.

---

## Citation

If you use this code or the analysis in your own work, please cite:

> Smits, T. (*forthcoming*). The Visual World of Martí Massafont: Using Multimodal AI to Analyse Commercial Street Photography in Girona, 1947–1997. *[Journal name]*.

And the Zenodo deposit:

> Smits, T. (*forthcoming*). Code and data for 'The Visual World of Martí Massafont'. Zenodo. [DOI to be added]
