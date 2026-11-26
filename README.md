## Hi there 👋

# 💫 About Me:
😃 I'm Dương Phan (Phan Xuân Dương), a Vietnamese Data Science student<br>🎓 Third-year Data Science student at HUTECH University<br>🔬 Co-author of 3 research papers on **graph machine learning**, **fraud detection** and **technology-adoption analytics**<br>👀 Looking for internship opportunities in **Data Science / Machine Learning / Data Analytics**<br>💬 Open to chat & collaborate!

# 🎓 Education
**Ho Chi Minh City University of Technology (HUTECH)** <br>
B.S. in Data Science — Third-year student <br>
GPA: 3.2/4.0 <br><br>
🗣️ **Languages**: Vietnamese (native), English

# 💻 Tech Stack:
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![R](https://img.shields.io/badge/r-%23276DC3.svg?style=for-the-badge&logo=r&logoColor=white) ![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white) ![LaTeX](https://img.shields.io/badge/latex-%23008080.svg?style=for-the-badge&logo=latex&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white) ![PyG](https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=for-the-badge&logo=pyg&logoColor=white) ![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFFF?style=for-the-badge&logo=yolo&logoColor=black) ![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=for-the-badge&logo=opencv&logoColor=white) ![NetworkX](https://img.shields.io/badge/NetworkX-2C5BB4?style=for-the-badge) ![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=for-the-badge) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) ![SmartPLS](https://img.shields.io/badge/SmartPLS_4-1F6FB2?style=for-the-badge) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white) ![Selenium](https://img.shields.io/badge/-selenium-%43B02A?style=for-the-badge&logo=selenium&logoColor=white) ![Jupyter](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)

## 🔝 Top Projects

### 🔬 Research Papers

#### 🕵️ Actor-Level Clustering for Detecting Money-Laundering Groups in Bitcoin (Elliptic++) — *1st author*
🔗 [Project Repository](https://github.com/11a4phanxuanduong-prog/elliptic-actor-graph) | 📄 [Paper](https://github.com/11a4phanxuanduong-prog/elliptic-actor-graph/blob/main/paper/elliptic-actor-graph-paper.pdf)

- Built a memory-efficient pipeline (8 GB RAM) on **822,942 Bitcoin wallet addresses and 2.87M address-to-address edges**: deduplication, feature aggregation and a weighted actor graph.
- Benchmarked **6 unsupervised methods**: Louvain, Leiden, Spectral, Girvan–Newman, **Node2Vec + KMeans** and **GAE + KMeans**, evaluated with modularity, silhouette, ARI/NMI and illicit enrichment.
- Weighted Leiden found **887 communities (modularity 0.92)**, including one with **12.3× illicit enrichment**. Also showed that strong internal metrics (modularity 0.925, silhouette 0.751) do not guarantee meaningful fraud clusters (ARI ≈ 0).

#### 📰 Fake News Detection on Twitter Retweet Propagation Trees — *co-author*
🔗 [Project Repository](https://github.com/11a4phanxuanduong-prog/graph-fake-news-detection) | 📄 [Paper](https://github.com/11a4phanxuanduong-prog/graph-fake-news-detection/blob/main/paper/graph-fake-news-detection_paper.pdf)

- Modeled news as propagation graphs with **768-dim BERT node features** (UPFD: PolitiFact, GossipCop) and compared **8 models**: MLP baselines, GCN, GraphSAGE, BiGCN, GCNFN, PSGT and an adaptive 3-branch evidence router.
- Ran per-model hyper-parameter optimization and evaluated every model on the official test set over 10 seeds. Best models: **F1-fake 0.840 (GraphSAGE, PolitiFact)** and **0.977 (PSGT, GossipCop)**.
- Showed through ablation and robustness tests that which evidence matters (text vs. propagation structure) **flips between datasets**, and that adaptive routing does not automatically beat simpler baselines.

#### 🤖 Necessary & Sufficient Conditions for Students' Generative-AI Adoption — *co-author*
🔗 [Project Repository](https://github.com/11a4phanxuanduong-prog/genai-adoption-pls-sem-nca) | 📄 [Paper](https://github.com/11a4phanxuanduong-prog/genai-adoption-pls-sem-nca/blob/main/paper/paper.pdf)

- Surveyed **328 university students** and cleaned 523 raw responses with attention checks and straight-lining filters. Modeled ChatGPT/Gemini/Copilot adoption with an extended **UTAUT2 + Trust** model.
- Combined **PLS-SEM** (bootstrapping 5,000), **Necessary Condition Analysis** (10,000 permutations) and **cIPMA**. The model explains **63.6%** of intention and **55.8%** of usage.
- Found that facilitating conditions, social influence and hedonic motivation are **not significant in SEM but are necessary conditions** for intention, and turned this into priorities for university AI policy and training.

---
### 🧠 Machine Learning & Computer Vision

#### 🚗 Automatic Parking Management with Vietnamese License Plate Recognition
🔗 [Project Repository](https://github.com/11a4phanxuanduong-prog/license_plate_printingg)

- Built an end-to-end pipeline: **YOLOv8n** plate detection → resize/padding → fine-tuned **PaddleOCR (PP-OCRv4)** recognition, trained on 4,577 detection images and 12,515 OCR crops.
- Reached **precision 0.956 / mAP@50 0.861** for detection at **~44 ms per image**, and **85.6% exact-plate accuracy** (normalized edit distance 0.95) for OCR. Rare characters were re-balanced with targeted augmentation.
- Deployed a **Streamlit + SQLite** app for vehicle check-in/check-out, fee calculation, daily revenue reports and CSV export.

#### 🛒 E-Commerce Customer Segmentation, Churn Prediction & Revenue Forecasting
🔗 [Project Repository](https://github.com/11a4phanxuanduong-prog/customer-churn-clustering)

- Segmented **8,000 customers / 25,000 orders** with PCA, **K-Means** and **DBSCAN**, finding a high-value segment (21.9%) and 5.7% outliers.
- Compared 6 churn classifiers with **SMOTE** for class imbalance. Logistic Regression gave the best churn detection (**ROC-AUC 0.75**), and a balanced SVM caught 7× more churners than K-NN.
- Forecast weekly revenue with ARIMA, SARIMA and **Holt-Winters**; the best model reached **MAPE 14.3%**. Turned the results into retention and inventory recommendations.

#### 📈 Market Regime Detection with Hidden Markov Models (S&P 500)
🔗 [Project Repository](https://github.com/11a4phanxuanduong-prog/hidden-market-forecast)

- Engineered return, volatility and drawdown features from **35+ years of S&P 500 data** and fit a **3-state Gaussian HMM** (Baum-Welch).
- Used Viterbi and Forward-Backward inference to label bull, bear and sideways regimes. The bear regime lines up with the 2001, 2008, 2020 and 2022 crises, and regimes are highly persistent (self-transition 0.97–0.99).

---
### 🛠 Coursework & Practice
- 📊 [**Code-R**](https://github.com/11a4phanxuanduong-prog/Code-R): R labs on data cleaning, visualization, probability and statistics, clustering (K-Means / hierarchical / DBSCAN) and regression.
- 🕸️ [**selendium**](https://github.com/11a4phanxuanduong-prog/selendium) · [**Repo**](https://github.com/11a4phanxuanduong-prog/Repo): web scraping with Selenium into pandas DataFrames and SQLite.

## 📫 Contact
- 💼 LinkedIn: [in/dương-phan-52ba72415](https://linkedin.com/in/d%C6%B0%C6%A1ng-phan-52ba72415)
- 📘 Facebook: [ac.vo.961](https://facebook.com/ac.vo.961)
