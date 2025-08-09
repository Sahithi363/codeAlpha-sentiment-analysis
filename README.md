# 📌 Task 3 – Sentiment Analysis on Amazon Reviews

## 📖 Project Overview
This task focuses on analyzing Amazon customer reviews to determine the **sentiment** behind each review (Positive, Negative, Neutral).  
We use **TextBlob** to calculate sentiment polarity and subjectivity, then compare results with the given star ratings.

---

## 🎯 Objectives
- Read and process the Amazon Reviews dataset.
- Perform text-based **sentiment analysis**.
- Categorize sentiment as:
  - **Positive** → polarity > 0
  - **Neutral** → polarity = 0
  - **Negative** → polarity < 0
- Compare calculated sentiment with the original rating.

---

## 🛠️ Tools & Libraries
- **pandas** → Data manipulation
- **matplotlib / seaborn** → Visualizations
- **textblob** → Sentiment analysis

---

## 📂 Dataset
- **File:** `amazon_reviews.csv` or `Reviews.csv`
- **Key Column Used:** `Text` (full review text)
- **Other Columns:** `Score` (star rating)

---

## 📈 Workflow
1. **Load Dataset**
2. **Clean Data**
   - Remove duplicates
   - Handle missing values
3. **Apply Sentiment Analysis**
   - Calculate **polarity** and **subjectivity**
4. **Classify Sentiment**
   - Positive / Negative / Neutral labels
5. **Visualize Results**
   - Sentiment distribution
   - Comparison between star ratings & sentiment polarity

---

## 📊 Example Visualization
| Sentiment Distribution |
|------------------------|
| ![sentiment_dist](images/sentiment_distribution.png) |

---

## 🚀 How to Run
```bash
pip install pandas matplotlib seaborn textblob
jupyter notebook sentiment_analysis_task3.ipynb
