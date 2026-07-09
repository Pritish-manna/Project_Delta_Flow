# Project Delta-Flow: Intelligent Supply Chain Demand Forecasting and Delivery Risk Prediction

This project analyzes supply chain data using **Python (Pandas, NumPy, Matplotlib, and Scikit-learn)** to clean, preprocess, engineer features, perform exploratory data analysis (EDA), and build machine learning models for demand forecasting and shipment delay risk prediction.

The project follows the requirements specified in **Project.pdf** and **project_execution_guidelines.pdf**.

---

## Folder Structure

```
Project Delta-Flow/
│
├── Project.pdf                                  # Project requirement document
├── project_execution_guidelines.pdf             # Project execution guidelines
├── supply_chain_data_10000_rows.csv             # Original raw dataset
├── feature_engineered_data.csv                  # Processed dataset after feature engineering
├── Project_Delta-Flow.ipynb                     # Main Jupyter Notebook
├── README.md                                    # Project documentation
│
└── Charts_from_Project_Delta_Flow/              # Generated visualization images(11 images)
    
```

---

## Project Objectives

- Clean and preprocess the raw supply chain dataset.
- Perform feature engineering to improve predictive performance.
- Analyze supply chain patterns using data visualization.
- Forecast product demand using Machine Learning.
- Predict shipment delay risks.
- Generate business insights for inventory and logistics optimization.

---

## How to Run

1. Open **Project_Delta-Flow.ipynb** in Jupyter Notebook, JupyterLab, or Visual Studio Code.
2. Ensure the following files are present in the same project folder:
   - `supply_chain_data_10000_rows.csv`
   - `Project_Delta-Flow.ipynb`
3. Install the required Python libraries.
4. Run all notebook cells from top to bottom (**Kernel → Restart & Run All**).
5. The notebook will automatically:
   - Clean the dataset
   - Perform feature engineering
   - Generate visualizations
   - Train the machine learning models
   - Save the processed dataset as `feature_engineered_data.csv`

---

## Technologies Used

- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code
- Git & GitHub

---

## Dataset

**Input Dataset**

- `supply_chain_data_10000_rows.csv`

**Generated Dataset**

- `feature_engineered_data.csv`

The dataset contains approximately **10,000 supply chain records** with product, inventory, logistics, weather, transportation, and delivery information.

---

## Machine Learning Tasks

### Demand Forecasting

- Predict future product demand (`Units_Sold`) using regression techniques.

### Delay Risk Prediction

- Predict whether a shipment will be delayed (`Shipping_Delay_Days > 2`) using classification techniques.

---

## Data Visualization

The notebook generates multiple charts, including:

- Product Category Distribution
- Regional Sales Analysis
- Inventory Level Distribution
- Shipping Delay Analysis
- Weather Condition Analysis
- Fuel Price Distribution
- Correlation Analysis
- Transportation Mode Comparison
- Demand Distribution
- Risk Analysis
- Other business insights

---

## Output

Running the notebook generates:

- `feature_engineered_data.csv`
- Multiple visualization charts
- Machine learning models
- Business insights for supply chain optimization

---

## Future Improvements

- Integrate OpenWeatherMap API for live weather data.
- Connect NewsAPI for logistics and fuel price news.
- Develop a Streamlit dashboard.
- Deploy the project to the cloud.
- Improve prediction accuracy using advanced machine learning models.

