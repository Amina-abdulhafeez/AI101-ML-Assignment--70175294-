
# AI-101 Machine Learning Assignment

**Student:** Amina Abdul Hafeez  
**Roll number:** 70175294  
**Section:** C  
**Graded tasks:** A3, B2, C2

## Notebooks and reports

| Task | Notebook | Report |
|---|---|---|
| A3 — Dry Bean Variety Recognition | [Open notebook](A3_Dry_Bean/A3_notebook.ipynb) | [Open PDF](A3_Dry_Bean/report/70175294_A3_Report.pdf) |
| B2 — Predicting Wine Critic Scores | [Open notebook](B2_Wine_Review_Scores/B2_notebook.ipynb) | [Open PDF](B2_Wine_Review_Scores/report/70175294_B2_Report.pdf) |
| C2 — BBC News Summarization | [Open notebook](C2_News_Summarization/C2_notebook.ipynb) | [Open PDF](C2_News_Summarization/report/70175294_C2_Report.pdf) |

## How to run

Open each notebook in Google Colab and run its cells from top to bottom.

- A3 downloads the UCI Dry Bean dataset using `ucimlrepo`.
- B2 requires `winemag-data-130k-v2.csv`. Download it using the
  instructions in `B2_Wine_Review_Scores/data/README.md` and upload it
  to `/content/` before running the notebook.
- C2 loads XSum automatically. Select a GPU runtime before running the
  training cells. The notebook trains a GRU and fine-tunes T5-small.

Each task folder contains its figures, report PDF, editable report
source, and dataset instructions. AI assistance is described in
[AI_DISCLOSURE.md](AI_DISCLOSURE.md).
