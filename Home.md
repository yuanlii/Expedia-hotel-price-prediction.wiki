# Welcome to the SI699_hotel_price_prediction wiki

# Project Description
The initiatives of this project is to build a hotel room rate prediction system, which can return the predicted price of a day when feeding into a property. Since we are using the Expedia dataset with anonymous processing, we cannot tell the exact name of a property except for its id. Therefore, the structure of the prediction system would be feeding into a property id, and output the room rate of the property by day specifically. 

# Initial phase 
What factors impact the room rate?
How can customers know if they overpay?
Can we build a room-rate prediction system?
Depend on a lot of factors, e.g:... → leading factors?
Possible for a customer to see if overpay?  → prediction system
For this project, the question we would like to answer is "for the selected hotel, how to predict the room price for the different time?".

## Data
Two datasets which we can use:

1. Personalize Expedia Hotel Searches - ICDM 2013 (Link:https://www.kaggle.com/c/expedia-personalized-sort/data)
It contained nearly 10 million historical hotel search results representing approximately 400 thousand unique search queries on the popular travel booking website Expedia.com. 
Features: ~ 54 features
Search (time, location, etc.)
User (country, historical data, etc.)
Hotel (price, star, reviews, etc.)

Limitation of Expedia data:
Dataset very sparse → include many null values
User historical data is usually null  (HARD to get user info.)
Anonymous data 


2. Inside Airbnb
(Link: http://insideairbnb.com/get-the-data.html)
It contains airbnb listing data throughout 85 major cities around the world; web crawling on a monthly basis
The total listings of a city are highly variant with the size of the city. 
E.g., Amsterdam shows about 20,010 available listings
Features: ~ 96 features
Host (historical. etc.)
Room (facilities, neighborhood, etc.)
Listing (ratings, reviews, etc.)

Limitation of Airbnb data:
Huge dataset  → need to narrow down the scope ourselves (e.g: selecting several cities to study)

# General Methodology
Historical data analysis
Main factors identification
Hotel facilities
Hotel location
User’s aggregate purchase history
season
Algorithm explore
Collaborative filtering
Content-based filtering
Hybrid recommender system

System Evaluation
RMSE 
RSS


 Collaborative filtering approaches build a model from a user's past behavior (items previously purchased or selected and/or numerical ratings given to those items) as well as similar decisions made by other users. This model is then used to predict items (or ratings for items) that the user may have an interest in.[8] Content-based filtering approaches utilize a series of discrete characteristics of an item in order to recommend additional items with similar properties.[9] These approaches are often combined (see Hybrid Recommender Systems).

Root Mean Square Error (RMSE) is the standard deviation of the residuals (prediction errors).

The residual sum of squares (RSS) is the sum of the squares of residuals(deviations predicted from actual empirical values of data). It is a measure of the discrepancy between the data and an estimation model. A small RSS indicates a tight fit of the model to the data. It is used as an optimality criterion in parameter selection and model selection.



Deliverables
Expected Outcome:
Target group: for users who would want to get the cheapest rate of room listed 
A prediction system that could take information of a room listing as input, and output a predicted price for that listing within a period of time 
System Evaluation Results
Root Mean Square Error (RMSE) is the standard deviation of the residuals (prediction errors).

The residual sum of squares (RSS) is the sum of the squares of residuals(deviations predicted from actual empirical values of data). It is a measure of the discrepancy between the data and an estimation model. A small RSS indicates a tight fit of the model to the data. It is used as an optimality criterion in parameter selection and model selection.

Work Plan
Week 1, 2, 3: Introduction, Team building and Project Design
Week 4, 5: Data collection and analysis
Week 6, 7: Key factors identification and selection
Week 8: Halfway report submitted, reviewed, and presented in class
Week 9, 10: Prediction model build
Week 11, 12: Prediction model optimization
Week 13: Project results submitted and reviewed.  
Week 14: Final presentations and result dissemination.

# Datasets Explore

**Expedia**
* User Info
Visitor_location_country_id, visitor_location_country_id,  visitor_hist_adr_usd;
Srch_destination_id, srch_length_of_stay, srch_booking_window, srch_adults_count , srch_children_count, srch_room_count, srch_saturday_night_bool, srch_query_affinity_score
* Room Information
Prop_country_id, prop_id, prop_starrating, prop_review_score, prop_location_score, prop_log_historical_price, price_usd, promotion_flag
* Date and Price
date_time, prop_log_historical_price, price_usd

**Airbnb** 
* User Info
(No visitors information, has hosts’ data)
* Room Information
'description', 'city', 'state', 'zipcode', 'market', 'smart_location', 'country_code', 'country', 'latitude', 'longitude', 'room_type', 'bathrooms', 'bedrooms', 'beds', 'bed_type', 'amenities', 'square_feet', 'number_of_reviews', 'review_scores_rating', 'review_scores_accuracy', 'review_scores_cleanliness', 'review_scores_checkin', 'review_scores_communication', 'review_scores_location', 'review_scores_value', 'is_business_travel_ready'
* Date and Price
'price', 'weekly_price', 'monthly_price', 'security_deposit', 'cleaning_fee', 'guests_included', 'extra_people', 'minimum_nights', 'maximum_nights', 'calendar_updated', 'has_availability', ‘date’, ‘available’, ‘price’
 Data collection

**Dataset selection rationale**
No enough users information
Room features available
Date and price data available
Predict price based on room and date is more feasible

So we decide to use **Expedia dataset**

# Initial Approach: group features by type and single modeling 
**Data Split**
1. Separate dataset manually (0.64：0.16： 0.2)
2. Separate dataset using time series cross-validation

**Features selection method**
* Lasso regression
Extract numeric features in dataset
log transform the skewed numeric data
handle NA values: using column means to replace NA values
normalize and standardize data  (Robust Scaler, Standard Scaler) 
_(need to insert the result pictures here)_

**Features analysis by type**
Total: 49 features
Types: 
* 6 Categorical features (srch_id, site_id, visitor_location_country_id…)
* 39 Numerical features (prop_starrating, prop_review_score, prop_location_score1...)
* 3 Boolean features (prop_brand_bool, srch_saturday_night_bool, random_bool)
* Feature “date” -->split to week or day of week

1. Numerical Features
39 in total
27 features: more than half Nan value (remove)
12 features: calculate the correlation coefficients with target individually

High correlation coefficient features: 7 features (prop_starrating, prop_review_score, prop_location_score1, prop_log_historical_price, srch_adults_count, srch_room_count, orig_destination_distance)

Low correlation coefficient features: 5 features (prop_location_score2, promotion_flag, srch_length_of_stay, srch_booking_window, srch_children_count)

_(need to insert picture here)_
2. Categorical & Boolean features
Use Chi-square test to measure importance of categorical & Boolean features
P < 0.05: feature is important for prediction
(Categorical features): srch_id, site_id, visitor_location_country_id, prop_country_id, prop_id, srch_destination_id
(Boolean features): prop_brand_bool, srch_saturday_night_bool, random_bool, promotion_flag

_Conclusion_
Features that indicate strong correlation with “price”:
* Numeric Features
prop_starrating, prop_review_score, prop_location_score1, prop_log_historical_price, srch_adults_count, srch_room_count, orig_destination_distance
* Categorical Features
srch_id, site_id, visitor_location_country_id, prop_country_id, prop_id, srch_destination_id
prop_brand_bool, srch_saturday_night_bool, random_bool, promotion_flag

3. Handle NA values
* Create binary columns as “indicators”  
* Use median values to replace NA values

_(need to insert the pictures)_
* Only feed into important numeric features:
training RMSE: 4809.81
test RMSE: 2720.88
* Only feed into important categorical features:
training RMSE: 4802.44
test RMSE: 2738.13

## Modeling Explore
* Non-linear approaches
Since linear regression methods have not performed well, which underfit our dataset, so we tried some non-linear methods to fit the data.
Gradient Boosted Decision Trees (GBDT):
Implemented using sklean XGBoost
Get feature importance: prop_country_id, prop_historical_price, prop_review_score, prop_id, srch_booking_windows, etc.  (ranked in descending order by importance) 
_(need to insert the picture)_

**Variables of training data**
categorical binary variables:  200
categorical non-binary variables:  8
continuous variables:  28
Since most variables exist in our training dataset are categorical variables, so we tried implementing “autoencoder” to handle our categorical variables. It is a non-linear method to reduce dimensions.

The matrix of modeling explore result:
_(need to insert the pictures)_

There are two approaches in general in addressing the problem.

Feature engineering + regression modeling 
  Improve feature selection:
    consider adding more features based on domain knowledge, e.g. variance of transaction amount in a day (Need more exploration)
    Continue work on non-linear modeling
    Hyperparameter tuning

Deep learning
  Advantage: avoid complicated feature engineering
  Modeling methods:
    Seq2seq
    Autoencoder (handling categorical variable) + LSTM(handling sequence variable)



**Baseline and evaluation**
* Lasso regression: 
Training accuracy: 0.435
* Ridge regression:
Ridge can get a minimum RMSE = 0.0147
Training accuracy: 0.437
_(need to insert pictures here)_

# Optimized Approach: group features by attributes and model stacking
**Features analysis by attributes**
All features overview
![all features structure](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/features_structure.jpg)

Since the features of competitors have more than 50% NA items, we decide to focus on the features on property, time and time interact property. 
There are some features analysis:
![site_id](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/site_id.png)
![country_id](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/country_id.png)
![city_id](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/city_id.png)
![prop_id](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/prop_id.png)
![time_aggregate](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/aggregate_time.png)
![price_time](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/price_day.png)

**The pipeline structure changes to **
![pipeline_update](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/pipeline_update.png)

## Property features modeling
For categorical features, change id to popularity. Then aggregate data by day. Select a specific prop_id to do modeling.
* prop_id: 116942
* 242 items
* High correlated features:saturday_bool, length_of_stay, booking_window, historical_price, location_score

### Modeling result of property features
![modeling result prop](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/modelingresult.png)

### Modeling result of time features
* model 1: ARIMA time series model
  - train RMSE: 68.994 - test RMSE: 52.177
* model 2: linear regression model with extracted time-related features: "month","quarter","day"
  - train RMSE: 60..50 - test RMSE: 55.71
* stacking model 1 and model 2
Using prediction results from the previous two models as new features, and fit a second-layer regression model
![timestacking](https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/timemodelstacking.png)

# Weekly progress
Please refer the detail information about our project weekly progress update.
[Weekly Update](https://github.com/yuanlii/SI699_hotel_price_prediction/tree/master/weeklyslides)

# Conclusion and future work


So far we have applied the two-layer modeling that we designed to predict daily room rates for one property (prop_id = 116942). We picked this property since it shows the largest number of records in our sampled data. The RMSE results for prediction on this property as below:
[[https://github.com/yuanlii/SI699_hotel_price_prediction/blob/master/pictures/concat_time_prop.png]]

Work Ongoing:
* Using cross validation to avoid overfitting (K = 5)
* Set property selection threshold: 75 percentile popularity, get the corresponding popularity value = 234
* Select all property id by using the threshold
* Tuning model by iterating all qualified property id dataset to get optimized performance 

Future work:
* Remove outliers: set price threshold =  >$10 and <$100,000
* Parameter tuning for algorithms
* More feature engineering (e.g. the impact of competitors)

# Literature Review
1. Airbnb room rate prediction
* KNN algorithm applied
* Find a few listings that are similar to target
* Average the listed price for the ones most similar to target 
* Set listing price of target to this calculated average price
Reference: [Machine Learning Predicting Airbnb Prices](https://www.dataquest.io/blog/machine-learning-tutorial/)

2. collaborative filtering (CF) or content-based filtering (CBF)
Use Expedia search data to represent user data 
combine collaborative filtering (CF) with content-based (CBF) method to overcome sparsity issue

Reference: Zhang, K., Wang, K., Wang, X., Jin, C., & Zhou, A. (2015). Hotel recommendation based on user preference analysis. 2015 31st IEEE International Conference on Data Engineering Workshops, 134-138.

3. Predict linkages of “search” and “property”      				      
Build graph between “search” and “hotel property” 
Classify ‘Search - Property’ pair
Predict ‘Search - Property’ linkage
(*Expedia data already had “search” and “property” data)
Reference: Fang, Z., Yang, Z., & Zhang, Y. (2015). Collaborative Embedding Features and Diversified Ensemble for E-Commerce Repeat Buyer Prediction.

4. Social popularity to predict hotel prices 
Reference: Bollen, Johan et al. “Twitter mood predicts the stock market.” J. Comput. Science 2 (2011): 1-8.
Process:  need to get social popularity data (one possible data source:[Google popularity search](https://trends.google.com/trends/explore?date=2008-01-01%202008-12-31&geo=US&q=beijing))
