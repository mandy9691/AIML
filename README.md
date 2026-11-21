# AIML-501 Streamlit App — Verified Package

Includes the two trained .pth models, Streamlit app, requirements, metrics, and two example X-rays.

Run: `pip install -r requirements.txt` then `streamlit run app.py`.

Verified inference:
NORMAL_test.jpeg: ResNet18 NORMAL 55.55%; DenseNet121 PNEUMONIA 67.78%.
PNEUMONIA_test.jpeg: ResNet18 PNEUMONIA 82.49%; DenseNet121 PNEUMONIA 79.38%.

These are output scores, not clinical probabilities. Do not use for medical decisions.
External-image and unrelated-image tests have not yet been performed.
