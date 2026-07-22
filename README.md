# 🛒 Online Retail Recommendation System

A Machine Learning-based **Online Retail Recommendation System** that recommends similar products using **Item-Based Collaborative Filtering** and **Cosine Similarity**. The system analyzes customer purchase history from an online retail dataset and suggests products that are frequently purchased together.

---

## 📖 Project Overview

Recommendation systems are widely used in e-commerce platforms like Amazon, Flipkart, and Myntra to provide personalized shopping experiences. This project builds an item recommendation engine by analyzing historical transaction data.

The recommendation model uses **Cosine Similarity** to calculate the similarity between products and recommends the top similar products for any selected item.

---

## 🎯 Objectives

- Build a product recommendation system.
- Analyze customer purchasing patterns.
- Recommend similar products based on previous purchases.
- Demonstrate the use of Collaborative Filtering in Machine Learning.

---

## ✨ Features

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Customer-Item Matrix Creation
- Item Similarity Calculation
- Cosine Similarity
- Top-N Product Recommendations
- Easy-to-use Recommendation Function

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

---

## 📂 Dataset

The project uses the **Online Retail Dataset**.

### Dataset Columns

- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

Dataset Source:

https://archive.ics.uci.edu/ml/datasets/Online+Retail

---

## 📊 Workflow

1. Import Required Libraries
2. Load Dataset
3. Remove Missing Values
4. Remove Cancelled Orders
5. Remove Duplicate Records
6. Create Customer-Item Matrix
7. Calculate Item Similarity Matrix
8. Generate Product Recommendations
9. Display Top Similar Products

---

## 📁 Project Structure

```
Online-Retail-Recommendation-System/
│
├── Online Retail Recommendation System.ipynb
├── dataset.csv
├── README.md
├── requirements.txt
└── images/
    ├── recommendation_output.png
    └── workflow.png
```

---

## ⚙ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/Online-Retail-Recommendation-System.git
```

### Move into Project Folder

```bash
cd Online-Retail-Recommendation-System
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶ Running the Project

Launch Jupyter Notebook

```bash
jupyter notebook
```

or open the notebook in **Google Colab**.

Run all cells sequentially.

---

## 🧠 Machine Learning Technique

This project uses **Item-Based Collaborative Filtering**.

### Algorithm Used

- Cosine Similarity

The recommendation system calculates similarity between products and recommends products having the highest similarity scores.

---

## 💻 Recommendation Function

```python
def recommend_items(item_name, top_n=5):

    if item_name not in item_similarity_df.columns:
        return "Item not found in dataset."

    similar_items = item_similarity_df[item_name].sort_values(ascending=False)

    return similar_items.iloc[1:top_n+1]
```

---

## 🔍 Example 1

```python
sample_item = "WHITE HANGING HEART T-LIGHT HOLDER"

print(recommend_items(sample_item))
```

### Output

```
GIN + TONIC DIET METAL SIGN
RED HANGING HEART T-LIGHT HOLDER
WASHROOM METAL SIGN
LAUNDRY 15C METAL SIGN
GREEN VINTAGE SPOT BEAKER
```

---

## 🔍 Example 2

```python
sample_item = "HAND WARMER UNION JACK"

print(recommend_items(sample_item))
```

### Output

```
SINGLE WIRE HOOK PINK HEART
TOY TIDY PINK POLKADOT
SINGLE WIRE HOOK IVORY HEART
HAND WARMER RED RETROSPOT
SET OF 3 NOTEBOOKS IN PARCEL
```

---

## 📊 Exploratory Data Analysis

The notebook includes:

- Dataset Information
- Missing Value Analysis
- Duplicate Record Removal
- Product Frequency Analysis
- Customer Purchase Analysis
- Correlation Analysis
- Product Distribution Visualization

---

## 📈 Future Improvements

- User-Based Collaborative Filtering
- Hybrid Recommendation System
- Deep Learning Recommendation Models
- Matrix Factorization
- Product Image Recommendation
- Streamlit Web Application
- Flask API Deployment
- Personalized Recommendations
- Real-Time Recommendation Engine

---

## 🎯 Applications

- Amazon Product Recommendation
- Flipkart Recommendation Engine
- Myntra Product Suggestions
- Retail Analytics
- Customer Personalization
- Online Shopping Platforms

---

## 📦 Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

Install using

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

---

## 📸 Sample Output

```
Top 5 recommendations for "WHITE HANGING HEART T-LIGHT HOLDER"

GIN + TONIC DIET METAL SIGN
RED HANGING HEART T-LIGHT HOLDER
WASHROOM METAL SIGN
LAUNDRY 15C METAL SIGN
GREEN VINTAGE SPOT BEAKER
```

```
Top 5 recommendations for "HAND WARMER UNION JACK"

SINGLE WIRE HOOK PINK HEART
TOY TIDY PINK POLKADOT
SINGLE WIRE HOOK IVORY HEART
HAND WARMER RED RETROSPOT
SET OF 3 NOTEBOOKS IN PARCEL
```

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.

```
git checkout -b feature-name
```

3. Commit your changes.

```
git commit -m "Added new feature"
```

4. Push the branch.

```
git push origin feature-name
```

5. Create a Pull Request.

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Nithin N**

🎓 Computer Science Engineering Student

📧 Email: *your-email@example.com*

🔗 GitHub: https://github.com/nithinn103n-coder

---

## ⭐ Support

If you found this project useful, please ⭐ Star this repository.

It motivates me to build more Machine Learning and Data Science projects.

Happy Coding! 🚀
