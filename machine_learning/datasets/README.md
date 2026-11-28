# Datasets

## Person distance training data

File: `person_distance_training.csv`

The committed dataset contains 120 samples, 30 samples at each reference distance: 1.0 m, 1.5 m, 2.0 m, and 2.5 m.

| Column | Meaning |
|---|---|
| `Distance (m)` | Reference distance to the person, metres |
| `Sample` | Sample index within distance group |
| `Height (px)` | Person bounding-box height |
| `Area (px^2)` | Person bounding-box area |

The training script maps the values to `distance`, `height`, and `area`. It compares linear-regression models using height, area, and combined features. A held-out split of 30 samples is used to evaluate MAE, RMSE, and R², and the selected model is saved to `person_distance_model.pkl`.

## Reported model result

Combined-feature model: MAE 9.95 cm, RMSE 12.0 cm, R² 0.9539 on 30 held-out samples. 22 of 30 samples (73%) were within 15 cm, and the largest absolute error was 22.1 cm. The test split is drawn from the same four distance groups, with similar capture conditions; it is not independent validation of new distances or people.

## Limitations and next dataset version

- The dataset contains four discrete reference distances only.
- Repeated frames/samples from a limited capture setup do not prove generalization.
- Distance-dependent bias is present.
- More reference distances between and beyond the current range, multiple people, camera angles, lighting, and independent sessions should be collected.
- Keep raw samples and the capture protocol; do not silently mix data with different camera settings or labels.

Do not add personally identifying images or private recordings. Preserve units and collection conditions.