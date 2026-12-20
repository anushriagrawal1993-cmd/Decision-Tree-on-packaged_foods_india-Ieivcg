# Decision-Tree-on-packaged_foods_india-Ieivcg
## 1. Problem Statement

**Predicting the Food Category Using Decision Tree Classification**

In this assignment, a Machine Learning model is built using the **Decision Tree Algorithm (Decision Tree Classifier)** to predict the category of a packaged food product based on its nutritional composition and other product characteristics.

The dataset is the **Indian Packaged Foods Nutritional Composition Dataset (2026)**, with information about **852 packaged food products** marketed in India. It includes product names, brand names, food categories, sub-categories, ingredients, serving sizes, nutritional values and price-related information.

**Objective:** understand the dataset, perform exploratory data analysis, preprocess the data, build a Decision Tree Classification model, evaluate its performance, and use the trained model to predict the category of a new packaged food product.

## 2. Business Scenario

A food analytics company wants to automatically classify packaged food products based on their nutritional composition.

The company receives product information from different manufacturers and wants an intelligent classification system that can identify the appropriate food category using attributes such as calories, carbohydrates, proteins, serving size and other nutritional characteristics.

**Task:** build the first version of this food classification model using the Decision Tree Algorithm.

## 3. Dataset Description

The dataset contains information about 852 packaged food products marketed in India.

| Column | Description |
|---|---|
| S.No. | Unique serial number assigned to each product record |
| Item name | Name of the packaged food product |
| Brand_Name | Brand or manufacturer name |
| Category | Main food category (**target variable**) |
| Sub_Category | More specific classification within the main food category |
| Ingredients | List of ingredients used in the food product |
| Serving_Size_g | Standard serving size of the product in grams |
| Calories_kcal | Total calories provided by the serving |
| Carbohydrates_g | Carbohydrate content in grams |
| Proteins_g | Protein content in grams |

> **Note:** the assignment says the CSV has additional nutritional and price-related fields. Inspect the actual CSV and add the remaining columns and their meanings to the table above.

## 4. Assignment Objectives

1. Understand a real-world dataset and identify its features.
2. Perform data exploration and statistical analysis.
3. Identify missing values and duplicate records.
4. Perform data cleaning and preprocessing.
5. Visualize the distribution of different food categories.
6. Understand the relationship between nutritional values and food categories.
7. Encode categorical variables into numerical representations.
8. Split the dataset into training and testing datasets.
9. Build a Decision Tree Classification model.
10. Visualize and interpret the Decision Tree.
11. Evaluate model performance using classification metrics.
12. Predict the food category for a completely new packaged food product.

## 5. New Data Point for Prediction

The trained model will be used to predict the food category of this product:

| Feature | Input Value |
|---|---|
| Item name | High Protein Snack |
| Brand_Name | Sample Brand |
| Serving_Size_g | 50 |
| Calories_kcal | 220 |
| Carbohydrates_g | 25 |
| Proteins_g | 12 |

Any other nutritional features the model needs are not provided, so they must be handled appropriately (for example, filled with the training median) and the approach explained.

## 6. Final Deliverables Checklist

- [ ] Jupyter Notebook with the complete Python implementation
- [ ] All code cells executed with outputs visible
- [ ] Dataset exploration and column descriptions
- [ ] EDA visualizations and interpretations
- [ ] Data preprocessing and encoding steps
- [ ] Train-test splitting implementation
- [ ] Trained Decision Tree Classification model
- [ ] Decision Tree visualization
- [ ] Evaluation metrics: Accuracy, Precision, Recall, F1 Score, Confusion Matrix
- [ ] Prediction for the new packaged food product
- [ ] Short conclusion on performance and findings
- [ ] Uploaded to a **public GitHub repository** named `Indian-Packaged-Foods-Decision-Tree-Classification`

