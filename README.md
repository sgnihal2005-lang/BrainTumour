# 🧠 Brain Tumor Detection using YOLOv8 Classification

A deep learning-based Brain Tumor Detection system built with **YOLOv8 Classification**, **PyTorch**, and **Streamlit**. The application predicts whether an MRI brain scan contains a tumor and, if a tumor is detected, generates a **Grad-CAM heatmap** to visualize the regions that influenced the model's prediction.

---

## 📌 Features

- Upload Brain MRI images
- Detect the presence of a brain tumor
- Display prediction confidence
- Generate Grad-CAM visualization for positive predictions
- User-friendly Streamlit interface
- Uses a trained YOLOv8 Classification model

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

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Brain-Tumor-Detection.git

cd Brain-Tumor-Detection
```

---

### 2. Create a virtual environment (Optional)

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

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


Example:

```
screenshots/
    home.png
    prediction.png
    gradcam.png
```

Then include them in the README:

```markdown
![Home](screenshots/home.png)

![Prediction](screenshots/prediction.png)

![Grad-CAM](screenshots/gradcam.png)
```

---

## 📋 Requirements

Example `requirements.txt`

```
streamlit
ultralytics
torch
torchvision
numpy
matplotlib
Pillow
```

---

## ⚠️ Notes

- The trained model (`best.pt`) should be placed at:

```
runs/classify/brain_tumor/weights/best.pt
```

- If the weights file is missing, the application will display an error asking you to train the model first.

---

## 🚀 Future Improvements

- Support for multiple tumor classes
- Upload DICOM (.dcm) images
- Confidence graphs
- Explainable AI improvements
- Model comparison (ResNet, EfficientNet, YOLOv8)
- Cloud deployment

---

## 📚 References

- Ultralytics YOLOv8
- PyTorch
- Streamlit
- Grad-CAM Paper

---

## 👨‍💻 Author

Nihal SG

GitHub: https://github.com/nihallllsg24

LinkedIn: https://linkedin.com/in/your-profile

---

## ⭐ If you found this project useful

Please consider giving it a ⭐ on GitHub!
