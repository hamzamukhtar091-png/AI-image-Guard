# 🛡️ AI Image Guard – AI-Generated Image Detector

## 📌 Project Overview

AI Image Guard is an AI-powered image detection system designed to identify whether an image is **AI-Generated or Real** using Deep Learning.

The project uses a Convolutional Neural Network (CNN) based on the ResNet18 architecture to analyze image patterns and classify images into two categories.

The goal is to help users identify potentially AI-generated images and improve awareness of synthetic media.

## 🚀 Key Features

- **AI Image Detection:** Classifies images as AI-Generated or Real.
- **Deep Learning:** Uses a pretrained ResNet18 architecture.
- **Image Upload:** Allows users to upload images for analysis.
- **Detection History:** Keeps a record of previous predictions.
- **Image Editing Lab:** Provides image editing functionality.
- **Interactive Dashboard:** User-friendly Streamlit interface.
- **Prediction Results:** Displays classification results.

## 🧠 Technologies Used

- Python
- PyTorch
- ResNet18
- Deep Learning
- OpenCV
- Streamlit
- NumPy
- Pillow
- Matplotlib

## 📂 Project Structure

```text
AI-Image-Guard/
│
├── app.py
├── train.py
├── fake_image_detector.pth
├── detection_history.json
├── requirements.txt
├── README.md
│
├── AiArtData/
├── RealArt/
│
└── assets/
```

*Note: Adjust the structure according to your actual project files.*

## ⚙️ How It Works

1. User uploads an image.
2. The image is resized and preprocessed.
3. The trained ResNet18 model analyzes the image.
4. The model predicts whether the image is AI-generated or real.
5. The result is displayed through the Streamlit interface.

## 💻 Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

Navigate to the project directory:

```bash
cd AI-Image-Guard
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

## ⚠️ Limitations

- Detection accuracy may decrease on images from unseen datasets.
- Different AI image generators may produce patterns that the model has not learned.
- Image compression, resizing, and editing can affect predictions.
- The model's predictions are not guaranteed to be correct.
- Performance depends on training dataset diversity and quality.

## 🔮 Future Improvements

- Train on larger and more diverse datasets.
- Include images from multiple AI image generators.
- Improve generalization to unseen images.
- Experiment with advanced architectures such as EfficientNet and Vision Transformers.
- Add explainable AI techniques to visualize important image regions.
- Evaluate performance on independent external datasets.

## 👨‍💻 Developer

**Hamza Mukhtar**

AI & Deep Learning Student

Project: AI Image Guard

## 📜 Disclaimer

AI Image Guard is an educational deep learning project. Its predictions should not be considered definitive proof that an image is real or AI-generated.
