# Automated Lesion Detection using Image Processing and Machine Learning

## 📌 Project Overview
This project focuses on **image segmentation and lesion detection** in medical images using **classical image processing** techniques with the flexibility to extend into **machine learning models**.  
The pipeline detects regions of interest (lesions/abnormalities), extracts geometric and intensity-based features, and prepares the dataset for classification tasks.

## 🚀 Features
- Preprocessing of medical images (grayscale conversion, denoising, normalization).
- Region segmentation using **OpenCV** and **scikit-image**.
- Artifact removal using **border clearing**.
- Feature extraction from segmented regions (area, eccentricity, bounding boxes).
- Modular design: output features can be plugged into **ML models (CNN, SVM, etc.)** for classification.

## 🛠️ Tech Stack
- **Languages**: Python (Jupyter Notebook)
- **Libraries**: 
  - [NumPy](https://numpy.org/)  
  - [Pandas](https://pandas.pydata.org/)  
  - [OpenCV](https://opencv.org/)  
  - [scikit-image](https://scikit-image.org/)  
  - [Matplotlib](https://matplotlib.org/)  
  - [Seaborn](https://seaborn.pydata.org/)

## 📂 Project Structure

## 📊 Example Workflow
1. Load medical image dataset.
2. Apply preprocessing (grayscale, denoise, normalization).
3. Perform segmentation and remove border-touching artifacts.
4. Extract region properties (area, major axis, eccentricity, bounding box).
5. Visualize segmented regions with Matplotlib/Seaborn.
6. Prepare dataset for training ML models.

## 📈 Results
- Successfully detected and segmented lesion regions in medical image samples.  
- Extracted features demonstrate potential for **automated classification** with ML pipelines.  
- Provides a foundation for extending into **deep learning (CNN-based models)**.

## 📌 Future Work
- Integrate CNN models (TensorFlow/PyTorch) for end-to-end lesion classification.
- Expand dataset and evaluate model accuracy/precision/recall.
- Deploy as a healthcare analytics tool with real-time inference.

## 👨‍💻 Author
**T. Sreekar Gopal**  
- B.Tech Electrical & Electronics Engineering, MIT Manipal  
- Research Interests: Power Electronics and converters , System Design , Verilog, Embedded Systems, Control Systems, Machine Learning, Image Processing 

---
