# Predicting Next-Month Credit Card Default

CIS4020 course project. Can a client's credit limit, demographics and six months of payment history predict whether they default on their credit card payment next month? And does a random forest improve on logistic regression?

## Results

|                                     | Value                                                                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------------- |
| Primary metric                      | Average precision (AP) on a held-out 20% test set, target AP ≥ 0.45 (set before modelling) |
| Constant-score baseline             | AP 0.221                                                                                    |
| Logistic regression (5-fold CV)     | AP 0.544                                                                                    |
| Random forest (5-fold CV, selected) | AP 0.560                                                                                    |
| Random forest (test set, n = 5,993) | **AP 0.552**, ROC-AUC 0.773, precision 0.500, recall 0.579 at threshold 0.2451        |

The random forest met the target. Its lead over logistic regression in cross-validation (0.0158 AP) is about the size of the fold-to-fold variation, so the two models are roughly tied. The notebook and the report also cover error rates by sex and age group, limitations and ethics.

## Data

[Default of Credit Card Clients](https://doi.org/10.24432/C55S3H), UCI Machine Learning Repository dataset #350 (Yeh, 2009), CC BY 4.0. It holds 30,000 clients of a Taiwanese bank, with payment histories from April to September 2005 (25 columns).

The spreadsheet (`default of credit card clients.xls`) and its ZIP are included in the repository. If both are missing, the notebook downloads the ZIP from UCI and extracts it.

## Repository contents

| Path                                                                           | Contents                                                                                                                                                       |
| ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `proposal.ipynb`                                                             | The full pipeline: problem framing, data understanding, cleaning, EDA, feature engineering, modelling, threshold selection, test evaluation and error analysis |
| `requirements.txt`                                                           | Python dependencies                                                                                                                                            |
| `default of credit card clients.xls`, `default_of_credit_card_clients.zip` | The raw dataset                                                                                                                                                |
| `figures/`                                                                   | Figures exported from the notebook and used in the report                                                                                                      |
| `CIS4020 - Course Project.pdf`                                               | The assignment brief                                                                                                                                           |
| `CIS4020_Proposal_Daniel_Levesque_Scafetta_Verma.pdf`                        | The project proposal                                                                                                                                           |

## How to reproduce

Requires Python 3 (the project was run with Python 3.14).

```bash
git clone https://github.com/AlexDaniel5/cis4020-course-project.git
cd cis4020-course-project
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook proposal.ipynb  # or open it in VS Code / JupyterLab
```

Run all cells from top to bottom in a fresh kernel. A full run takes a few minutes, mostly for the grid search and the out-of-fold threshold selection.

To run it without opening a browser:

```bash
jupyter nbconvert --to notebook --execute proposal.ipynb --output executed.ipynb
```

`jupyter` itself is not in `requirements.txt` (only `ipykernel` is). If you don't use an editor with built-in notebook support, install it with `pip install notebook`.

**Determinism.** All randomness (the train/test split, the cross-validation folds and the random forest) uses seed 42, so a fresh run reproduces the numbers above.

## Method in brief

1. **Cleaning:** 35 duplicate rows removed. Undocumented EDUCATION and MARRIAGE codes merged into "others" and flagged. Outliers, negative bills and over-limit bills kept after inspection.
2. **Split:** stratified 80/20 train/test split, made before any exploration. All EDA, feature engineering, model selection and threshold choice use the training set only.
3. **Features:** delays capped at three months, a count of late months, repayment-status categories, mean bill, log mean payment, bill-to-limit and paid-to-billed ratios, and age bands. Sex is excluded from the models and used only for subgroup evaluation.
4. **Models:** a constant-score baseline, logistic regression and a random forest, all in scikit-learn pipelines and tuned by 5-fold stratified cross-validation on AP.
5. **Threshold:** chosen to maximise default-class F1 on out-of-fold training predictions, then fixed before the test set was used.
6. **Evaluation:** the test set is scored once, with AP, ROC-AUC, precision, recall, F1, a confusion matrix, and error rates by sex and age band.

## Team

| Member           | Contribution                                                        |
| ---------------- | ------------------------------------------------------------------- |
| Luc Levesque     | Data audit and cleaning, train/test split and leakage check         |
| Alexander Daniel | Exploratory data analysis and visualisation; final review           |
| Matthew Scafetta | Feature engineering, model comparison and threshold selection       |
| Mukul Verma      | Evaluation, error analysis, ethics and limitations, report assembly |

## AI use

Generative AI was used as a supplementary resource to assist with drafting modelling code and explanations, executing and reviewing the notebook, verifying that model selection and threshold tuning used training data only, checking reported results against notebook outputs, and refining the report based on the final notebook results. All methods, code, analysis, and conclusions were reviewed and understood by the team.
