# 📊 Instagram Influencer Analysis
## Live https://snazzy-gecko-190957.netlify.app/
A Python-based data analytics project that generates a synthetic Instagram influencer dataset, cleans and explores it, and ranks the top influencers per niche using a custom scoring model.

## 📌 Project Overview

This project simulates and analyzes Instagram influencer data across six niches. It walks through the full data analytics pipeline — from synthetic data generation, to cleaning, exploratory data analysis (EDA), visualization, and finally ranking influencers and estimating their expected earnings for brand promotions.

## ⚙️ How It Works

1. **`DATA_SET_CODE.ipynb`** — Generates a synthetic dataset of 500 influencers with realistic ranges for followers, likes, comments, and authenticity, then injects random missing values to simulate real-world messy data. It computes two derived metrics:
   - **Engagement_Rate** = (Avg_Likes + Avg_Comments) / Followers
   - **Influencer_Score** = 0.6 × Engagement_Rate + 0.4 × Authenticity_Score
   - **Promotions_Rate** — a normalized, weighted blend of Influencer_Score, Engagement_Rate, and Followers (via Min-Max scaling)

   Output: `Insta_Influencer_Data_set.csv`

2. **`PROJECT_CODE.ipynb`** — Loads the raw dataset and performs:
   - Missing value handling (drops incomplete rows, reducing 500 → 424 clean records)
   - Statistical summary of key metrics
   - Visualizations: histogram, box plot, scatter plot, and correlation heatmap
   - Ranking of the **top 5 influencers per niche** based on Influencer_Score and Promotions_Rate
   - **Expected_Money** calculation — a scaled earnings estimate derived from Followers, Engagement_Rate, Influencer_Score, and Promotions_Rate

   Output: `Top_Influencers.csv`

## 📁 Dataset Columns

| Column | Description |
|---|---|
| `Influencer_ID` | Unique identifier for the influencer |
| `Niche` | Category (Education, Fitness, Skincare, Technology, Fashion, Health) |
| `Followers` | Total follower count |
| `Avg_Likes` | Average likes per post |
| `Avg_Comments` | Average comments per post |
| `Engagement_Rate` | (Avg_Likes + Avg_Comments) / Followers |
| `Authenticity_Score` | Simulated authenticity rating (0.5–1.0) |
| `Influencer_Score` | Weighted score combining engagement and authenticity |
| `Promotions_Rate` | Normalized score estimating promotional value |
| `Expected_Money` *(Top Influencers only)* | Estimated earnings from a brand promotion |

## 📈 Visualizations

- **Distribution of Followers** — histogram showing follower counts are broadly spread across the 5K–1M range with no strong concentration.
- **Influencer Score by Niche** — box plots comparing scores across niches, highlighting several high-scoring outliers (particularly in Fitness and Health).
- **Engagement Rate vs Followers** — scatter plot (log-scaled) showing engagement rate drops sharply as follower count rises, with a handful of high-engagement micro-influencers standing out.
- **Correlation Heatmap** — reveals a strong positive correlation (0.98) between Engagement_Rate and Influencer_Score, a moderate link (0.66–0.68) between Promotions_Rate and both, and a negative correlation (-0.37 to -0.39) between Followers and Engagement_Rate/Influencer_Score — reinforcing that smaller accounts tend to have proportionally higher engagement.

## 🛠️ Technologies Used

- Python 3.12
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn (MinMaxScaler)
- Jupyter Notebook

## 📂 Project Structure

```
Instagram-Influencer-Analysis/
│
├── data/
│   ├── Insta_Influencer_Data_set.csv     # Raw synthetic dataset (500 records)
│   └── Top_Influencers.csv               # Top 5 per niche, ranked with earnings estimate
│
├── notebooks/
│   ├── DATA_SET_CODE.ipynb               # Dataset generation
│   └── PROJECT_CODE.ipynb                # Cleaning, EDA, ranking
│
├── images/
│   ├── Histogram.png
│   ├── boxplot.png
│   ├── Scatter_Plot.png
│   └── heatmap.png
│
├── docs/
└── README.md
```

## ▶️ How to Run

1. Clone the repository and install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
2. Run `notebooks/DATA_SET_CODE.ipynb` first to generate the raw dataset.
3. Run `notebooks/PROJECT_CODE.ipynb` to clean the data, generate visualizations, and produce the final `Top_Influencers.csv`.

## 🚀 Results

- Cleaned dataset (500 → 424 records after removing missing values)
- Four key visualizations: distribution, box plot, scatter plot, and correlation heatmap
- Top 5 influencers ranked per niche (30 total across 6 niches)
- Expected earnings estimated for each top influencer

## 🔮 Future Improvements

- Add sentiment analysis on captions/comments as an additional scoring factor
- Replace synthetic data with real Instagram API data
- Build an interactive dashboard (e.g. with Streamlit or Power BI)
- Add train/test-based predictive modeling for earnings estimation

## 👤 Author

**Yaswanth Ram**
B.Tech Information Technology
