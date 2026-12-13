# Forecasting-hourly-PM2.5-and-PM10-Penang-Johor-Sabah-Sarawak-

Hourly PM₂.₅ and PM₁₀ Forecasting Across Malaysia
    
A multi-regional air quality forecasting framework for predicting hourly concentrations of fine particulate matter (PM₂.₅) and coarse particulate matter (PM₁₀) across Penang, Johor, Sabah and Sarawak, Malaysia. The project compares deep learning, machine learning and conventional forecasting methods under a common experimental protocol to investigate the predictive contribution of historical pollution, gaseous co-pollutants and meteorological variables.
Research objectives
- Forecast both particulate matter concentrations at 1-hour and 24-hour horizons.
- Compare five deep learning architectures against five conventional and machine learning baselines.
- Evaluate the incremental predictive value of different environmental input groups.
- Assess model stability across three random seeds, temporal evaluation folds and pollution episodes.
- Investigate regional differences and, where combined experiments are executed, cross-station transferability.
Dataset
According to the accompanying study, observations were obtained from the Continuous Air Quality Monitoring (CAQM) network of the Department of Environment (DOE), Malaysia, for 2020. The uploaded workbooks contain the following raw record counts before preprocessing:
Station	State	Region	Hourly records	Columns
CA06	Penang	Peninsular Malaysia	8,784	14
CA33	Johor	Peninsular Malaysia	8,783	14
CA52	Sabah	East Malaysia	8,782	14
CA65	Sarawak	East Malaysia	8,780	14
Total			35,129	


The counts are raw rows, not the number of valid training or testing samples. Missing observations and quality-control exclusions affect the usable sample counts.
Variable group	Workbook columns
Timestamp	DATETIME
Prediction targets	PM2.5, PM10
Gaseous pollutants	SO2, NO2, NO, NOX, O3, CO
Meteorology	WIND_DIRECTION, WIND_SPEED, RELATIVE_HUMIDITY, SOLAR_RADIATION, TEMPERATURE


The task predicts pollutant concentrations, not the Air Quality Index (AQI).
Forecasting framework
At forecast origin t, the model receives the preceding 24 hourly observations (including hour t) and predicts both PM concentrations at t + h, where h is 1 or 24 hours.
```mermaid
flowchart TD
    A[Hourly monitoring data] --> B[Quality control and hourly alignment]
    B --> C[Chronological partitioning and input windows]
    C --> D[Five predictor configurations]
    D --> E[Deep learning and baseline models]
    E --> F[PM2.5 and PM10 forecasts]
    F --> G[Accuracy, robustness and uncertainty evaluation]
    G --> H[Tables, figures and reproducibility archives]
```
Input configurations
Case	Inputs
C0	Historical PM only
C1	Historical PM + temporal features
C2	Historical PM + gaseous pollutants
C3	Historical PM + meteorological variables
C4	Historical PM + all available predictor groups


Models
Deep learning	Baselines
Stacked LSTM	Persistence
Bidirectional LSTM	Seasonal-naive
Bidirectional GRU	Ridge regression
1D CNN–LSTM	Random Forest
Transformer encoder	XGBoost


The neural networks jointly predict both pollutants using Adam and mean squared error loss. Classical regression models use lagged predictors and 24-hour means.
Experimental configuration
The latest station-specific three-seed notebooks implement the following accelerated experimental configuration:
Parameter	Setting
Lookback	24 hours
Forecast horizons	1 and 24 hours
Chronological split	70% training / 10% validation / 20% testing, by target time
Random seeds	42, 123, 456
Maximum epochs	35
Early-stopping patience	5
Hyperparameter trials	3 per neural network, using C4
Rolling-origin folds	2, for C2 and C4
Bootstrap	1,000 repetitions; 24-hour blocks
Prediction interval	Nominal 90%


Stochastic models use three seeds; persistence, seasonal-naive and Ridge use a single run. Main accuracy summaries report the mean and sample standard deviation across available seeds. Seed-averaged predictions are used for selected uncertainty analyses and figures. This accelerated configuration is not equivalent to a more extensive hyperparameter search or validation protocol.
Evaluation and analysis
The notebooks include RMSE, MAE and additional regression metrics; training and validation histories; observed-versus-predicted comparisons; rolling-origin evaluation; Diebold–Mariano and Friedman tests; moving-block bootstrap confidence intervals; validation-residual prediction intervals; high-concentration episode analysis; permutation importance and Spearman correlations.

