# Time-Series Imputation Project

This documentation provides a comprehensive overview of the Time-Series Imputation project, covering its purpose, installation, usage, architecture, configuration, evaluation, and how to extend it.

## 1. Project Overview

The Time-Series Imputation project is a system designed to address missing values in time-series data. It employs a strategic approach to select the most appropriate imputation model based on the characteristics of the dataset. The core functionality revolves around a matrix-based lookup system combined with a decision tree to determine the best-suited method for different time-series types. The system evaluates the performance of the selected model against a ground truth derived from a held-out portion of the data. It also provides an API interface with an option to override the automatically selected model.

The key objectives of the project include:
* Building a system for imputing missing values in time-series data.
* Selecting appropriate models based on dataset characteristics.
* Using a matrix-based lookup approach.
* Evaluating performance against ground truth (last 10-20% of data).
* Providing an API interface for ease of use with model selection override.

The project considers that different data types have characteristics requiring different models, small datasets may not work well with complex models like LSTM or transformers, performance metrics should be model-specific, and preprocessing should be purely based on the dataset. The system aims to handle all types of datasets.

## 2. Installation & Setup

To set up and run the Time-Series Imputation project, follow these steps:

**Prerequisites:**

* Python 3.7 or higher
* Node.js and npm (for the frontend)
* The required Python libraries are listed in `requirements.txt`.

**Environment Setup and Installation:**

1.  Navigate to the project's root directory in your terminal.
2.  (Optional but recommended) Create a virtual environment for Python:
    ```bash
    python -m venv venv
    ```
3.  Activate the virtual environment:
    * On macOS and Linux:
        ```bash
        source venv/bin/activate
        ```
    * On Windows:
        ```bash
        .\venv\Scripts\activate
        ```
4.  Install the required Python libraries:
    ```bash
    pip install -r requirements.txt
    ```
5.  Navigate to the `frontend` directory:
    ```bash
    cd frontend
    ```
6.  Install the frontend dependencies:
    ```bash
    npm install
    ```
7.  Navigate back to the project's root directory:
    ```bash
    cd ..
    ```

**Running the Application:**

The project includes both a backend API built with FastAPI and a frontend.

1.  Navigate to the project's root directory.
2.  Run the `start.sh` script:
    ```bash
    ./start.sh
    ```
    This script will start the FastAPI backend and the Node.js frontend server.
3.  Access the frontend application in your web browser at `http://localhost:3000`.
4.  The backend API will be running at `http://localhost:8000`.

## 3. Usage Examples

The project is primarily used through its web interface (frontend) or by interacting directly with its FastAPI endpoints (backend). Although the backend endpoints are exposed & can be used, but it may be hard to use, as certain checks are setup in the pipeline & the backend only allows processing files through

### Using the Web Interface

1.  Open `http://localhost:3000` in your browser.
2.  Use the upload feature to select and submit a CSV or Excel file containing your time-series data.
3.  The application will display information extracted during preprocessing, including features and visualizations of the original data with missing values.
4.  Review the system's recommended imputation model, or choose a different one from the available options.
5.  Select the target time-series column ('Y' column) and any relevant date/time column ('X' column).
6.  If prompted, provide any required model parameters (e.g., ARIMA order).
7.  Click "Impute" to trigger the imputation process using the chosen model.
8.  Once completed, the frontend will display visualizations of the imputed data alongside the original data and show evaluation metrics (RMSE, MAE).
9.  You can download the imputed dataset as a new CSV file.

### Interacting with the API (using `curl` as an example)

Replace `"your_dataset_id"`, `"your_column_name"`, `"your_model_name"`, and `{}` with appropriate values.

* **Upload Dataset:**
    ```bash
    curl -X POST -H "Content-Type: multipart/form-data" -F "file=@/path/to/your/dataset.csv" http://localhost:8000/upload_dataset
    ```
    *Expected Output:* A JSON response containing a unique `dataset_id`.

