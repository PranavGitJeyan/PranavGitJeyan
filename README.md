# Hi, I'm Pranav Jeyan

I'm a second-year computer science student working toward a career in AI engineering. I build machine learning applications and study where their predictions fail.

One question connects my projects: **What happens when the model gets it wrong?** In incident review, a missed warning deserves attention. In water quality prediction, a false reassurance is the error I want to reduce. Those differences shape how I evaluate each model.

## Selected work

### [SentinelSIF](https://github.com/PranavGitJeyan/sentinelsif) · Natural language processing

I built a prototype to flag signs of serious injury risk in industrial near-miss reports. It combines a TF-IDF and logistic regression baseline, Gemini analysis and explicit safety rules. The prototype uses proxy and synthetic data, so its performance on operational reports remains an open question.

[Explore the baseline](https://github.com/PranavGitJeyan/sentinelsif/blob/main/backend/ml/baseline.py) · [Read the guardrail tests](https://github.com/PranavGitJeyan/sentinelsif/blob/main/tests/test_guardrails.py) · [See the original demo](https://github.com/PranavGitJeyan/sentinelsif-legacy)

### [Plant disease classification](https://github.com/PranavGitJeyan/plant-disease-classification) · Computer vision

I used MobileNetV2 transfer learning to classify leaf images across 38 categories. The model classified **186 of 190 images** correctly in the saved evaluation. My next question is how well that result holds up on phone photos with uneven lighting and cluttered backgrounds.

[Training code](https://github.com/PranavGitJeyan/plant-disease-classification/blob/main/train.py) · [Classification report](https://github.com/PranavGitJeyan/plant-disease-classification/blob/main/classification_report.txt)

### [Water quality prediction](https://github.com/PranavGitJeyan/water-quality-prediction) · Applied machine learning

I tuned a random forest's decision threshold to reduce false positives. On the test set, 44 of 55 samples predicted potable were correctly classified. That gave **80% precision and about 17% recall**. The trade-off makes this a useful experiment in model evaluation, but the predictions cannot establish drinking-water safety.

[Explore the notebook](https://github.com/PranavGitJeyan/water-quality-prediction/blob/main/Water_Quality_Prediction.ipynb)

## Tools I use

- **Data and modeling** — Python, pandas, NumPy, scikit-learn, TensorFlow and Keras
- **Applications** — FastAPI, Streamlit, SQLite and JavaScript

## More projects

[PharmAI research search](https://github.com/PranavGitJeyan/pharmai-research-assistant) · [AI travel planner](https://github.com/PranavGitJeyan/ai-travel-planner) · [Python fundamentals](https://github.com/PranavGitJeyan/python-fundamentals) · [Merchant margin calculator](https://github.com/PranavGitJeyan/merchant-margin-calculator)
