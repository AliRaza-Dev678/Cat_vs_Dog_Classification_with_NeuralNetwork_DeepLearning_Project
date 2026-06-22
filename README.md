# 🐱🐶 Cat vs Dog Classification — Deep Learning with Neural Networks

A deep learning project that classifies images as **cats or dogs** using a Convolutional Neural Network (CNN) built from scratch with TensorFlow/Keras. Trained on the classic Kaggle Dogs vs. Cats dataset.

---

## 🧠 Model Architecture

```
Input Image (resized)
        │
        ▼
Conv2D + ReLU + MaxPooling    ← Feature extraction
        │
        ▼
Conv2D + ReLU + MaxPooling    ← Deeper feature extraction
        │
        ▼
Flatten
        │
        ▼
Dense (fully connected) + ReLU
        │
        ▼
Dropout                        ← Regularization
        │
        ▼
Dense (1 unit) + Sigmoid       ← Binary classification output
```

---

## 📁 Project Structure

```
Cat_vs_Dog_Classification/
│
├── Cat_vs_Dog_Classification_with_NeuralNetwork_DeepLearning_Project.ipynb
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AliRaza-Dev678/Cat_vs_Dog_Classification_with_NeuralNetwork_DeepLearning_Project.git
cd Cat_vs_Dog_Classification_with_NeuralNetwork_DeepLearning_Project
```

### 2. Install dependencies

```bash
pip install tensorflow numpy matplotlib scikit-learn opencv-python
```

### 3. Download the dataset

Get the dataset from Kaggle: [Dogs vs. Cats](https://www.kaggle.com/c/dogs-vs-cats/data)

Place images in a `dataset/` folder structured as:
```
dataset/
├── train/
│   ├── cats/
│   └── dogs/
└── test/
    ├── cats/
    └── dogs/
```

### 4. Run the notebook

Open and run the notebook end-to-end:
```bash
jupyter notebook Cat_vs_Dog_Classification_with_NeuralNetwork_DeepLearning_Project.ipynb
```

---

## 🧰 Tech Stack

| Component | Tool |
|---|---|
| Language | Python |
| Deep Learning Framework | TensorFlow / Keras |
| Data Handling | NumPy, OpenCV |
| Visualization | Matplotlib |
| Evaluation | Scikit-learn |
| Environment | Jupyter Notebook |

---

## 📊 Features

- **CNN from scratch** — no pretrained models, full understanding of layer-by-layer architecture
- **Image preprocessing** — resizing, normalization, and augmentation
- **Training & validation curves** — accuracy and loss plotted per epoch
- **Binary classification** — sigmoid output for cat (0) vs dog (1)
- **Model evaluation** — accuracy, confusion matrix, and classification report

---

## 📈 Results

| Metric | Value |
|---|---|
| Training Accuracy | ~XX% |
| Validation Accuracy | ~XX% |
| Loss Function | Binary Crossentropy |
| Optimizer | Adam |

> Update the table above with your actual results after training.

---

## 📋 Requirements

```
tensorflow
numpy
matplotlib
scikit-learn
opencv-python
jupyter
```

---

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

- [Kaggle Dogs vs. Cats Dataset](https://www.kaggle.com/c/dogs-vs-cats)
- [TensorFlow Documentation](https://www.tensorflow.org/api_docs)