* **Preprocess Dataset:**
    ```bash
    curl -X POST -H "Content-Type: application/json" -d '{"dataset_id": "your_dataset_id"}' http://localhost:8000/preprocess
    ```
    *Expected Output:* A JSON response containing extracted features of the dataset.

* **Select Model:**
    ```bash
    curl -X POST -H "Content-Type: application/json" -d '{"dataset_id": "your_dataset_id"}' http://localhost:8000/select_model
    ```
    To override the model:
    ```bash
    curl -X POST -H "Content-Type: application/json" -d '{"dataset_id": "your_dataset_id", "override_model": "arima_imputation"}' http://localhost:8000/select_model
    ```
    *Expected Output:* A JSON response indicating the selected or recommended model.

* **Impute Dataset:**
    ```bash
    curl -X POST -H "Content-Type: application/json" -d '{"dataset_id": "your_dataset_id", "selected_model": "your_model_name", "selected_y_column": "your_column_name", "model_params": {}}' http://localhost:8000/impute
    ```
    *Expected Output:* A JSON response containing evaluation metrics (RMSE, MAE) and confirmation of imputation.

* **Get Imputed Dataset Data for Visualization:**
    ```bash
    curl -X POST -H "Content-Type: application/json" -d '{"dataset_id": "your_dataset_id", "selected_model": "your_model_name", "selected_y_column": "your_column_name", "model_params": {}}' http://localhost:8000/imputed_dataset
    ```
    *Expected Output:* A JSON response with data points for the original and imputed time series for plotting.

* **Download Imputed Dataset:**
    ```bash
    curl -X GET http://localhost:8000/download_imputed_dataset/your_dataset_id
    ```
    *Expected Output:* A CSV file containing the original data with imputed values.

## 4. Architecture & Module Breakdown

The project follows a modular structure, separating concerns into different files and directories.
```txt
imputation_app/
├── main.py                                  # FastAPI API entry point and request handling
├── preprocessing.py                         # Data loading, cleaning, and feature extraction
├── models/                                  # Container for various imputation model implementations
│   ├── init.py                            # Registers available models
│   ├── linear_interpolation.py            # Linear Interpolation model
│   ├── exponential_smoothing.py           # Exponential Smoothing model
│   ├── arima_imputation.py                # ARIMA/SARIMA based imputation
│   ├── knn_imputation.py                  # K-Nearest Neighbors imputation
│   ├── gradient_boosting_imputation.py    # Gradient Boosting (XGBoost) imputation
│   ├── lstm_imputation.py                 # LSTM/GRU based imputation
├── selection.py                             # Model selection logic (rule-based and decision tree)
├── evaluation.py                            # Data splitting and evaluation metric computation
├── requirements.txt                         # List of project dependencies
├── README.md                                # Project explanation and installation instructions
├── start.sh                                 # Script to start backend and frontend
├── model_performance_records.json           # Stores historical model performance data
├── imputation.log                           # Log file for imputation process
├── backend.log                              # Log file for backend server
└── frontend/                                # Frontend application files (Node.js, HTML, CSS, JS)
├── server.js                            # Node.js server to serve static frontend files
├── index.html                           # Main HTML file
├── styles.css                           # CSS for styling
├── config.js                            # Frontend configuration (e.g., API base URL)
└── js/                                  # Frontend JavaScript files
├── app.js                           # Main frontend application logic
├── api.js                           # Handles communication with the backend API
└── charts.js                        # Handles data visualization (charting)
```

### Module Descriptions:

