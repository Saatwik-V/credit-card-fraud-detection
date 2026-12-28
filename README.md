<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/banner-phone.svg">
  <img src="docs/assets/banner.svg" width="100%" alt="Fraud Detection: linear algebra that flags card fraud with rank, QR and eigenanalysis on 10,000 transactions">
</picture>

<p align="center">
<br>
<b>Team project</b> &nbsp;·&nbsp; Linear Algebra and Analysis course, PES University &nbsp;·&nbsp; <a href="#try-it">Try it</a> &nbsp;·&nbsp; <a href="PROJECT_ANALYSIS_REPORT.md">Full analysis</a>
</p>

## What it does

Each of 10,000 card transactions becomes a row of 12 numbers. The project then uses linear algebra, not a black-box model, to decide which ones look fraudulent: it checks the features are independent, solves a least-squares problem with a QR decomposition, and uses eigenanalysis to see how fraud differs from normal spending.

<table>
  <tr>
    <td width="33%" valign="top"><h3>Checks the features</h3>A rank analysis shows all 12 features are independent, so none can be dropped as redundant.</td>
    <td width="33%" valign="top"><h3>Solves it stably</h3>Gram-Schmidt builds a QR decomposition, which solves the least-squares fit without the numerical trouble of the normal equations.</td>
    <td width="33%" valign="top"><h3>Explains the pattern</h3>Eigenanalysis of the covariance matrix shows where fraud sits relative to legitimate transactions.</td>
  </tr>
</table>

## How it works

<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/flow-phone.svg">
  <img src="docs/assets/flow.svg" width="100%" alt="Build the matrix, check the rank, QR decomposition, eigenanalysis, then predict in a Flask page">
</picture>

The work is split across four notebooks in [`notebooks/`](notebooks/), one per stage, and a small Flask page in [`frontend/`](frontend/) scores a transaction you type in.

## Results

Measured on the saved predictions in `data/`, which I re-counted from the files:

| Measure | Value |
|---|---|
| Transactions | 10,000, of which 151 are fraud (1.51%) |
| Accuracy | 98.73% |
| Frauds caught | 81 of 151 (53.6%) |
| False alarms | 57 of 9,849 legitimate (0.58%) |
| Precision | 58.7% |

Accuracy looks high mostly because fraud is rare: a model that says "legitimate" every time would score 98.49%. The honest number is recall, and this model misses almost half of the fraud. It is a linear-algebra teaching project, not a production detector. [`PROJECT_ANALYSIS_REPORT.md`](PROJECT_ANALYSIS_REPORT.md) has the full walkthrough of each stage.

## Try it

You need Python 3.10 or newer (tested on 3.13). The trained model and all saved matrices are committed, so you can score transactions without re-running anything.

```bash
git clone https://github.com/Saatwik-V/credit_card_fraud_detection.git
cd credit_card_fraud_detection
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

**1. Score a transaction in the browser**

```bash
./run_frontend.sh        # same as: cd frontend && python app.py
```

Open <http://127.0.0.1:8080> (port 8080, because macOS reserves 5000), fill in the form and read the risk level and the five features that moved the score most. The code is in [`frontend/app.py`](frontend/app.py) (model loading and the `/predict` route), [`frontend/templates/index.html`](frontend/templates/index.html) and [`frontend/static/`](frontend/static/). To call it without the page:

```bash
curl -s -X POST localhost:8080/predict -H 'content-type: application/json' \
  -d '{"amount":4200,"transaction_hour":3,"merchant_category":"Electronics","foreign_transaction":1,"location_mismatch":1,"device_trust_score":30,"velocity_last_24h":9,"cardholder_age":34}'
```

**2. Re-run the maths**

```bash
jupyter lab notebooks/    # run the four notebooks in order, top to bottom
# or, without a browser:
for n in notebooks/Person*.ipynb; do jupyter nbconvert --to notebook --execute --inplace "$n"; done
```

The notebooks read [`data/dataset.csv`](data/dataset.csv) and write the matrices in `data/` and the model in `models/`, so each one needs the one before it. All four were executed from a clean copy of the repository to check this.

**3. The menu script**

`python quickstart.py` is a small menu, not a pipeline runner: option 1 prints the notebook commands above, 2 starts the Flask page, 3 checks that the model and matrices exist, 4 prints the saved metrics.

<details>
<summary><code>ls</code>&nbsp; what is in the repository</summary>
<br>

| Path | What it is |
|---|---|
| `notebooks/` | The four stage notebooks: data and matrix, rank, QR and prediction, eigenanalysis |
| `frontend/` | Flask app and page that score a transaction |
| `data/` | Dataset and the saved matrices and predictions |
| `models/` | The saved model |
| `report/` | Quick start, structure and implementation notes, plus a results figure |

</details>
