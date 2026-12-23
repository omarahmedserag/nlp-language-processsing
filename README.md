# COMP7028 NLP Project

This project analyses REF 2021 environment statements to compare two cohorts labelled **better** and **lower**. It uses text analysis to identify themes and evidence that may help inform future environment statements for the University of Kent.

## Project structure

```text
data/
  raw/
    better/       Original ZIP archive for the better cohort
    lower/        Original ZIP archive for the lower cohort
  extracted/
    better/       PDF statements from the better cohort
    lower/        PDF statements from the lower cohort
notebooks/
  nlp_analysis.ipynb
outputs/           Generated CSV tables and charts
report/
  report_summary_points.txt
```

The notebook can read the original ZIP archives and extract their PDFs into `data/extracted/`. Both the original archives and the extracted statements are included so the inputs are easy to inspect.

## Run the analysis

1. Clone or download this repository and open `notebooks/nlp_analysis.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Run the notebook cells from top to bottom. Start the notebook with the repository root or `notebooks/` as the working directory.
3. The first setup cell installs the core Python packages. Later cells install `gensim` and `spacy`; the spaCy cell also downloads the `en_core_web_sm` language model. These steps require an internet connection.
4. Results are written to `outputs/`, and the written summary is saved to `report/report_summary_points.txt`.

The notebook uses paths relative to the repository, so it does not depend on the original author's computer or a specific checkout location.

## Analysis methods

The notebook extracts text from PDFs and performs text preprocessing, corpus statistics, TF-IDF term comparison, n-gram analysis, dictionary-based theme counts, LDA topic modelling, semantic similarity analysis, and entity counting/recognition.

## Results

`outputs/` contains the extracted corpus, per-document and cohort-level CSV analyses, evidence and recommendation tables, and two charts:

- `theme_comparison.png` compares theme mentions between cohorts.
- `word_count_distribution.png` compares statement word counts.

`report/report_summary_points.txt` contains a plain-text summary of the main comparisons, topics, and recommendations. The files in `outputs/` are the supplied results snapshot; rerunning the notebook regenerates them.

## Data note

The source statements are included as project inputs. Check the original source and reuse terms before redistributing them outside this repository.