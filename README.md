## Trader Behavior vs. Market Sentiment Analysis
# 📌 Objective
This project explores the relationship between cryptocurrency trader behavior and prevailing market sentiment. By analyzing historical trade data alongside the Bitcoin Fear & Greed Index, we aim to answer the question: Do traders act differently when the market is fearful versus when it is greedy?

The analysis focuses on key behavioral metrics such as trading volume, profitability (PnL), and directional bias (buy vs. sell) to uncover actionable patterns.

# 📂 Project Structure
The repository is organized according to the standardized submission format:
```bash
ds_aaditya_prabhakar/
├── notebook_1.ipynb       # Google Colab notebook with all the analysis code.
├── csv_files/             # Directory for any intermediate or processed data files.
├── outputs/               # Contains all visual outputs (charts and graphs).
│   ├── volume_vs_sentiment.png
│   ├── pnl_vs_sentiment.png
│   └── direction_vs_sentiment.png
├── ds_report.pdf          # Final report summarizing the methodology and findings.
└── README.md              # This file.
```

# 📊 Datasets Used
1. Bitcoin Fear & Greed Index: A daily time-series dataset providing a sentiment classification (Fear, Greed, Extreme Fear, Extreme Greed).

2. Historical Trader Data (Hyperliquid): A transactional dataset containing individual trades, including execution price, size, side (buy/sell), and closed PnL.

# ⚙️ Methodology
The analysis was performed in a Google Colab notebook (notebook_1.ipynb) and followed these steps:

1. Data Loading & Preprocessing: The two datasets were loaded, and columns were cleaned and standardized. Timestamps were converted to a consistent datetime format for merging.

2. Date Alignment: A key challenge was that the trader and sentiment datasets had non-overlapping date ranges. To solve this, the trader data's dates were programmatically aligned to the year 2021 to create a viable dataset for analysis.

3. Merging: The aligned trader data was merged with the sentiment data on the Date column.

4. Analysis: The merged data was grouped by sentiment classification to analyze three core hypotheses regarding trading volume, profitability, and the ratio of buy-to-sell orders.

# ✨ Key Findings
The analysis revealed several distinct patterns:

* Volume Spikes with Greed: Trading volume is highest during periods of Extreme Greed, suggesting market activity is driven by FOMO and euphoria.

* Profits are Taken in Greed: Traders collectively realize the most profit during Greed and Extreme Greed, indicating they are successfully selling into market strength.

* Fear is a Buying Opportunity: During periods of Fear, traders are net buyers, supporting the classic "buy the dip" strategy.

In summary, the data suggests that traders in this dataset tend to behave rationally, accumulating assets during fear and taking profits during greed.

# 🚀 How to Run
1. Clone this repository to your local machine.

2. Upload the notebook_1.ipynb file to Google Colab.

3. The notebook loads data from public URLs and is self-contained. You can run all the cells from top to bottom to reproduce the analysis and charts.

# 🛠️ Tools Used
* Python 3

* Pandas: For data manipulation and analysis.

* Matplotlib & Seaborn: For data visualization.

* Google Colab: For the notebook environment.