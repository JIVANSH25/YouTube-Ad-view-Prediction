# 📊 YouTube Ad View Prediction

## 🔍 Project Overview
Predicting YouTube ad views is crucial for advertisers aiming to optimize their campaigns.  
This project uses machine learning techniques to forecast ad view counts based on video metrics, helping improve ad targeting and resource allocation.

## 🎯 Objective
Build a machine learning model to predict YouTube ad views using features such as:

- Video views
- Likes
- Comments
- Dislikes
- Video duration
- Publish date
- Category

## 🧠 Approach
We use regression models to estimate ad view counts. Key steps include:

1. **Data Preprocessing** – Cleaning and preparing the dataset.  
2. **Feature Engineering** – Selecting important features to improve model accuracy.  
3. **Model Training** – Training regression algorithms like Decision Tree and Neural Networks.  
4. **Evaluation** – Measuring performance using metrics like RMSE and R² score.

## 📁 Repository Structure
```bash
YouTube-Ad-view-Prediction/
│
├── data/
│ ├── train.csv
│ ├── test.csv
│ └── predictions.csv
│
├── models/
│ ├── decisiontree_youtubeadview.pkl
│ └── ann_youtubeadview.h5
│
├── notebooks/
│ └── Youtube_Adview_Prediction.ipynb
│
└── README.md
```


## ⚙️ Technologies Used
- Python  
- scikit-learn  
- TensorFlow/Keras  
- pandas & NumPy  
- Matplotlib & Seaborn  

## 🚀 Getting Started
1. Clone the repository:
```bash
git clone https://github.com/JIVANSH25/YouTube-Ad-view-Prediction.git
cd YouTube-Ad-view-Prediction
```
2.Install dependencies:
```bash
pip install -r requirements.txt
```
3.Run the Jupyter notebook:
```bash
jupyter notebook notebooks/Youtube_Adview_Prediction.ipynb
```

## 📈 Results

The trained models show strong performance in predicting ad views:

Decision Tree Regression – [Insert RMSE / R² score]

Artificial Neural Network – [Insert RMSE / R² score]