* **`main.py`**:
    * **Responsibility:** Acts as the core of the backend API. It handles incoming requests, calls the appropriate modules (preprocessing, selection, models, evaluation), manages dataset state and performance records, and returns responses.
    * **Public Functions/Classes:**
        * `test_app()`:
            * *Signature:* `async def test_app()` -> `dict`
            * *Purpose:* Simple endpoint to confirm the API is running.
        * `upload_dataset(file: UploadFile = File(...))`
            * *Signature:* `async def upload_dataset(file: UploadFile)` -> `dict`
            * *Purpose:* Receives a file upload, saves it temporarily, and returns a unique dataset ID.
        * `preprocess_dataset(request: PreprocessRequest)`:
            * *Signature:* `async def preprocess_dataset(request: PreprocessRequest)` -> `dict`
            * *Purpose:* Loads and preprocesses the dataset identified by `dataset_id`, extracts features, and returns the features.
        * `select_model(request: SelectModelRequest)`:
            * *Signature:* `async def select_model(request: SelectModelRequest)` -> `dict`
            * *Purpose:* Selects an imputation model based on dataset features or a user-provided `override_model`.
        * `evaluate_dataset(dataset_id: str, metric: Optional[str] = None)`:
            * *Signature:* `async def evaluate_dataset(dataset_id: str, metric: Optional[str] = None)` -> `dict`
            * *Purpose:* Retrieves and returns stored evaluation metrics for a dataset.
        * `update_feedback(request: UpdateFeedbackRequest)`:
            * *Signature:* `async def update_feedback(request: UpdateFeedbackRequest)` -> `dict`
            * *Purpose:* Placeholder for updating the model selection logic based on user feedback and observed performance.
        * `get_dataset_columns(dataset_id: str)`:
            * *Signature:* `async def get_dataset_columns(dataset_id: str)` -> `dict`
            * *Purpose:* Returns the column names and inferred data types of the specified dataset.
        * `get_dataset(dataset_id: str, x_column: Optional[str] = None, y_column: Optional[str] = None)`:
            * *Signature:* `async def get_dataset(dataset_id: str, x_column: Optional[str] = None, y_column: Optional[str] = None)` -> `dict`
            * *Purpose:* Retrieves and returns dataset data points, including indicators of missing values, for visualization.
        * `impute_dataset(request: ImputeRequest)`:
            * *Signature:* `async def impute_dataset(request: ImputeRequest)` -> `dict`
            * *Purpose:* Performs the imputation using the selected model and parameters, computes evaluation metrics, and returns the metrics.
        * `get_imputed_dataset(request: ImputeRequest)`:
            * *Signature:* `async def get_imputed_dataset(request: ImputeRequest)` -> `dict`
            * *Purpose:* Retrieves and returns the original and imputed data points for visualization comparison after imputation.
        * `download_imputed_dataset(dataset_id: str)`:
            * *Signature:* `async def download_imputed_dataset(dataset_id: str)` -> `StreamingResponse`
            * *Purpose:* Provides the imputed dataset as a downloadable CSV file.
        * `get_dataset_preview(dataset_id: str, rows: int = 5)`:
            * *Signature:* `async def get_dataset_preview(dataset_id: str, rows: int = 5)` -> `dict`
            * *Purpose:* Returns a small number of rows from the dataset for previewing in a table.
        * `get_arima_diagnostics(dataset_id: str, column: Optional[str] = None)`:
            * *Signature:* `async def get_arima_diagnostics(dataset_id: str, column: Optional[str] = None)` -> `FileResponse`
            * *Purpose:* Generates and returns ARIMA diagnostic plots as a file.
        * `get_gb_histogram(dataset_id: str, yColumn: Optional[str] = None)`:
            * *Signature:* `async def get_gb_histogram(dataset_id: str, yColumn: Optional[str] = None)` -> `FileResponse`
            * *Purpose:* Generates and returns a histogram for the target column, potentially for Gradient Boosting analysis.

