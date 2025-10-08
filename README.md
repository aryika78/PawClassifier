# 🐾 PawClassifier

![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=keras&logoColor=white)
![Python](https://img.shields.io/badge/Python-%233776AB.svg?style=for-the-badge&logo=python&logoColor=white)
![CNN](https://img.shields.io/badge/CNN-%23008080.svg?style=for-the-badge)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-%2302569B.svg?style=for-the-badge)

---

### 🧠 Project Overview
**PawClassifier** is a Convolutional Neural Network (CNN) model built using **TensorFlow** and **Keras** to classify images of **cats and dogs**.  
It includes **data preprocessing, augmentation, normalization**, and **tuned hyperparameters** for optimal model performance.

---

### ⚙️ Tech Stack
- **Languages:** Python  
- **Libraries/Frameworks:** TensorFlow, Keras, NumPy, Matplotlib  
- **Model Layers:** Conv2D, MaxPooling2D, Dense, Dropout  
- **Activation Functions:** ReLU, Softmax  

---

### 🚀 Features
- Image preprocessing and normalization  
- Data augmentation for improved generalization  
- CNN architecture using Conv2D and MaxPooling layers  
- Model performance visualization (accuracy & loss curves)  
- High accuracy on validation data  

---

### 💻 How to Run Locally

#### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/PawClassifier.git
cd PawClassifier
2. Create and activate a virtual environment
bash
Copy code
python -m venv venv
venv\Scripts\activate  # for Windows
# or
source venv/bin/activate  # for macOS/Linux
3. Install dependencies
bash
Copy code
pip install tensorflow keras numpy matplotlib
4. Run the model
bash
Copy code
python main.py