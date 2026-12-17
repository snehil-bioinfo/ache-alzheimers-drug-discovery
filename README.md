# Computational Drug Discovery for Alzheimer's Disease: Acetylcholinesterase (AChE) Inhibitors

A machine learning project built on bioactivity data from the [ChEMBL database](https://www.ebi.ac.uk/chembl/). The goal is to learn which molecular features are linked to potent inhibition of **human acetylcholinesterase (AChE)**, a key drug target in **Alzheimer's disease**.

## Background

In Alzheimer's disease, cholinergic neurons degenerate and levels of the neurotransmitter acetylcholine fall, which contributes to memory and cognitive decline. AChE breaks down acetylcholine in the synapse, so inhibiting it raises acetylcholine levels. Approved drugs such as donepezil, rivastigmine and galantamine act this way.

- **Target:** Human acetylcholinesterase, ChEMBL ID `CHEMBL220`
- **Measurement:** IC50 values in nM
- **Activity labels:**
  - active: IC50 <= 1,000 nM
  - intermediate: between 1,000 and 10,000 nM
  - inactive: IC50 >= 10,000 nM

## Project structure

```
ache-alzheimers-drug-discovery/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── 01_download_bioactivity_data.ipynb   # Part 1: data collection and preprocessing
└── data/
    ├── raw/         # bioactivity_data.csv
    └── processed/   # bioactivity_preprocessed_data.csv
```

## Part 1: Data collection and preprocessing

The notebook `notebooks/01_download_bioactivity_data.ipynb`:

1. Searches ChEMBL for acetylcholinesterase and selects the human target `CHEMBL220`.
2. Downloads all IC50 records (nM) through the ChEMBL REST API, with a CSV-upload fallback if the API is unreachable.
3. Saves the raw data to `bioactivity_data.csv`.
4. Drops records with a missing `standard_value`.
5. Labels each compound as active, intermediate or inactive.
6. Saves the cleaned data (`molecule_chembl_id`, `canonical_smiles`, `standard_value`, `bioactivity_class`) to `bioactivity_preprocessed_data.csv`.

### Running it

The notebook was written for Google Colab. Upload it there (File -> Upload notebook) and run all cells. To run it locally instead:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_download_bioactivity_data.ipynb
```

Colab's download cell uses `google.colab`, so skip the last cell when running locally.

## Data

Place the CSV files produced by the notebook here:

- `data/raw/bioactivity_data.csv`
- `data/processed/bioactivity_preprocessed_data.csv`

ChEMBL is updated regularly, so the number of compounds you get may differ from other runs. Record the date you downloaded the data.

## Acknowledgements

Adapted from the *Computational Drug Discovery* tutorial series by Chanin Nantasenamat ([Data Professor](http://youtube.com/dataprofessor)). Bioactivity data from ChEMBL. See the ChEMBL site for data licensing and citation details.