* **`preprocessing.py`**:
    * **Responsibility:** Handles the initial processing of raw dataset files. This includes loading data, cleaning (e.g., handling missing date formats, removing duplicates), and extracting features relevant for model selection.
    * **Public Functions/Classes:**
        * `load_dataset(file_path: str)`:
            * *Signature:* `def load_dataset(file_path: str)` -> `pd.DataFrame`
            * *Purpose:* Loads data from a specified file path, attempting to handle CSV and Excel formats.
        * `preprocess_dataset(df: pd.DataFrame, frequency: str = None)`:
            * *Signature:* `def preprocess_dataset(df: pd.DataFrame, frequency: str = None)` -> `tuple[pd.DataFrame, dict]`
            * *Purpose:* Cleans the input DataFrame (parses dates, drops duplicates) and extracts features like dataset length, missing value rate, trend, and seasonality. Returns the cleaned DataFrame and a dictionary of features.
        * `extract_features(df: pd.DataFrame)`:
            * *Signature:* `def extract_features(df: pd.DataFrame)` -> `dict`
            * *Purpose:* Extracts relevant features from the DataFrame, including length, missing rate, trend, and seasonality indicators.

* **`models/`**: This directory contains individual Python files, each implementing a specific time-series imputation method. Each model class is designed to provide an `impute` or `transform` method to fill in missing values. Some models also include `fit` and `evaluate` methods.

    * **`models.__init__.py`**:
        * **Responsibility:** Acts as a registry for all available imputation models.
        * **Public Functions/Classes:**
            * `available_models`: A dictionary mapping model names (strings) to their corresponding class objects.

    * **`models.arima_imputation.py`**:
        * **Responsibility:** Implements imputation using ARIMA or SARIMA models. Includes functionality for generating diagnostic plots. Can perform both forward and backward imputation.
        * **Public Functions/Classes:**
            * `ARIMAImputationModel`:
                * *Signature:* `class ARIMAImputationModel: ...`
                * *Purpose:* Handles ARIMA/SARIMA model fitting and imputation.
                * *Methods:*
                    * `__init__(order=(5, 1, 0), seasonal_order=(0, 0, 0, 0), target_column=None, use_forward_backward=True, seasonality=1)`: Initializes the model with ARIMA/SARIMA parameters.
                    * `generate_diagnostic_plots(df: pd.DataFrame, column: str)`: Generates diagnostic plots (Box-Cox, differencing, ACF, PACF) for time-series analysis.
                    * `transform(df: pd.DataFrame, column: str)`: Performs the ARIMA/SARIMA imputation on the specified column of the DataFrame.
                    * `fit(df: pd.DataFrame, column: str)`: Stores the DataFrame and target column for later use in `transform`.

    * **`models.exponential_smoothing.py`**:
        * **Responsibility:** Implements imputation using Exponential Smoothing models (e.g., Holt-Winters).
        * **Public Functions/Classes:**
            * `ExponentialSmoothingModel`:
                * *Signature:* `class ExponentialSmoothingModel: ...`
                * *Purpose:* Handles Exponential Smoothing model fitting and imputation.
                * *Methods:*
                    * `__init__(trend=None, seasonal=None, seasonal_periods=None)`: Initializes the model with Exponential Smoothing parameters.
                    * `fit(df: pd.DataFrame)`: Fits the Exponential Smoothing model to the data.
                    * `impute(df: pd.DataFrame)`: Imputes missing values using the fitted model.
                    * `evaluate(df: pd.DataFrame, holdout: pd.DataFrame)`: Evaluates imputation performance (RMSE, MAE).

    * **`models.gradient_boosting_imputation.py`**:
        * **Responsibility:** Implements imputation using Gradient Boosting (specifically XGBoost). Includes feature engineering for time series and forward/backward imputation with averaging.
        * **Public Functions/Classes:**
            * `GradientBoostingImputationModel`:
                * *Signature:* `class GradientBoostingImputationModel: ...`
                * *Purpose:* Handles XGBoost model fitting and imputation.
                * *Methods:*
                    * `__init__(params={'objective': 'reg:squarederror', 'max_depth': 3, 'eta': 0.1, 'eval_metric': 'rmse'}, num_boost_round=10)`: Initializes the model with XGBoost parameters.
                    * `generate_histogram(df: pd.DataFrame, column: str | None = None)`: Generates a histogram of the target column.
                    * `create_features(df: pd.DataFrame, lags: int = 1, window: int = 1)`: Creates time-series features (lags, rolling window statistics) for the model.
                    * `fit(df: pd.DataFrame)`: Fits separate forward and backward XGBoost models.
                    * `impute(df: pd.DataFrame)`: Imputes missing values by averaging predictions from the forward and backward models.
                    * `evaluate(df: pd.DataFrame, n_splits: int = 3)`: Evaluates the model using time-series cross-validation (currently uses `TimeSeriesSplit`).

    * **`models.knn_imputation.py`**:
        * **Responsibility:** Implements imputation using the K-Nearest Neighbors (KNN) approach.
        * **Public Functions/Classes:**
            * `KNNImputationModel`:
                * *Signature:* `class KNNImputationModel: ...`
                * *Purpose:* Handles KNN imputation for numeric columns.
                * *Methods:*
                    * `__init__(n_neighbors: int = 5)`: Initializes the imputer with the number of neighbors.
                    * `fit(df: pd.DataFrame)`: Fits the KNN imputer on the numeric columns of the DataFrame.
                    * `transform(df: pd.DataFrame)`: Imputes missing numeric values in the DataFrame using the fitted imputer.
                    * `fit_transform(df: pd.DataFrame)`: Fits and transforms the DataFrame in one step.
                    * `evaluate(df: pd.DataFrame, holdout: pd.DataFrame)`: Evaluates imputation performance (RMSE, MAE).

    * **`models.linear_interpolation.py`**:
        * **Responsibility:** Implements simple linear interpolation for imputation.
        * **Public Functions/Classes:**
            * `LinearInterpolationModel`:
                * *Signature:* `class LinearInterpolationModel: ...`
                * *Purpose:* Performs linear interpolation to fill missing values.
                * *Methods:*
                    * `__init__()`: Initializes the model.
                    * `impute(df, method="linear")`: Performs linear interpolation on the DataFrame. The `method` parameter allows selecting different pandas interpolation methods.
                    * `evaluate(df: pd.DataFrame, holdout: pd.DataFrame)`: Evaluates imputation performance (RMSE, MAE).

    * **`models.lstm_imputation.py`**:
        * **Responsibility:** Implements imputation using LSTM (specifically GRU) recurrent neural networks. Supports both forward and backward prediction.
        * **Public Functions/Classes:**
            * `LSTMImputationModel`:
                * *Signature:* `class LSTMImputationModel: ...`
                * *Purpose:* Handles LSTM model training and imputation for time-series data.
                * *Methods:*
                    * `__init__(params={'epochs': 50, 'batch_size': 32, 'dropout_rate': 0.2, 'learning_rate': 0.001, 'use_forward_backward': True}, df=None, save_path='lstm_models')`: Initializes the model with hyperparameters, data, and save path.
                    * `save_models(forward_path: str, backward_path: str)`: Saves the trained Keras models to disk.
                    * `prepare_sequences(df)`: Prepares time-series data into sequences suitable for LSTM input.
                    * `preprocess_data()`: Preprocesses the input DataFrame and splits data for forward and backward model training/prediction.
                    * `fit()`: Trains the forward and backward GRU models.
                    * `impute(only_missing_dates: bool = False)`: Imputes missing values using the trained models, averaging forward and backward predictions if configured.

