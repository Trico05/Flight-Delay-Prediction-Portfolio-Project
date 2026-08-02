Project Overview:
This Airline Delay Prediction project is my first portfolio project and was created to showcase the skills I have developed throughout my undergraduate studies and my continued learning as a data analyst. The project was completed in Python using Pandas, NumPy, Scikit-learn, and XGBoost, which are tools I have developed experience with through coursework and independent learning. This business problem is an incredibly difficult and complex prediction challenge due to the many variables that influence flight delays. As a frequent flyer, I was interested in exploring a problem that appears simple on the surface but is influenced by many unpredictable factors. Flight delays can result from a wide range of operational challenges, including aircraft availability, crew scheduling, airport congestion, weather disruptions, and other factors that are difficult to capture using historical data alone. Despite the complexity of this problem, I persevered through extensive data exploration, feature engineering, and model optimization to maximize the predictive capability of the available public data. While the final model demonstrated the limitations of predicting flight delays using historical information alone, the project provided valuable insights into the factors influencing delays and strengthened my understanding of real-world predictive analytics.



Business Problem: 
Can flights that will be delayed by 15 or more minutes be predicted based primarily on publicly available flight data, location data, and weather data? Accurately predicting these delays could help airlines and their customers better prepare for disruptions, improve operational planning, support data-informed decision-making, and improve time management for both airlines and passengers.



Data Sets:
The original project began with a dataset that did not include weather information. After developing an initial model, it became clear that the available variables were not comprehensive enough to capture the complexity of flight delays. This led to the search for a more robust dataset containing additional operational and environmental factors.
The final dataset used for this project was the 2019 Airline Delays w/Weather and Airport Detail dataset from Kaggle. The file full_data_flightdelay.csv was selected because it contained the complete raw flight data. This dataset contains over 6 million flight records and 40+ features collected from January 2019 through December 2019. The target variable for this classification problem was: DEP_DEL15 1 = Flight delayed by 15 or more minutes 0 = Flight on time
The dataset included several categories of information:
Flight scheduling data
Operational data
Airline information
Departure and arrival airport information
Aircraft and route information
Weather conditions
Airport activity metrics



Data Prep and Cleaning:
The following columns were removed
DEP_DEL15: Removed for target Variable 
LATITUDE: Removed for overlap with Airport name
LONGITUDE: Removed for overlap with Airport name
FLT_ATTENDANTS_PER_PASS: Removed for Suspected low predictive importance confirmed with later tests
MONTH: Removed for Low predictive Performance
SNOW,AWND,PRCP,TMAX,SNWD: Removed for Feature Engineering
DEPT_TIME_BLK: Removed for feature engineering
Categorical variables were transformed using one-hot encoding, converting categorical values into binary variables that could be used by tree-based machine learning models such as Random Forest and XGBoost. Due to the computational requirements of training models on the full dataset, multiple sample sizes were evaluated, including 5,000, 25,000, 100,000, and 1 million records. After testing, it was determined that increasing the sample size beyond 250,000 records provided diminishing returns while significantly increasing computational requirements. For this reason, the final project continued using a randomly selected sample of 250,000 records. The dataset was split into training and testing datasets using Scikit-learn's train_test_split function with an 80/20 split. The target variable was stratified during the split to preserve the proportion of delayed and non-delayed flights across both the training and testing datasets.



Exploratory Data Analysis:
The target variable (DEP_DEL15) was analyzed to understand the distribution of delayed and non-delayed flights. The dataset contained approximately 82% non-delayed flights and 18% delayed flights, creating a class imbalance that needed to be considered during model evaluation. Because of this imbalance, model performance was evaluated using recall and F1-score in addition to accuracy. The primary objective was to correctly identify as many delayed flights as possible while limiting the number of false delay predictions.



