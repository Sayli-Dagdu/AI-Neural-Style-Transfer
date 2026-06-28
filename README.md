# 🎨 AI Neural Style Transfer Web Application

An AI-powered **Neural Style Transfer (NST)** web application built using **PyTorch**, **Flask**, and **Adaptive Instance Normalization (AdaIN)**. This project allows users to combine the content of one image with the artistic style of another to generate visually appealing stylized images.

---

## 📌 Project Overview

Neural Style Transfer is a deep learning technique that recreates a content image in the style of another image. This project implements the **AdaIN (Adaptive Instance Normalization)** algorithm for fast and high-quality style transfer.

The application provides an easy-to-use web interface where users can upload:
- A **Content Image**
- A **Style Image**

and generate a stylized output instantly.

---

## ✨ Features

- 🎨 Neural Style Transfer using AdaIN
- 🧠 Deep Learning model built with PyTorch
- 🌐 User-friendly Flask web interface
- 📤 Upload content and style images
- 🖼️ Generate artistic images
- 💾 Download generated results
- ⚡ Fast inference using a trained decoder model

---

## 🛠️ Tech Stack

- Python
- PyTorch
- Flask
- Torchvision
- Pillow (PIL)
- HTML
- CSS
- JavaScript

---

## 📂 Project Structure

```
AI-Neural-Style-Transfer/
│
├── NST_CODE/
│   ├── app.py
│   ├── train.py
│   ├── utils/
│   ├── templates/
│   ├── static/
│   ├── content_data/
│   ├── style_data/
│   ├── experiment/
│   └── vgg_normalised.pth
│
├── Demo_IO_Images/
│
├── code.ipynb
├── requirements.txt
└── README.md
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Sayli-Dagdu/AI-Neural-Style-Transfer.git
```

### 2. Navigate to the Project

```bash
cd AI-Neural-Style-Transfer
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
cd NST_CODE
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5001
```

---

## 🧠 Model Training

To train the Neural Style Transfer model:

```bash
python train.py --experiment experiment3
```

Training checkpoints will be saved inside:

```
experiment/
```

---

## 📷 Application Workflow

1. Upload a Content Image
2. Upload a Style Image
3. Click **Transfer Style**
4. View the Stylized Image
5. Download the Result

---

## 📸 Screenshots

### Home Page

> *(Add a screenshot here)*

### Generated Output

> *(Add a screenshot here)*

---

## 📈 Future Improvements

- Multiple style blending
- High-resolution image generation
- GPU optimization
- Drag-and-drop image upload
- Docker support
- Cloud deployment

---

## 👩‍💻 Author

**Sayli Dagdu**

- GitHub: https://github.com/Sayli-Dagdu
- LinkedIn: *(Add your LinkedIn profile link here)*

---

## ⭐ If you like this project

Please consider giving it a **Star ⭐** on GitHub!

---

## 📄 License

This project is developed for educational and portfolio purposes.
