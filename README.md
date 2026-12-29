<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="keyword_extractor_forensic_suit — Project Banner" />
</p>

# Keyword Extractor — Digital Forensic Suite

## Detailed Summary

Jupyter Notebook (`keyword_extraction_notebook.ipynb`) implementing automated keyword extraction workflows to support text triage in digital forensic investigations.

## Architecture / Flow Diagram

```mermaid
flowchart LR
  TXT["Forensic Text / Evidence Input"] --> NB["keyword_extraction_notebook.ipynb"]
  NB --> KW["Extracted Ranked Keywords"]
```

## Process Flow

```mermaid
flowchart LR
  A["1. Load text corpus"] --> B["2. Tokenize & preprocess"]
  B --> C["3. Extract & rank key forensic terms"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python |
| **Environment** | Jupyter Notebook |
