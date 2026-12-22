# Saved model bundle

Notebook 05 generates `pm25_random_forest_models.joblib` here. The ZIP already includes the verified trained model bundle for one-hour and three-hour forecasts.

It includes the models, selected hyperparameters, feature order, training medians and scikit-learn version. Use scikit-learn 1.8.0. Only load a trusted Joblib file.

Git ignores the binary model. Teammates can copy it from the ZIP or generate it locally with notebook 05. Do not commit large models unless your team deliberately adopts an artifact store or Git LFS.
