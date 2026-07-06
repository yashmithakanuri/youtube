# YouTube Earnings Predictor

A simple machine learning project that predicts a YouTube channel's **estimated monthly earnings** based on channel statistics, using a Linear Regression model built with `scikit-learn`.

## 📌 Overview

This script trains a Linear Regression model on historical YouTube channel data and then predicts monthly earnings for a channel based on user-provided inputs such as subscriber count, total views, and upload activity.

## 🧠 How It Works

1. Loads channel data from `youtube_earnings.csv`
2. Uses the following features to train the model:
   - `Subscribers`
   - `Total_Views`
   - `Videos_Uploaded`
   - `Avg_Views_Per_Video`
3. Trains a `LinearRegression` model to predict `Monthly_Earnings`
4. Splits data into training (80%) and testing (20%) sets
5. Prompts the user to enter their own channel stats
6. Outputs a predicted monthly earnings estimate

## 📂 Project Structure

```
├── youtube_prediction.py   # Main script
├── youtube_earnings.csv    # Dataset (required, not included)
└── README.md
```

## 📊 Dataset

The script expects a CSV file named `youtube_earnings.csv` in the project root with at least the following columns:

| Column | Description |
|---|---|
| `Subscribers` | Total number of channel subscribers |
| `Total_Views` | Total cumulative views on the channel |
| `Videos_Uploaded` | Number of videos uploaded |
| `Avg_Views_Per_Video` | Average views per video |
| `Monthly_Earnings` | Target variable — actual monthly earnings |

> ⚠️ This dataset is not included in the repository. Add your own `youtube_earnings.csv` file with the columns above before running the script.

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- pandas
- scikit-learn

### Installation

```bash
pip install pandas scikit-learn
```

### Usage

```bash
python youtube_prediction.py
```

You'll be prompted to enter:
- Subscribers
- Total Views
- Videos Uploaded
- Average Views Per Video

The script will then output a predicted monthly earnings value.

### Example

```
Enter Channel Details
Subscribers: 50000
Total Views: 2000000
Videos Uploaded: 120
Average Views Per Video: 16000

================================
Predicted Monthly Earnings: $1,245.67
================================
```

## ⚙️ Model

- **Algorithm:** Linear Regression (`sklearn.linear_model.LinearRegression`)
- **Train/Test Split:** 80/20
- **Random State:** 42 (for reproducibility)

## 📈 Future Improvements

- Add model evaluation metrics (R², MAE, RMSE)
- Try more advanced models (Random Forest, Gradient Boosting)
- Add data visualization for feature relationships
- Save and load trained model with `joblib`/`pickle`
- Add input validation for user-entered values

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Feel free to check the [issues page](../../issues) if you want to contribute.
