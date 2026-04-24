# All Shapes and Colors v3 Solution

This workspace contains a reproducible notebook solution for the Kaggle-style **All Shapes and Colors v3** image prediction task.

## Project Layout

- `Kaggel Comp.pdf` - competition instructions.
- `all-shapes-and-colors-v-3/` - raw competition data folder.
- `all-shapes-and-colors-v-3/sample_submission.csv` - Kaggle-provided submission template.
- `all-shapes-and-colors-v-3/dataset_v4/train.csv` - training image paths and labels.
- `all-shapes-and-colors-v-3/dataset_v4/test.csv` - test image paths.
- `all-shapes-and-colors-v-3/dataset_v4/train_dataset/` - training PNG images.
- `all-shapes-and-colors-v-3/dataset_v4/test_dataset/` - test PNG images.
- `codes/shapes_colors_solution.ipynb` - main notebook/report.
- `codes/submission.csv` - generated Kaggle submission file.
- `codes/train_color_features.npz` - generated cache for training image features.
- `codes/test_color_features.npz` - generated cache for test image features.

## How to Reproduce

1. Open `codes/shapes_colors_solution.ipynb` in VS Code.
2. Select the `.venv` Python kernel if prompted.
3. Run all notebook cells from top to bottom.
4. The notebook writes all generated output files into `codes/`.
5. Upload `codes/submission.csv` to Kaggle.

## Model Approach

The final submission uses a deterministic computer-vision pipeline:

1. Segment red, green, and blue pixels from each image.
2. Find connected components for each color mask.
3. Fill object holes caused by texture/noise.
4. Classify shape geometry using boundary radius features.
5. Format predictions as Python list strings of `(shape, color)` tuples.

The notebook also evaluates a from-scratch KNN fallback. KNN performs well in local cross-validation, but the final submission keeps the geometry-rule detector because it avoids adding extra tuples from training-set label priors on the hidden test images.

## Validation

The generated `codes/submission.csv` was checked for:

- Correct columns: `image_path,label`.
- Exactly 1,000 rows.
- Same row order as `dataset_v4/test.csv`.
- Valid Python list-of-tuples label formatting.
- Allowed shapes only: `circle`, `square`, `triangle`.
- Allowed colors only: `red`, `green`, `blue`.
- No duplicate tuples inside a prediction row.

The true test labels are hidden, so exact correctness can only be confirmed by Kaggle scoring.
