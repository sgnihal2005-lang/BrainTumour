# 🧠 Brain Tumor Detection with YOLOv8 (Classification)

A Streamlit web app that uses **YOLOv8 classification** (Ultralytics) to detect the presence of a brain tumor from MRI images, with a **Grad-CAM heatmap** to visually highlight the region the model focused on when it predicts a tumor.

---

## 📸 Demo

### Input → Output

| Input MRI (No Tumor) | Output Prediction |
|---|---|
| ![input no tumor](assets/sample_input_no.jpg) | ![output no tumor](assets/output_screenshot_no.png) |

| Input MRI (Tumor) | Output Prediction with Grad-CAM |
|---|---|
| ![input tumor](assets/sample_input_yes.jpg) | ![output tumor gradcam](assets/output_screenshot_yes_gradcam.png) |

> When the model predicts **YES**, a Grad-CAM heatmap is overlaid on the image to highlight the region that influenced the tumor prediction. When it predicts **NO**, only the confidence score is shown.

---

## 🧩 Why YOLOv8 Classification (not a custom CNN)

This project uses Ultralytics' YOLOv8 classification head (`yolov8n-cls.pt`) instead of building a CNN from scratch. It repurposes the YOLO backbone with a built-in classifier for two classes — `no` and `yes` — giving the benefits of YOLO's training/inference pipeline without a separate CNN implementation.

---

## ⚙️ Methodology

1. **Data preparation**
   - Input folder: `brain_tumor_dataset/` with `no/` and `yes/` subfolders.
   - `src/split_dataset.py` creates a train/val/test split in `datasets/brain-tumor/`, preserving the class folders.
2. **Training**
   - `src/train_yolov8.py` trains a YOLOv8 classification model (`yolov8n-cls.pt` backbone) on the split dataset.
   - Key parameter: `imgsz=224` (batch size and epochs are configurable).
   - Trained weights are saved to `runs/classify/brain_tumor/weights/best.pt`.
3. **Inference app**
   - `app.py` loads the trained classification weights and predicts class probabilities for an uploaded MRI image.
   - The UI shows a single color-coded result: **YES** (red) or **NO** (green), with the confidence percentage.
   - If the prediction is **YES**, a Grad-CAM heatmap is generated and displayed to highlight the influential region.

---

## 📁 Project Structure
Brain-Tumor-Detection/
│
├── app.py                         # Streamlit application
├── requirements.txt               # Python dependencies
├── README.md
│
├── runs/
│   └── classify/
│       └── brain_tumor/
│           └── weights/
│               └── best.pt        # Trained YOLOv8 model
│
├── dataset/
│   ├── train/
│   ├── val/
│   └── test/
│
└── images/
    ├── sample1.jpg
    └── sample2.jpg
```

---

## 🛠 Technologies Used

- Python
- PyTorch
- Ultralytics YOLOv8
- Streamlit
- NumPy
- Pillow (PIL)
- Matplotlib

---
---

## 🚀 Setup

```bash
git clone <your-repo-url>
cd Brain-Tumor-Yolo

python3 -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

pip install --upgrade pip
pip install -r requirements.txt
```

---

## 🗂️ Prepare the Dataset

Expected input structure: `brain_tumor_dataset/` containing `yes/` and `no/` folders of MRI images.

Split into train/val/test:

```bash
python src/split_dataset.py --input_dir brain_tumor_dataset --output_dir datasets/brain-tumor --train 0.7 --val 0.15
```

---

## 🏋️ Train the Model

```bash
python src/train_yolov8.py --data datasets/brain-tumor --epochs 20 --imgsz 224 --batch 16 --model yolov8n-cls.pt
```

Best weights will be saved at:
runs/classify/brain_tumor/weights/best.pt
---

## ▶️ Run the App

```bash
streamlit run app.py
```

Upload a brain MRI image and the app will display:
- **YES** (red) — tumor detected, with confidence % and a Grad-CAM heatmap overlay
- **NO** (green) — no tumor detected, with confidence %

---

## 🧮 How Confidence Is Computed

- The model outputs class probabilities for `no` and `yes`.
- The app shows a single result line:
  - If `P(yes) ≥ P(no)` → **YES** is shown with `P(yes)`.
  - Otherwise → **NO** is shown with `P(no)`.
- Colors: **YES** in red (alert), **NO** in green (safe).

---

## 🔍 Grad-CAM Explainability

For any image predicted as **YES**, the app computes Grad-CAM using the last `Conv2D` layer of the YOLOv8 backbone:
1. Forward pass to capture activations at the last convolutional layer.
2. Backward pass on the target class logit to capture gradients.
3. Weights = global-average-pooled gradients; saliency = weighted sum of activations (ReLU-clipped).
4. Saliency map is normalized, colorized with a `jet` colormap, resized to the original image, and blended (40% opacity) over the input image.

This gives a visual explanation of *where* the model "looked" to decide there's a tumor.

---

## 📄 Files of Interest

| File | Purpose |
|---|---|
| `src/split_dataset.py` | Splits raw dataset into the YOLOv8 classification layout |
| `src/train_yolov8.py` | Trains the YOLOv8 classification model |
| `app.py` | Streamlit inference UI, prediction logic, and Grad-CAM generation |
| `runs/classify/brain_tumor/weights/best.pt` | Trained model weights used by the app |

---

## 💡 Tips

- If you re-run the split, delete `datasets/brain-tumor/` first to avoid mixing old files.
- For higher accuracy, increase `--epochs` or try a larger backbone (`yolov8s-cls.pt`, `yolov8m-cls.pt`).
- Keep the `yes`/`no` splits balanced for reliable evaluation.

---

## ⚠️ Disclaimer

This project is for educational/research purposes only and is **not** a certified medical diagnostic tool. Always consult a qualified medical professional for actual diagnosis
sample_input_no.jpg
sample_input_yes.jpg
output_screenshot_no.png
output_screenshot_yes_gradcam.png
