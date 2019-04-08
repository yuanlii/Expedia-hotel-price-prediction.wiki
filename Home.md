                              # Welcome to the SI699_hotel_price_prediction wiki

# Project Description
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

# Methodology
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


 Collaborative filteringapproaches build a model from a user's past behaviour (items previously purchased or selected and/or numerical ratings given to those items) as well as similar decisions made by other users. This model is then used to predict items (or ratings for items) that the user may have an interest in.[8] Content-based filtering approaches utilize a series of discrete characteristics of an item in order to recommend additional items with similar properties.[9] These approaches are often combined (see Hybrid Recommender Systems).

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

# Data analysis

# Training and test datasets separation

# Baselines analysis

# Combined modeling

# Weekly progress

# Conclusion and future work
