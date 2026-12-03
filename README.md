# Malicious Email Detector

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Malicious+Email+Detector&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="Malicious Email Detector banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/Email-spam-detector"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/Email-spam-detector?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/Email-spam-detector/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/Email-spam-detector?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/Email-spam-detector/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/Email-spam-detector?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


An NLP classification project that labels email text as **safe (ham)** or **malicious (spam/phishing)**. The saved inference pipeline combines text cleaning, TF-IDF feature extraction, and a Keras Artificial Neural Network (MLP).

<p align="center">
  <img src="https://img.shields.io/badge/Python-ML-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/scikit--learn-TF--IDF-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Task-Binary%20classification-2563EB" alt="Binary classification">
</p>

## Problem

Email-based scams and phishing attempts often use urgent language and deceptive links. This project explores whether the text content of an email can help distinguish potentially malicious messages from legitimate ones.

**Important:** This is an educational classifier, not a production email-security gateway. Do not rely on it as the only control for security decisions.

## Pipeline

```mermaid
flowchart TD
    A[Email text] --> B[Text normalization]
    B --> C[Remove URLs, digits and punctuation]
    C --> D[TF-IDF vectorization]
    D --> E[ANN / MLP classifier]
    E --> F{Predicted probability}
    F -->|Above threshold| G[Malicious / spam]
    F -->|Below threshold| H[Safe / ham]
```

## Model architecture

The project README's original training notes describe this network:

```text
TF-IDF input (3,000 features)
        |
Dense(128, ReLU)
        |
Dropout(0.30)
        |
Dense(64, ReLU)
        |
Dropout(0.30)
        |
Dense(1, Sigmoid)
```

- Optimizer: Adam
- Loss: Binary cross-entropy
- Regularization: Dropout and EarlyStopping

## Dataset and reported evaluation

The original project notes describe a merged collection of public email corpora, including Enron, Ling-Spam, CEAS 2008, Nazario, Nigerian Fraud, and SpamAssassin sources. The notes report approximately 80,726 cleaned examples.

The previous README reported **98.45% test accuracy** and class-wise precision/recall values around 0.98–0.99. These are author-reported results; reproduce the notebook's split, preprocessing, and evaluation before comparing them with other models. Dataset provenance and redistribution terms should be checked before republishing the source data.

## Repository contents

| File | Purpose |
|---|---|
| `Emailspam.ipynb` | Training and exploration notebook |
| `mal_email_detector.keras` | Saved Keras model |
| `tfidf_vectorizer.joblib` | Fitted TF-IDF transformer required for inference |

## Run inference with the saved artifacts

Install the required packages:

```bash
python -m venv .venv
```

Activate the environment, then install:

```bash
pip install tensorflow scikit-learn joblib numpy
```

Example:

```python
import re
import string
import joblib
from tensorflow.keras.models import load_model

model = load_model("mal_email_detector.keras")
vectorizer = joblib.load("tfidf_vectorizer.joblib")

def clean_text(text: str) -> str:
    text = str(text).lower()
    text = re.sub(r"http\S+", "", text)
    text = re.sub(r"\d+", "", text)
    text = text.translate(str.maketrans("", "", string.punctuation))
    return re.sub(r"\s+", " ", text).strip()

email = "Your account has been suspended. Click here to verify immediately."
features = vectorizer.transform([clean_text(email)]).toarray()
probability = float(model.predict(features, verbose=0)[0][0])

label = "Malicious / spam" if probability > 0.5 else "Safe / ham"
print(f"{label} (score: {probability:.3f})")
```

The vectorizer used for inference must be the same fitted artifact used during training. Changing cleaning rules or vectorizer settings requires retraining or re-exporting compatible artifacts.

## Limitations

- English email text only, according to the original project notes.
- TF-IDF does not model word order or deep semantic context.
- Sender reputation, email headers, SPF/DKIM/DMARC results, and URL reputation are not included in the text-only model.
- Older corpora may not represent current phishing tactics.
- False positives and false negatives are possible.

## Future work

- Add header, sender-domain, and URL features.
- Evaluate transformer-based text encoders.
- Separate spam and phishing into distinct classes.
- Add a small web interface and a documented, repeatable evaluation script.

## License

No license file was identified during this README refresh. Check dataset and model artifact terms before redistribution.