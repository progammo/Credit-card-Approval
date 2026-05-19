# Credit-card-Approval

Credit Card Approval Prediction
A machine learning model that predicts whether a credit card application will be approved or denied.

Dataset
UCI Credit Card Approval Dataset — 690 applicants, 15 features, target: ApprovalStatus (+/-)

Pipeline
1. Data Cleaning — replaced ? with NaN, imputed missing values
2. EDA — histograms, boxplots, correlation heatmap
3. Outlier Treatment — IQR-based capping on numerical columns
4. Encoding — LabelEncoder on categorical columns
5. Training — RandomForestClassifier, 80/20 train/test split
6. Evaluation — accuracy score + classification report
7. Prediction — accepts new applicant data and returns Approved/Denied

Results
~85–87% accuracy on the test set

Tech Stack
Python, pandas, scikit-learn, seaborn, matplotlibShare
