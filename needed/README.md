# Web3 Trading DS Assignment — ds_Akash

Open `notebook_1.ipynb` in **Google Colab** and run all cells.

Colab Notebook link: https://colab.research.google.com/drive/1T5U74NrQdI7WRiQFrk64rEelY575idQX?usp=drive_link

- Download datasets from Google Drive

## Dataset Links (as per instructions)

- Historical Trader Data: <https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing>
- Fear & Greed Index: <https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing>


- Clean & engineer features


- Analyze trader behavior vs market sentiment


- Generate charts in `outputs/`


- Export processed CSVs in `csv_files/`


- Produce `ds_report.pdf`

## Structure
```
DS_AKASH_SINGH/
│
├── ds_Akash_Singh/
│ ├── Notebook1.ipynb
│ │
│ ├── needed/
│ │ ├── csv_files/
│ │ │ ├── Final_Analytical_Dataset/
│ │ │ │ └── Final.csv
│ │ │ │
│ │ │ ├── Original_Dataset/
│ │ │ │ ├── fear_greed_index.csv
│ │ │ │ └── historical_data.csv
│ │ │ │
│ │ │ └── Preprocessed_dataset/
│ │ │ ├── fear_greed_preprocessed.csv
│ │ │ ├── merged_dataset.csv
│ │ │ └── trader_history_preprocessed.csv
│ │ │
│ │ └── outputs/
│ │ ├── Analysis_outputs/
│ │ │ ├── correlation_heatmap.png
│ │ │ ├── correlation_matrix.csv
│ │ │ ├── fear_greed_vs_pnl.png
│ │ │ ├── volume_vs_sentiment.png
│ │ │ └── winrate_vs_sentiment.png
│ │ │
│ │ └── Model_outputs/
│ │ ├── Logistic Regression_classification_report.txt
│ │ ├── Logistic Regression_confusion_matrix.png
│ │ ├── Logistic Regression_summary.csv
│ │ ├── Random Forest_classification_report.txt
│ │ ├── Random Forest_confusion_matrix.png
│ │ ├── Random Forest_summary.csv
│ │ ├── regression_actual_vs_predicted.png
│ │ ├── regression_predictions.csv
│ │ ├── XGBoost_classification_report.txt
│ │ ├── XGBoost_confusion_matrix.png
│ │ └── XGBoost_summary.csv
│ │
│ ├── README.md
│ └── Report.pdf
```

