# <img src="GhostGator.png"/> Phantom Positions

> Data science for detecting fraudulent job postings in online marketplaces.

---

## 👤 Portfolio Note

This project was originally completed as part of a team for **CAP4770 – Introduction to Data Science (University of Florida, Spring 2026)**.

My contributions included:
- Designing and validating the preprocessing pipeline
- Building and analyzing model comparison visualizations
- Organizing the repository and final deliverables

This version of the repository is maintained as a **personal portfolio project**, with continued improvements and refinements over time.

---

## 📌 Project Overview

The advent of online job platforms like Indeed, Glassdoor, and LinkedIn has made it easier than ever for employers and job seekers to connect.

However, this accessibility also introduces a serious risk:  
**fraudulent job postings designed to collect sensitive data, extract fees, or mislead applicants.**

PhantomPositions addresses this problem by applying data science techniques to classify job postings as **real or fraudulent**, and by comparing multiple models to determine what works best.

---

## 🧠 Approach

We evaluate three models:
- Logistic Regression (LR)
- Support Vector Machine (SVM)
- Random Forest (RF)

Across three feature conditions:
- Text only (TF-IDF)
- Metadata only
- Combined features

The goal is not just performance, but understanding:
- how feature representation impacts results
- tradeoffs between precision and recall
- which models are most practical in real-world scenarios

---

## 📊 Key Results

- **Combined features** produced the strongest overall performance across all models  
- **SVM** achieved the best balance (highest F1 score)  
- **Logistic Regression** achieved the highest recall (best at catching fraud)  
- **Random Forest** performed best when only metadata was available  

👉 Takeaway:  
**Feature engineering had a greater impact than model selection in this project**

---

## ⚙️ Project Setup

### Environment and Dependencies

<details>
<summary>If using Windows 10 or Later</summary>
  
  <br>
  You may need to <strong>enable Long Paths</strong> to avoid issues with file
  paths during setup. You can do this by modifying your Registry.

  <a href ="https://www.youtube.com/watch?v=JIBsJx7U0Xw"> Watch this video for a
  step-by-step walkthrough on how to enable Long Paths in Windows 11</a>

</details>

After cloning the repository, run the following:
```
cd PhantomPositions
python -m venv venv
```

Then activate the virtual environment:

<details>
<summary>For Windows</summary>
  
```
.\venv\Scripts\activate
```
</details>

<details>
<summary>For Linux/macOS</summary>
  
```
source venv/bin/activate
```
</details>

From there, just install the dependencies from `requirements.txt`:
```
pip install -r requirements.txt
```

### 📥 Obtaining the Dataset

This project uses the EMSCAD dataset.

Windows:
```bash
.\download_data.bat
```

Linux/macOS:
```bash
sh download_data.sh
```

---

### ✅ Verify Setup

Run:

```
src/environment_test.ipynb
```

This ensures everything is configured correctly.

If something doesn’t run the first time, don’t panic. Just double-check that:
- your virtual environment is activated  
- dependencies are installed  
- the dataset was downloaded successfully  

…and then try again. Environment issues are usually something small and fixable.

---

## ▶️ Running the Project

### Data Exploration
```
src/dataExploration.ipynb
```

### Individual Models
- Random Forest → `src/rf.ipynb`
- SVM → `src/svm.ipynb`
- Logistic Regression → `src/lr.ipynb`

Each notebook:
- Uses the same preprocessing pipeline
- Outputs confusion matrix, ROC curve, and precision-recall curve

---

### 📊 Model Comparison

```
src/modelComparison.ipynb
```

This notebook:
- Combines all model results
- Generates comparison visualizations
- Saves figures to the `outputs/` directory

---

## 📁 Outputs

Final visualizations are stored in:

```
outputs/
```

Including:
- F1 score comparison heatmap
- Confusion matrices
- ROC curves
- Precision/recall comparisons

---

## 🚀 Future Improvements

- Threshold tuning to reduce false positives  
- Cross-validation for more robust evaluation  
- Expanding dataset to reflect modern (post-COVID) job market trends  

---

## 🐊 Final Note 👻

Phantom Positions demonstrates that **well-designed preprocessing and feature representation can rival model complexity** in real-world classification problems.

Better data → better decisions → safer job markets