Feature Engineering:
Exploratory analysis showed that the weather conditions were highly associated with an increase in flight delays. Instead of using individual weather variables a comprehensive weather variable was created called BAD_WEATHER to encapsulate all five. This was done in an effort to cut down on complexity and possibly improve the model. After further testing the BAD_WEATHER variable did cut down on complexity but it did not improve the model, meaning the model most likely already made the connections describe below. However it was left in the model because it did not effect the accuracy or recall of the model while cutting down on complexity a favorable outcome.
BAD_WEATHER = 1 -> a precipitation, snowfall, snow depth, wind speed, or temperature threshold was met. These thresholds were determined through exploratory bin analysis, where flights were grouped into ranges of each weather variable and the percentage of delayed flights within each group was evaluated. The identified thresholds were then combined into a single binary feature representing adverse weather risk.
DEPARTURE_RISK was created after analyzing the relationship between departure time blocks and flight delay probability. The analysis showed that the likelihood of a delay increased as the day progressed, likely due to operational delays accumulating throughout daily flight schedules.
DEPARTURE_RISK was a column with 4 different categories Low Risk, Moderate Risk, High Risk, Peak Risk. These were determined using the same Bin Analysis as the weather variable and were categorized as follows:
Low Risk = ~9% delay risk
Moderate Risk = ~16% delay risk
High Risk = ~23% delay risk
Peak Risk = 27% delay risk
These categories were then encoded as a new feature to capture the relationship between departure timing and delay probability while reducing the complexity of individual departure time variables.
Both of these variables created consistnetly landed near the top in variable importance proving they are well engineered and very useful variable for this model!!



Model Development:
Multiple classification algorithms were evaluated, including Logistic Regression, Random Forest, and XGBoost classifiers. The XGBoost model was selected as the final model due to its ability to capture complex relationships within a large dataset while effectively handling a high number of features. Class imbalance was a significant challenge throughout model development because delayed flights represented a smaller portion of the dataset. To address this issue, multiple scale_pos_weight values were evaluated to improve the model’s ability to identify delayed flights. Additional tuning was performed through adjustments to learning rate, number of estimators, and classification thresholds. The final classification probability threshold was adjusted to 40% to improve the model’s ability to identify delayed flights while maintaining an acceptable level of overall accuracy. Through iterative model tuning and feature engineering, the final model improved delayed flight recall from approximately 38% to 42% while maintaining an overall accuracy of approximately 75%.



Model Evaluation:
Final Model statistics:
Accuracy: 75.064%
Precision: 36%
Recall: 42%
F1 Score: 39%
The model was evaluated using the accuracy, F1 Score and Recall as delayed flights were the target findings. This final evaluation shows big improvements over the first attempt with the first data set ~0% to 42% recall and even an improvement over the base model with the new data set of 38-42%.



Key Findings:
Departure timing was one of the strongest predictors of flight delays. Delay probability increased steadily throughout the day, with certain departure periods showing significantly higher rates of delays. The engineered DEPARTURE_RISK feature successfully captured this operational pattern by grouping departure times into risk categories based on historical delay probability. Weather conditions were also strong predictors of flight delays. When certain thresholds for precipitation, snowfall, snow depth, wind speed, and temperature were reached, the likelihood of delays increased. This relationship was captured through the engineered BAD_WEATHER feature, which combined multiple weather-related variables into a single operational risk indicator. Additionally, PREVIOUS_AIRPORT_NONE, which represents flights that were the first scheduled flight of the day for an aircraft, was identified as an important predictor. Flights without a previous airport showed lower delay probability, likely because they were less affected by earlier operational disruptions and schedule delays that accumulate throughout the day. Despite identifying several strong predictors, the model’s recall demonstrates that many additional factors influencing flight delays were not captured within the available dataset. Even with extensive feature engineering and model optimization, flight delays remained a challenging prediction problem using publicly available historical data. Many delay causes involve real-time operational factors, such as aircraft rotation issues, crew scheduling, air traffic conditions, and airport congestion, which were not available in this dataset.



Limitations and Future Improvements:
The primary limitation of this project was the lack of real-time operational data. Flight delays are influenced by many additional factors that were not available within this dataset, including gate availability, maintenance delays, crew scheduling information, previous flight delays, aircraft rotation schedules, and real-time airport conditions. Future improvements could include incorporating live operational data, aircraft tracking information, air traffic control restrictions, and additional airline-specific operational variables. These additional data sources would likely provide more predictive power than further tuning the current model with the existing dataset.



Conclusion:
This project demonstrated the process of developing a machine learning classification model for a complex real-world business problem. Through data preparation, exploratory analysis, feature engineering, and model optimization, an XGBoost model was developed to predict flight delays using publicly available data. While the final model showed that flight delays are challenging to predict using historical information alone, the project provided valuable insights into the factors influencing delays and highlighted the importance of feature engineering, model evaluation, and understanding predictive limitations. This project strengthened my skills in Python, machine learning, predictive analytics, feature engineering, and communicating insights from complex datasets.