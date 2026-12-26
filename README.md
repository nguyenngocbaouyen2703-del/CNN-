# CNN Image Classification Lab

A collection of computer vision and deep learning classification experiments built with **TensorFlow / Keras** and **OpenCV** on Google Colab.

## Projects Overview

| Notebook | Task | Model / Approach | Input Size | Notes |
| --- | --- | --- | --- | --- |
| [`Flowers.ipynb`](./Flowers.ipynb) | Oxford 17 Flowers classification | MobileNetV2 (transfer learning + fine-tuning) | `180 x 180 x 3` | Downloads Oxford 17 Flowers dataset, freezes base model then fine-tunes with RMSprop (`lr=1e-5`), includes batch test prediction |
| [`Monanvietnam.ipynb`](./Monanvietnam.ipynb) | Vietnamese food classification | Custom 4-layer CNN (`Conv2D` 32→64→128→256) | `128 x 128 x 3` | Trained with `ImageDataGenerator` (20,109 train / 5,027 validation images) |
| [`Money.ipynb`](./Money.ipynb) | Currency / banknote classification | MobileNetV2 (transfer learning) | `224 x 224 x 3` | `80/20` train/validation split, 10 epochs with Adam optimizer |
| [`Palmistry.ipynb`](./Palmistry.ipynb) | Palm image classification | OpenCV preprocessing + MobileNetV2 | `224 x 224 x 3` | CLAHE contrast enhancement, Gaussian blur, and Canny edge detection before classification |

## Tech Stack

- **Frameworks:** TensorFlow, Keras
- **Vision & Data:** OpenCV (`cv2`), NumPy, Matplotlib, `ImageDataGenerator`
- **Environment:** Google Colab (T4 GPU)

## How to Run

1. Open any `.ipynb` file on GitHub and click **Open in Colab** (or upload it to [Google Colab](https://colab.research.google.com/)).
2. Enable a GPU runtime (*Runtime → Change runtime type → T4 GPU*).
3. Provide the corresponding dataset path in Google Drive or local Colab storage (`Monanvietnam`, `Money`, and `Palmistry` expect custom image folders; `Flowers` downloads Oxford 17 automatically).
4. Run cells top-to-bottom.

## Author

**Nguyen Ngoc Bao Uyen** — Robotics & AI Student, CTD – UEH