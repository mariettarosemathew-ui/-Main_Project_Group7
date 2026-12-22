# Experiment results

These small CSV tables are included in Git because they document the actual previously executed experiments.

- model_comparison_validation.csv: three algorithms and persistence baseline, both horizons
- fine_tuning_validation.csv: four Random Forest settings per horizon
- selected_settings.csv: original versus selected validation MAE
- final_test_results.csv: final selected Random Forest versus persistence on the reserved test period

MAE and RMSE are in µg/m³. R2 is a regression score, not classification accuracy. Fit time depends on the execution computer.
The notebook output tables also record the results. Rerunning notebooks does not automatically overwrite these reference tables; update them intentionally only when documenting a new experiment.