* **`selection.py`**:
    * **Responsibility:** Contains the logic for automatically selecting the most suitable imputation model based on the extracted features of the dataset. It uses a rule-based system and can optionally train a decision tree regressor on historical performance data to improve selections.
    * **Public Functions/Classes:**
        * `ImputationModelSelector`:
            * *Signature:* `class ImputationModelSelector: ...`
            * *Purpose:* Selects the best imputation model based on dataset features and potentially past performance.
            * *Methods:*
                * `__init__(candidate_models=None)`: Initializes the selector with a list of potential imputation models.
                * `add_record(features: dict, best_model: str)`: Adds a record of dataset features and the model that performed best for that dataset.
                * `train()`: Trains a decision tree regressor using the collected performance records.
                * `_rule_based_selection(features: dict)`: Performs model selection based on predefined rules if no training data is available for the decision tree.
                * `predict(features: dict)`: Predicts the name of the best candidate model for a given set of dataset features, using the decision tree if trained, otherwise the rule-based approach.
                * `save(file_path="imputation_model_selector.pkl")`: Saves the trained selector instance to a file.
                * `load(file_path="imputation_model_selector.pkl")`: Loads a trained selector instance from a file or initializes a new one if the file doesn't exist.

* **`evaluation.py`**:
    * **Responsibility:** Provides utility functions for splitting time-series data into training/evaluation sets and for calculating standard regression evaluation metrics.
    * **Public Functions/Classes:**
        * `split_data(df: pd.DataFrame, holdout_percent: float = 0.15)`:
            * *Signature:* `def split_data(df: pd.DataFrame, holdout_percent: float = 0.15)` -> `tuple[pd.DataFrame, pd.DataFrame]`
            * *Purpose:* Splits a time-series DataFrame into two parts: a training set (the earlier portion) and a holdout set (the last `holdout_percent` by time). This is used to create a ground truth for evaluation.
        * `compute_metrics(true_df: pd.DataFrame, imputed_df: pd.DataFrame)`:
            * *Signature:* `def compute_metrics(true_df: pd.DataFrame, imputed_df: pd.DataFrame)` -> `dict`
            * *Purpose:* Calculates evaluation metrics (RMSE and MAE) by comparing the values in the `imputed_df` against the corresponding ground truth values in `true_df`.

