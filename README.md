#AI PROJECT - Machine learning Model
## To Build a predictive model using machine learning techiniques
## METHODOLOGY
-There are three different datasets (weather,demand,economic)
-Merged the weather and demand datasets based on the datetime column
-Reshaped the economic dataset and extracted year column
-Extracted year  from the merged data set
-Now merged the merged dataset and reshaped economic data set based on year column
-Handling null values :
   -found the mean of total number of null values (>0.9  column dropped)
   -(<0.8) replaced by median or forward and backward fill
   -missing values of economic dataset are handled by fill
   -finally final_df data frame is formed with no null values
-Extracted hour,month,day of week from final_df as demand also depends on these factors
-Splitting dataframe into TRAIN and TEST
-Extract x_train,y_train and x_test,y_test  (Based on provided constraints)
-Machine learning model:
    -Tried various models to get the best one by calculating mean absolute error
        -Linear regressor
        -Lasso
        -Ridge
        -Decision tree
        -Random forest
    -Ended up with random forest as the best fit method (with mean absolute error as 116 approx)
-Visulasition
    -The plot of actual and predicted are in correspondance with each other
-Feature Importance
    -Got generation with higher percentage
    -In order to determine whether generation is based on target or not correlation was calculated ( ~0)
    -Mean absolute error with and without generation calculated ( with 116 ,without 928)
-Error Analysis
    -Mean absolute erroe =116
    -percentage error =  ~3%   (Hence,Model verified)
##Report
    -MODEL -RANDOM FOREST
    -Mean absolute erroe =116
    -percentage error =  ~3%   (Hence,Model verified)
##conclusion
   Random forest is the best suitable method
   

