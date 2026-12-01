# AI-101 Machine Learning Assignments

**Name:** Amina Abdul Hafeez  
**Roll number:** 70175294  
**Section:** C  
**Course:** Introduction to Artificial Intelligence

This repository contains my executed notebooks and reports for nine AI-101 tasks. My assigned tasks were A3, B2 and C2. I also completed A1, A2, B1, B3, C1 and C3.

## Notebooks and Reports

| Task | Project | Notebook | PDF report |
|---|---|---|---|
| A1 | Breast Cancer Diagnosis | [Notebook](A1_Breast_Cancer/A1_notebook.ipynb) | [Report](A1_Breast_Cancer/report/70175294_A1_Report.pdf) |
| A2 | Concrete Compressive Strength Prediction | [Notebook](A2_Concrete_Strength/A2_notebook.ipynb) | [Report](A2_Concrete_Strength/report/70175294_A2_Report.pdf) |
| A3 | Dry Bean Variety Recognition | [Notebook](A3_Dry_Bean/A3_notebook.ipynb) | [Report](A3_Dry_Bean/report/70175294_A3_Report.pdf) |
| B1 | Fake Job Posting Detection | [Notebook](B1_Fake_Job_Postings/B1_notebook.ipynb) | [Report](B1_Fake_Job_Postings/report/70175294_B1_Report.pdf) |
| B2 | Predicting Wine Critic Scores | [Notebook](B2_Wine_Review_Scores/B2_notebook.ipynb) | [Report](B2_Wine_Review_Scores/report/70175294_B2_Report.pdf) |
| B3 | Predicting Star Ratings of E-Commerce Clothing Reviews | [Notebook][b3-nb] | [Report][b3-pdf] |
| C1 | English-to-Urdu Neural Machine Translation | [Notebook][c1-nb] | [Report][c1-pdf] |
| C2 | Abstractive Summarization of BBC News Articles | [Notebook](C2_News_Summarization/C2_notebook.ipynb) | [Report](C2_News_Summarization/report/70175294_C2_Report.pdf) |
| C3 | Image Captioning on Flickr8k | [Notebook][c3-nb] | [Report][c3-pdf] |

[b3-nb]: PASTE_B3_NOTEBOOK_URL
[b3-pdf]: PASTE_B3_REPORT_URL
[c1-nb]: PASTE_C1_NOTEBOOK_URL
[c1-pdf]: PASTE_C1_REPORT_URL
[c3-nb]: PASTE_C3_NOTEBOOK_URL
[c3-pdf]: PASTE_C3_REPORT_URL

## What Each Task Covers

- **A1 — Breast Cancer Diagnosis.** Classify breast tumours using Logistic Regression, an RBF SVM and Random Forest. Select the decision threshold using training-fold predictions and evaluate recall on held-out cases.
- **A2 — Concrete Compressive Strength Prediction.** Predict concrete strength in MPa from mixture ingredients and curing age. Compare regression models and examine how prediction error varies across age groups.
- **A3 — Dry Bean Variety Recognition.** Classify seven bean varieties from 16 numerical measurements. Compare three classifiers and examine how class weighting and PCA affect performance.
- **B1 — Fake Job Posting Detection.** Identify fraudulent job advertisements using posting text and structured fields. Compare both input types and choose fraud-detection thresholds using validation predictions.
- **B2 — Predicting Wine Critic Scores.** Predict wine scores from tasting notes and metadata. Compare four predictors and measure how much the tasting notes improve accuracy over metadata alone.
- **B3 — Predicting Star Ratings of E-Commerce Clothing Reviews.** Predict ratings from one to five stars using review text, reviewer age, positive feedback count and product categories. Use macro-F1 to give each rating equal weight in evaluation.
- **C1 — English-to-Urdu Neural Machine Translation.** Compare an attention-based GRU with pretrained MarianMT on the same English sentences and Urdu references, using sacreBLEU and chrF.
- **C2 — Abstractive Summarization of BBC News Articles.** Generate one-sentence summaries for XSum articles. Compare Lead-1, a GRU with attention and fine-tuned T5-small using ROUGE-1, ROUGE-2 and ROUGE-L.
- **C3 — Image Captioning on Flickr8k.** Generate English captions with an LSTM decoder using image features from ResNet-50 or EfficientNet-B0. Compare decoding methods using BLEU scores and inspect captions alongside their photographs.

## How to Run

1. Choose a task from the table and open its notebook.
2. Open the notebook in Google Colab. Alternatively, download the `.ipynb` file and upload it through **File → Upload notebook** in Colab.
3. Read the setup cells first. When a task requires a dataset upload, follow its `data/README.md` instructions and use the expected filename. A1 loads its dataset directly through scikit-learn. B2 expects `/content/winemag-data-130k-v2.csv`.
4. For C1, C2 and C3, choose **Runtime → Change runtime type** and select a GPU if available.
5. Run the cells in order. If a cell asks for a dataset or saved checkpoint, provide the requested file before continuing.
6. Use the PDF report linked beside each notebook to review the methodology, figures, results and conclusion.

## Repository Guide

| Location | Contents |
|---|---|
| Task notebook (`.ipynb`) | Code, explanations and saved outputs |
| `data/README.md`, where provided | Dataset source, expected filename and loading instructions |
| `figures/` | Figures used for exploration and evaluation |
| `report/` | Final PDF report |
| `report/source/` | Editable report source |
| [requirements.txt](requirements.txt) | Python dependencies used across the notebooks |
| [AI_DISCLOSURE.md](AI_DISCLOSURE.md) | Task-specific disclosures of AI assistance |