## 5. Configuration & Hyperparameters

Configuration and hyperparameters are primarily managed within the Python code files and one frontend configuration file.

* **Global/Backend Configuration (`main.py`)**:
    * `MODEL_PERFORMANCE_FILE`: Specifies the JSON file path (`model_performance_records.json`) where historical model performance data is stored. This file is used by the `ImputationModelSelector`.
    * CORS settings: Configured directly within `main.py` to allow cross-origin requests from the frontend.

* **Model Selection Configuration (`selection.py`)**:
    * `candidate_models`: A list variable containing the string names of the imputation models (`"linear_interpolation"`, `"exponential_smoothing"`, `"arima_imputation"`, etc.) that the selector can choose from.
    * `DecisionTreeRegressor` parameters: The hyperparameters for the internal decision tree model are set during its initialization in the `ImputationModelSelector` class (e.g., `max_depth=5`).
    * Rule-based selection thresholds: The conditions and threshold values used in the `_rule_based_selection` method (e.g., checking `missing_rate`, `seasonality_detected`, `trend_detected`) are hard-coded within the method.

* **Model-Specific Hyperparameters (`models/*.py`)**: Each model class typically has hyperparameters defined in its `__init__` method. These parameters control the behavior and complexity of the specific imputation algorithm. Examples include:
    * `arima_imputation.py`: `order`, `seasonal_order`, `use_forward_backward`, `seasonality`.
    * `exponential_smoothing.py`: `trend`, `seasonal`, `seasonal_periods`.
    * `gradient_boosting_imputation.py`: `params` (dictionary of XGBoost parameters like `objective`, `max_depth`, `eta`), `num_boost_round`.
    * `knn_imputation.py`: `n_neighbors`.
    * `lstm_imputation.py`: `params` (dictionary of training parameters like `epochs`, `batch_size`, `dropout_rate`, `learning_rate`, `use_forward_backward`).
    These parameters can often be passed via the `model_params` dictionary in the `/impute` API endpoint request body, allowing for runtime configuration.

