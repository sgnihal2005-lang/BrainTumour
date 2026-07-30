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

## 📂 Project Structure

```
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
## ▶️ Running the Application

Start the Streamlit app using:

```bash
streamlit run app.py
```

The application will open in your browser at

```
http://localhost:8501
```

---

## 📖 How It Works

1. Upload a Brain MRI image.
2. The image is resized to **224 × 224**.
3. The trained YOLOv8 Classification model predicts:

- **YES** → Brain Tumor Detected
- **NO** → Brain Tumor Not Detected

4. Prediction confidence is displayed.
5. If the prediction is **YES**, a **Grad-CAM heatmap** highlights the important regions used by the model.

---

## 🧠 Model

Architecture:

- YOLOv8 Classification

Input Size:

- 224 × 224

Output Classes:

| Class | Meaning |
|--------|---------|
| YES | Brain Tumor Detected |
| NO | Brain Tumor Not Detected |

---

## 📊 Sample Output

### Prediction

```
YES — Brain Tumor detected with 98.54% confidence
```

or

```
NO — Brain Tumor not detected with 99.12% confidence
```

### Grad-CAM

When a tumor is detected, the application displays a Grad-CAM heatmap highlighting the regions that contributed most to the prediction.

---
