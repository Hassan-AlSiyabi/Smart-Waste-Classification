# Smart Waste Classification

Six-class waste image classification comparing a **Custom CNN** (trained from scratch) with **MobileNetV2** (ImageNet weights, frozen base).

This GitHub repository contains the course submission files requested by the instructor:

```text
smart-waste-classification/
├── Smart_Waste_Classification.ipynb
└── README.md
```

The dataset, saved `.keras` models, and `results_garbage/` outputs were used during the local experiment. They are **not** included in this repository.

## Dataset

Local folder used in the notebook: `Garbage_classification`

| Class | Images |
|-------|-------:|
| cardboard | 3,060 |
| glass | 3,150 |
| metal | 3,817 |
| paper | 3,851 |
| plastic | 4,425 |
| trash | 4,227 |
| **Total** | **22,530** |

Stratified split: **70% / 15% / 15%** train / validation / test, `random_state=42` (15,771 / 3,379 / 3,380).

## Models (held-out test)

| Model | Accuracy | Loss | Weighted F1 |
|-------|---------:|-----:|------------:|
| Custom CNN | 51.42% | 1.2996 | 0.5135 |
| MobileNetV2 | 75.50% | 0.6724 | 0.7552 |

## How to run

1. Clone this repository and open `Smart_Waste_Classification.ipynb`.
2. Install the libraries used in the notebook, for example:

```text
tensorflow
numpy
pandas
scikit-learn
Pillow
matplotlib
seaborn
gradio
```

3. To **retrain or re-evaluate**, the local working directory must contain `Garbage_classification/` (the notebook uses `Path.cwd()`).
4. To **run the Gradio demo without retraining**, the saved models `custom_cnn_garbage.keras` and `mobilenetv2_garbage.keras` must be in the same folder as the notebook.
5. The Gradio interface is a **local** demonstration (localhost), not a public hosted app.

## Notes

- Input size: 128×128 RGB.
- Custom CNN uses `/255.0` normalization; MobileNetV2 uses official `preprocess_input`.
- No data augmentation, class weights, or MobileNetV2 fine-tuning in this experiment.
- Training used EarlyStopping on `val_loss` (patience 5, restore best weights), maximum 30 epochs.
