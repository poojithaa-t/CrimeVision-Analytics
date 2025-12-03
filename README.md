# CrimeVision Analytics — ML-Based Crime Data Intelligence Platform for Indian States

An interactive web-based analytics platform for analyzing crime statistics across Indian states and districts, powered by machine learning and advanced data visualization.

## 🚀 Features

- **Interactive Dashboard**: Real-time crime data visualization using Streamlit and Plotly
- **ML-Powered Predictions**: Random Forest and Gradient Boosting models for crime trend forecasting
- **State Clustering**: K-Means clustering with PCA to identify states with similar crime patterns
- **Temporal Analysis**: Year-over-year crime trend tracking and comparison
- **Custom Analytics**: Flexible data filtering and multi-dimensional analysis
- **Geographic Insights**: State-wise and district-wise crime distribution analysis

## 🛠️ Tech Stack

- **Python** - Core programming language
- **Streamlit** - Web application framework
- **scikit-learn** - Machine learning models (Random Forest, Gradient Boosting, K-Means, PCA)
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Plotly** - Interactive visualizations
- **Seaborn** - Statistical data visualization
- **Matplotlib** - Plotting library

## 📊 Key Capabilities

- Developed an interactive dashboard for crime data analysis and visualization using Streamlit and Plotly
- Implemented ML models (Random Forest, Gradient Boosting) to forecast crime trends with strong predictive accuracy
- Applied K-Means clustering and PCA to uncover state-level crime pattern similarities and actionable insights

## 🚦 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Installation

1. Clone the repository:
```bash
git clone https://github.com/poojithaa-t/crime-analytics.git
cd crime-analytics
```

2. Install required packages:
```bash
pip install streamlit pandas numpy plotly scikit-learn seaborn matplotlib
```

### Running the Application

```bash
streamlit run app.py
```

The application will open in your default browser at `http://localhost:8501`

## 📁 Dataset Requirements

Upload a CSV file with the following columns:
- `STATE/UT` - State or Union Territory name
- `DISTRICT` - District name
- `YEAR` - Year of the record
- Crime type columns (e.g., MURDER, THEFT, etc.)

## 📈 Usage

1. **Upload Data**: Use the sidebar to upload your crime dataset (CSV format)
2. **Explore**: Navigate through different analysis sections:
   - Data Overview
   - Exploratory Analysis
   - Crime Prediction
   - State Clustering
   - Crime Trends
   - Custom Analysis
3. **Interact**: Adjust parameters, select states/crimes, and generate insights
4. **Export**: Download filtered data and analysis results

## 🎯 ML Models

### Prediction Models
- **Random Forest Regressor**: Ensemble learning for robust crime predictions
- **Gradient Boosting Regressor**: Sequential learning for accurate trend forecasting

### Clustering
- **K-Means Clustering**: Groups states with similar crime patterns
- **PCA**: Dimensionality reduction for visualization

## 📊 Visualizations

- Interactive line charts and bar graphs
- Correlation heatmaps
- Geographic distribution maps
- Time series analysis
- Feature importance plots
- Cluster visualization

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Poojitha T**
- GitHub: [@poojithaa-t](https://github.com/poojithaa-t)

## 🙏 Acknowledgments

- Crime data analytics for public safety and policy planning
- Built with modern data science and ML technologies