* **Frontend Configuration (`frontend/config.js`)**:
    * `apiBaseUrl`: This variable defines the base URL where the backend API is running. It is used by the frontend JavaScript code (`frontend/js/api.js`) to make requests to the backend. The default is `http://localhost:8000`. If deploying the frontend and backend separately, this value needs to be updated to the backend's URL.

## 6. Evaluation & Metrics

The project evaluates the performance of the imputation models using standard regression metrics, specifically Root Mean Squared Error (RMSE) and Mean Absolute Error (MAE).

**How Evaluation is Performed:**

1.  When a dataset is uploaded and the preprocessing is triggered (via the `/preprocess` endpoint), the data is prepared.
2.  Although not explicitly shown as a separate API step in `main.py` before imputation, the intended workflow involves splitting the data into a training set and a holdout (evaluation) set. The `evaluation.py` module contains the `split_data` function which splits the last `holdout_percent` (default 15%) of the data as the evaluation set. The original values in this holdout set serve as the ground truth.
3.  During the imputation process (triggered by the `/impute` endpoint), the selected imputation model is applied to the data, including the section designated as the holdout set where missing values were present or simulated.
4.  The `compute_metrics` function in `evaluation.py` is then called. It compares the imputed values in the holdout portion of the dataset against the original ground truth values from that same portion.
5.  RMSE and MAE are calculated for the imputed columns.
6.  These computed metrics (RMSE and MAE) are returned in the API response from the `/impute` endpoint and are also stored in memory within the `model_performance_records` dictionary in `main.py`. Periodically, this data is saved to `model_performance_records.json`.

**Interpreting Results:**

* **RMSE (Root Mean Squared Error):** Measures the square root of the average of the squared differences between the actual ground truth values and the imputed values. It is highly sensitive to large errors; a single large error will significantly increase the RMSE. A lower RMSE indicates that the imputed values are, on average, closer to the actual values.
* **MAE (Mean Absolute Error):** Measures the average of the absolute differences between the actual ground truth values and the imputed values. MAE is less sensitive to outliers compared to RMSE because it uses absolute differences rather than squared differences. A lower MAE indicates that the imputed values are, on average, closer to the actual values, and the magnitude of errors is smaller.

In general, lower values for both RMSE and MAE indicate better imputation performance. Comparing these metrics across different models on the same dataset helps determine which model is most effective for that specific data.

## 7. Extending or Customizing

The project is designed with some flexibility to incorporate new models or modify existing components.

