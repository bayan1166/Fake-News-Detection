# Fake News Detection Using Machine Learning and Neural Networks

## Project Overview
This project establishes a computational pipeline to classify news articles as either authentic or deceptive. It compares four distinct paradigms: Logistic Regression, Linear Support Vector Machines (LinearSVC), Random Forest, and a Multi-Layer Perceptron (MLP) neural network.

## Repository Structure
* `/code/` : Contains the Jupyter Notebook (`Machine.ipynb`) with the full source code.
* `/data/` : Place the `True.csv` and `Fake.csv` datasets here (from Kaggle).
* `/results/` : Contains the generated confusion matrices, feature importance plots, and ROC curves.
* `/paper/` : Contains the final IEEE format research paper.
* `/presentation/` : Contains the executive presentation slides.

## Setup and Run Instructions
1. **Install Dependencies:**
   Ensure you have Python installed. Install the required libraries using:
   `pip install -r requirements.txt`

2. **Dataset Preparation:**
   Download the "Fake and Real News Dataset" from Kaggle and place the `.csv` files inside the `/data/` folder.

3. **Run the Code:**
   Open the `/code/Machine.ipynb` notebook using Jupyter Notebook or Jupyter Lab. Run the cells sequentially from top to bottom. The notebook handles data preprocessing, TF-IDF vectorization, model training, and generates all evaluation metrics and plots automatically.

## Academic Integrity Declaration
We explicitly declare that the submitted project and all text components within this paper represent the team's own original work. Every external code asset, reference, dataset descriptor, or literature concept borrowed during this study has been clearly cited and credited according to standard academic practices. All statistical performance metrics, tables, and visualization figures reported were produced directly from the execution of our submitted source code. Generative AI tools were used only within the permitted limits.