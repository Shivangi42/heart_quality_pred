### Heart Disease Prediction

### Project Overview:
This project uses Machine Learning to predict whether a person may
have heart disease based on health-related input features. It uses a
Logistic Regression classification model trained on the Heart
Disease dataset.

The notebook demonstrates the basic machine learning workflow: loading
data, exploring and preprocessing it, splitting it into training and
testing sets, training a model, evaluating its accuracy, and making a
prediction for a sample input.
Disclaimer: This is an educational machine learning project, not a
medical diagnostic tool. Its predictions must not be used to make
medical decisions. Consult a qualified healthcare professional for
medical advice.

### Dataset
The notebook loads a CSV file named heart_disease_data.csv.
- Records: 303
- Columns: 14
- Input features: 13
- Target column: target
- Missing values: No missing values were found in the notebook's
  dataset inspection.
The target values are interpreted in the notebook as: - 1 --- heart
disease present - 0 --- heart disease not present
Features
  Feature                             Description
  age                               Age

  sex                               Sex (dataset-coded value)

  cp                                Chest pain type (dataset-coded
value)

  trestbps                          Resting blood pressure

  chol                              Serum cholesterol

  fbs                               Fasting blood sugar (dataset-coded
value)

  restecg                           Resting electrocardiographic
results (dataset-coded value)

  thalach                           Maximum heart rate achieved

  exang                             Exercise-induced angina
(dataset-coded value)

  oldpeak                           ST depression induced by exercise
relative to rest

  slope                             Slope of the peak exercise ST
segment (dataset-coded value)

  ca                                Number of major vessels
(dataset-coded value)
thal                              Thalassemia (dataset-coded value)
Technologies and Libraries
- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook / Google Colab
Project Workflow
1. Import dependencies --- import NumPy, Pandas, and the required
   Scikit-learn modules.
2. Load the dataset --- read heart_disease_data.csv with Pandas.
3. Explore the data --- inspect the first rows, dataset shape, data
   types, missing values, descriptive statistics, and target
   distribution.
4. Separate features and target --- use the 13 columns other than
   target as X, and target as Y.
5. Split the data --- create training and testing sets using an
   80:20 split, stratify=Y, and random_state=2.
6. Train the model --- fit a Logistic Regression classifier on the
   training data.
7. Evaluate the model --- calculate accuracy on both training and
   testing data.
8. Make a sample prediction --- pass a sample containing 13 feature
   values to the trained model and display the predicted class.
Model Performance
The notebook reported the following accuracy scores:

  Evaluation        Accuracy
  Training data       85.12%
Test data           81.97%

These are the results from the notebook's run. Accuracy alone does not
establish clinical reliability or show how well each class is
identified.
Sample Prediction
The notebook uses this sample input:
(41, 0, 1, 130, 204, 0, 0, 172, 0, 1.4, 2, 0, 2)
The model returned 1, which the notebook interprets as heart disease
present.
How to Run
1. Clone or download the project
Download this repository and open the notebook in Jupyter Notebook or
Google Colab.
2. Install the dependencies
pip install numpy pandas scikit-learn jupyter
3. Add the dataset
Place heart_disease_data.csv in the project directory. If running the
notebook in Google Colab, upload the CSV and update the file path if
necessary.

The notebook currently uses:
heart_dataset = pd.read_csv('/content/heart_disease_data.csv')
For a local run, you can change it to:
heart_dataset = pd.read_csv('heart_disease_data.csv')
4. Run the notebook
Open Untitled11.ipynb and run the cells in order.
Possible Improvements
- Scale numerical features using a preprocessing pipeline.
- Increase the Logistic Regression max_iter value or use suitable
  preprocessing to address the convergence warning observed in the
  notebook.
- Evaluate the model with a confusion matrix, precision, recall,
  F1-score, and ROC-AUC.
- Use cross-validation and compare suitable classification algorithms.
- Keep preprocessing and model training together in a reproducible
  Scikit-learn pipeline.
Repository Contents
.
├── Untitled11.ipynb
├── heart_disease_data.csv
└── README.md
The CSV file must be added separately; it was referenced by the notebook
but was not included in the uploaded notebook file.

    To pick up a draggable item, press the space bar.
    While dragging, use the arrow keys to move the item.
    Press space again to drop the item in its new position, or press escape to cancel.