Cross-station transfer and later-year validation are supported as separate analyses and require the relevant station data or later-year observations. Cross-station transferability is not explicit spatial dependency modelling.
Getting started
Requirements
Python 3, Jupyter Notebook or Google Colab, TensorFlow/Keras, NumPy, pandas, SciPy, scikit-learn, XGBoost, Matplotlib, openpyxl and psutil. A GPU is recommended for neural network training.
pip install tensorflow numpy pandas scipy scikit-learn xgboost matplotlib openpyxl psutil jupyter
Run on Google Colab
1. Open the notebook for the desired station and select a GPU runtime.
2. Upload the corresponding Excel workbook or place it in MyDrive/pm_malaysia/data/.
3. Keep USE_DRIVE = True to enable persistent output storage, and authorize Google Drive access.
4. Run the setup cells and then the tuning, training, evaluation and figure-generation cells in order.
5. Run the final packaging and download cells to retrieve the ZIP archives.
The notebooks create pm_core.py and run_config.json during setup. Completed tuning trials and model runs are saved to disk; rerunning with unchanged settings can skip completed runs. An interrupted individual fit restarts from its beginning. Do not reuse checkpoints when the data, code or experimental settings have changed. Set QUICK_RUN = True only for a smoke test, not for reportable research results.
Station notebook reference
The following filenames correspond to the supplied three-seed notebook versions; filenames in the online repository may differ.
Station	Notebook	Input workbook
Penang	pm_malaysia_ca06_penang_3seeds_autosave_resume.ipynb	CA06 Pinang(2).xlsx
Johor	pm_malaysia_ca33_johor_3seeds_autosave_resume.ipynb	CA33 Johor.xlsx
Sabah	pm_malaysia_ca52_sabah_3seeds_autosave_resume.ipynb	CA52 Sabah.xlsx
Sarawak	pm_malaysia_ca65_sarawak_3seeds_autosave_resume.ipynb	CA65 Sarawak.xlsx


A separate pm_malaysia_combined.ipynb is available in the supplied project files for combined analyses. Check its configuration and archive compatibility before pooling three-seed results.
Generated outputs
Each station notebook saves its results under MyDrive/pm_malaysia/outputs_<station>_3seeds/ when Drive storage is enabled.
pm_malaysia_<station>_3seeds_complete.zip
├── results/
│   ├── results.xlsx
│   ├── tables_csv/
│   ├── figures/
│   ├── runs/
│   └── package_manifest.json
├── reproducibility/
│   ├── pm_core.py
│   ├── run_config.json
│   └── environment.json
└── outputs_<station>.zip
Figures are exported as high-resolution PNG (900 DPI), PDF and SVG. The package includes available numerical outputs, saved run records, configuration and environment information. Optional analyses appear only when executed. The flat outputs_<station>.zip archive is also exported separately.
Reproducibility and limitations
- The observations cover four monitoring stations in one year; findings should not be generalized to all of Malaysia or later years without further validation. The unusual emissions conditions during COVID-19 restrictions in 2020 should be considered.
- Training-only scaler fitting and chronological splits are implemented, but the current preprocessing uses forward/backward filling and target-time partitioning. Review forecast-origin availability and potential temporal leakage, particularly for 24-hour predictions and rolling-origin tuning, before treating results as definitive.
- Prediction intervals use validation residuals rather than a separate independent calibration set. Tests involving test-selected winners are exploratory; seed variability alone does not establish statistical significance.
- Predictor importance describes predictive associations, not causal environmental mechanisms.
- No numerical model ranking or performance claim is made here without verified experimental outputs.
Citation and data usage
If you use this project in academic research, please cite the associated manuscript and repository. Add the final publication DOI and formal citation once available. The accompanying manuscript identifies Malaysia's Department of Environment as the data source. Verify the applicable data redistribution permissions before sharing or reusing the monitoring workbooks. No software or data license is asserted here; consult the repository owner for applicable terms.
Acknowledgments
The project acknowledges the Department of Environment (DOE), Malaysia, and the Continuous Air Quality Monitoring network for the environmental monitoring data described in the study.
