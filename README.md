## Machine Learning for Blood Glucose Prediction and Control in Feline Diabetes Mellitus

#### Overview
This project uses at-home blood glucose testing data collected from owners of diabetic cats in order to analyze how blood glucose (BG) levels fluctuate throughout the effective timeline of an administered dose of insulin (12 hour cycle).

#### Goal 
Develop a deeper understanding of BG behavior and trends, as well as gain more insight into predicting BG levels for future cycles using two models:
1. K-means clustering model
2. Random Forest Regressor model


#### Data
The BG data used for this research comes from 13 different cats. Each of these cats were chosen because they had consistent BG testing records of more than 30 days minimum in order to provide sufficient data for the models.

For a cycle to be used with the models, it needed to meet specific criteria:
- 3 or more BG readings in a day
- Must include a pre-shot BG value

##### Training Data: Includes 10 cats
##### Test Data: Includes 3 cats
###

## Model #1: K-means Clustering

Glucose cycles with similar trends and variations throughout the cycle are grouped together.

This model takes in six cycle features:
1. Blood glucose range
2. Blood glucose mean (throughout cycle)
3. Blood glucose drop (pre-shot BG - minimum BG)
4. Pre-shot blood glucose (before morning insulin administration)
5. Minimum blood glucose reading
6. Time of lowest blood glucose reading

The appropriate cluster number for the data was chosen based on silhouette scores with the training data to determine fit, where 2 clusters were chosen for the final Kmeans clustering model.

### Model Fit
Model fit was determined using:
1. Silhouette scores
    - How well the data fits the assigned cluster
2. Distance to cluster centers
    - How different each cluster is from other clusters

The model assigned each cycle to one of the two clusters for both the test and training data to compare. Each cluster is compared by the number of included cycles, number of cats, mean cluster distance, cluster silhouette score, and the average across each of the original features.


### Visualization
**Graph:**
A graph of the data and their assigned clusters is visualized to show what type of cycles each cluster represents. The graph compares the clusters based on the minimum BG vs. pre-shot BG

**Charts:**
The variables that describe each cluster and its fit and complied into charts
  ###

## Model #2: Random Forest Regression

The Random Forest regressor model takes in the same 6 cycle features as the previous cluster model, but it's purpose is to predict what the next pre-shot BG reading will be for the next day. The model's prediciton is compared to a data baseline, where the next pre-shot BG value is equivalent to the value of the current cycle. 

### Model Fit
The model's prediciton performance is compared to the next day pre-shot BG reading from the original data. As a basis of comparison, the model's performance is compared to a data baseline, where the prediciton of the next pre-shot BG value is equivalent to the value of the current cycle. 

**Fit parameters:**
1. Mean absolute error
    - Error of BG prediction from actual data [mg/dL]
2. Root mean square error
    - Measure square magnitude of error
3. R^2 fit
    - Fraction of variation explained by the model

The mean absolute error of both the model's predictions and the data baseline were then compared across each of the individual test cats to determine if the results varied by cat

### Visualization

**Graph:** The comparison of the Random Forest model vs. the baseline data for each test cat is visualized as a bar graph to compare each method's performance in terms of mean absolute error for each individual.

**Chart:** The overall performance for each of the model fit methods for both the basline and Random Forest model are compiled as charts for direct comparison.




```python

```