* **Adding New Imputation Models:**
    1.  Create a new Python file for your model within the `models/` directory (e.g., `my_custom_model.py`).
    2.  Implement a Python class for your model. This class should ideally have methods like `fit(df: pd.DataFrame)` and `impute(df: pd.DataFrame)` (or `transform(df: pd.DataFrame)`). Ensure your `impute`/`transform` method returns a DataFrame with missing values filled.
    3.  Add your new model class to the `available_models` dictionary in the `models.__init__.py` file, mapping a unique string name (e.g., `"my_custom_model"`) to your class.
    4.  Include the string name of your new model in the `candidate_models` list in `selection.py` and in `main.py` (where it's used for API request validation).
    5.  If your model requires specific hyperparameters, ensure its `__init__` method accepts them and update the `/impute` endpoint in `main.py` to handle passing these parameters from the `model_params` dictionary in the request body to your model's constructor.
    6.  (Optional but recommended) If your model selection logic should consider your new model, update the `_rule_based_selection` method in `selection.py` to potentially recommend it based on dataset features. You can also add performance records for your new model to `model_performance_records.json` or train the decision tree selector with data where your model performed well.

* **Adjusting Preprocessing:**
    * Modify the `load_dataset` function in `preprocessing.py` to support new file formats or handle specific data loading issues.
    * Modify the `preprocess_dataset` function in `preprocessing.py` to include additional data cleaning steps, handle different date/time formats, or implement new feature extraction techniques that might be useful for model selection or specific models.

* **Modifying Model Selection Logic:**
    * Adjust the hard-coded rules and thresholds within the `_rule_based_selection` method in `selection.py` to change how models are recommended when no performance history is available.
    * Modify the `add_record` and `train` methods in the `ImputationModelSelector` class in `selection.py` if you want to change how performance data is collected or how the decision tree regressor is trained (e.g., using different features, a different tree model, or different training parameters).
    * Modify the `model_performance_records.json` file directly to seed the selector with initial performance data, though this is less sustainable than adding records programmatically.

* **Customizing the Frontend:**
    * Modify files in the `frontend/` directory (`index.html`, `styles.css`, `js/app.js`, `js/api.js`, `js/charts.js`) to change the user interface, add new visualizations, or alter the interaction flow.
    * Update `frontend/config.js` if the backend API's URL changes.

## 8. References & Further Reading

Here are some references and resources related to time-series imputation and the techniques used in this project:

* Box, G. E. P., Jenkins, G. M., Reinsel, I., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control*. Wiley.
* Brownlee, J. (2018). *Clear-Box Forecasting with ARIMA*. Machine Learning Mastery. Retrieved from machinelearningmastery.com/arima-for-time-series-forecasting-with-python/
* Cao, W., Wang, X., Li, J., Zhang, H., Yu, K., & Wang, Y. (2018). BRITS: Bidirectional Recurrent Imputation for Time Series. *Advances in Neural Information Processing Systems 31 (NeurIPS 2018)*.
* Chen, T., & Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System. *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, 785–794. doi:10.1145/2939672.2939785
* Cleveland, W. S. (1979). Robust Locally Weighted Regression and Smoothing Scatterplots. *Journal of the American Statistical Association*, *74*(368), 829-836. doi:10.1080/01621459.1979.10481038
* Hochreiter, S., & Schmidhuber, J. (1997). Long Short-Term Memory. *Neural Computation*, *9*(8), 1735-1780. doi:10.1162/neco.1997.9.8.1735
* Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.). OTexts. Retrieved from OTexts.com/fpp3
* Junger, W. L., & Ponce de Leon, A. (2015). Imputation of missing data in time series for air pollutants. *Air Quality, Atmosphere, & Health*, *8*(2), 149-159. doi:10.1007/s11869-014-0288-7
* Kowarik, A., & Templ, M. (2016). Imputation with R package VIM. *Journal of Statistical Software*, *67*(7), 1-28. doi:10.18637/jss.v067.i07
* Little, R. J. A., & Rubin, D. B. (2019). *Statistical Analysis with Missing Data*. Wiley.
* Luo, Y., Cai, X., Zhang, X., Xu, J., Zhou, J., & Zhang, Z. (2018). E2GAN: End-to-End Generative Adversarial Network for Joint Missing Data Imputation and Reconstruction. *arXiv preprint arXiv:1802.02621*.
* Mohajer, B., Zhou, J., & Tuzel, O. (2018). Missing Data Imputation in Time Series using Generative Adversarial Networks. *arXiv preprint arXiv:1807.04167*.
* Pascanu, R., Gulcehre, C., Cho, K., & Bengio, Y. (2013). On the difficulty of training recurrent neural networks. *arXiv preprint arXiv:1312.6103*.
* Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., ... & Duchesnay, E. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research*, *12*, 2825-2830.
* Shumway, R. H., & Stoffer, D. S. (2017). *Time Series Analysis and Its Applications: With R Examples*. Springer.
* Van Buuren, S., & Groothuis-Oudshoorn, K. (2011). mice: Multivariate Imputation by Chained Equations in R. *Journal of Statistical Software*, *45*(3), 1-67. doi:10.18637/jss.v045.i03
* Yakowitz, S. J. (1987). Nonparametric density estimation, prediction, and regression for Markov sequences. *Journal of the American Statistical Association*, *82*(398), 215-220. doi:10.1080/01621459.1987.10478430
