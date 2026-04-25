# 🔬 Empirical Study of Adversarial Vulnerability in Neural Networks using FGSM

A full-stack machine learning project that demonstrates and analyzes how neural networks behave under adversarial attacks using the Fast Gradient Sign Method (FGSM).

The project provides an interactive web interface to visualize how small perturbations in input images can significantly affect model predictions on the MNIST dataset.

---

## 📌 Overview

Neural networks perform well on image classification tasks but are vulnerable to carefully crafted adversarial inputs.

This project implements FGSM to study:

- How small perturbations affect model predictions  
- Relationship between epsilon (ε) and model stability  
- Visual difference between clean and adversarial images  

---

## ⚙️ Methodology

A simple neural network trained on MNIST is used as the baseline model.

### Model Architecture

- Fully Connected Neural Network  
- Input: 28×28 grayscale images  
- Hidden Layer: 128 neurons  
- Output Layer: 10 classes  
- Activation: ReLU  
- Output Activation: Log Softmax  

---

## ⚔️ FGSM Attack

Adversarial examples are generated using gradient-based perturbation:

x_adv = x + ε · sign(∇x J(θ, x, y))

Where:

- x → input image  
- ε → perturbation strength  
- J → loss function  
- θ → model parameters  

---

## 🧪 System Workflow

1. User uploads an image  
2. Frontend sends request to backend  
3. FastAPI receives image  
4. PyTorch model predicts label (clean input)  
5. FGSM attack is applied  
6. Adversarial prediction is generated  
7. Results are returned to frontend  

---

## 🖥 Tech Stack

### Frontend
- Next.js
- React

### Backend
- FastAPI
- PyTorch
- NumPy

### Model
- Fully Connected Neural Network (MNIST classifier)

---

## 📊 Observations

- Increasing ε reduces model accuracy  
- Small perturbations are not visually noticeable  
- Predictions can change drastically with minor input changes  
- Shows sensitivity of neural networks to adversarial noise  

---

## 🚀 Features

- Upload MNIST images  
- Apply FGSM adversarial attack  
- Adjustable epsilon (attack strength)  
- Compare clean vs adversarial predictions  
- Visualize adversarial images  

---

## 🧱 Architecture

Frontend (Next.js)  
→ API Request  
→ FastAPI Backend  
→ PyTorch Model  
→ FGSM Attack Module  
→ Response (Predictions + Image)

---

## 📈 Key Learnings

- Adversarial machine learning fundamentals  
- Gradient-based attack implementation (FGSM)  
- Full-stack ML system development  
- API integration with ML models  
- Frontend visualization of ML outputs  

---

## ⚠️ Limitations

- Simple fully connected model (no CNN)  
- Only FGSM attack implemented  
- MNIST dataset only  
- No adversarial defense techniques  

---

## 🔮 Future Improvements

- Add CNN-based architecture  
- Implement PGD / DeepFool attacks  
- Add adversarial training  
- Extend to CIFAR-10 dataset  
- Add robustness evaluation metrics  

---

## 👩‍💻 Author

Areej Fatima  
Frontend Developer | Machine Learning Enthusiast  

---

## 📌 Note

This project is an educational implementation to study adversarial attacks and neural network vulnerabilities.
