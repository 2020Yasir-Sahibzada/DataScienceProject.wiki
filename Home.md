### Welcome to the DataScienceProject wiki!

## About DataSet
Zomato is one of the most-used apps to find food and restaurants in and around one locality to order and check reviews. Zomato has not only solved the problem of ordering food sitting at your home but also has provided a single platform to know more details about each restaurant. This tabular dataset consists of all restaurants in Bangalore. Most of the people here are dependent mainly on the restaurant food as they don’t have time to cook for themselves.


### Column Description
•	Name : Name of resturants<br>
•	Cuisines : related resturant food<br>
•	Area : Area of resturant<br>
•	Addresss : Complete addresss in related area<br>
•	Phone Number : Phone number of resturant<br>
•	isHomeDelivery : is related food is home deliver order or not<br>
•	is take away : ...<br>
•	isIndoorSeating : ...<br>
•	isVegOnly : 0 mean not have vegitable and 1 have<br>
•	Dinner Rating : related food rating as dinner time<br>
•	Lunch Rating : related food rating as lunch time<br>
•	Delivery Rating : Rating of delivery<br>
•	Delivery Review : Number of orders<br>
•	KnownFor : Why it is famous<br>
•	PopularDishes : Popular Dishes<br>
•	Cost : Price of food<br>

From all the Data available, we can bring out some neat insights or conclusions such as :<br>
•	What is the most liked Dish type?<br>
•	How many types of Restaurant types are there?<br>
•	What is the most liked Restaurant type?<br>
•	What is the Average cost of food?<br>
•	Which franchise is the most popular and which has the highest no of rating?<br>
•	Is there food deliver or not?<br>
•	Does location affect the rating?<br>
And so….

## Step 1 - Gathering Data
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/gathering1.png"><br><br>
Library for analysing Dataset<br><br>
### > Reading Files
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/gathering2.png"><br><br>
### > Reading Files as specific index<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/gathering2.png"><br><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/gathering3.png"><br>
Now we see the dataframe as specific index<br><br>
## Step 2 - Exploring Data
### > Functions
#### Math functions
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/exploringMath.png"><br><br>
#### Head & Tail for getting first and last data form dataset<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/ExploringHead.png"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/EploringTail.png"><br><br>
#### Counting value of each<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/ExploringValuescount.png"><br><br>
### > Manipulate String<br><br>
#### Unique values<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/ExploringUnique.png"><br><br>
#### Title Function<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/ExploringTitle.png"><br><br>
#### Upper Function<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/Exploringupper.png"><br><br>
### > Describing a DataSet
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/Descibing.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/Describing2.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/Describing3.PNG"><br><br>
#### Describe Only Integer Value<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/Describing4.PNG"><br><br>
#### All Type of Values Description<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/Describing5.PNG"><br><br>
#### Only Object Type of Values Description<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/Describing6.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/Describing7.PNG"><br><br>
### > Sorting values of Data Frames<br><br>
#### It's is used to sort a DataFrame by it's row and column values.<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sorting.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sorting2.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sorting3.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sorting4.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sorting5.PNG"><br><br>
#### Sort dataset by value area descending
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sorting6.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sorting7.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sorting8.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sorting9.PNG"><br><br>
### > Filtering Data Frame
#### Filter the DataFrame for rows and columns.<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering2.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering3.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering4.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering5.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering6.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering7.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering8.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering9.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering10.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering11.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering12.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/filtering13.PNG"><br><br>
### > True False
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/truefalse.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/truefalse2.PNG"><br><br>
### > Grouping Data Frame
#### Grouping allows us to split data into separate groups to perform computations for better analysis.<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group2.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group3.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group4.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group5.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group6.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group7.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group8.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group9.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group10.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/group11.PNG"><br><br>
### > Subsetting row of DataFrame - Working with loc
#### Subsetting a data is the process of selecting a set of desired rows and columns from the data frame.<br><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub2.PNG"><br><br>
#### For selecting specific row<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub3.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub4.PNG"><br><br>
#### Selecting row as range<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub5.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub6.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub7.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub8.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub9.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub10.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub11.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub12.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub13.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/sub14.PNG"><br><br>
### > Apply Method
#### Allows us to apply a function along one of the axis of the data frame, default is 0 which is the index axis.<br><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/apply.PNG"><br><br>
### > Mapping Data Frame
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/mapping.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/mapping2.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/mapping3.PNG"><br><br>
### > Checking Duplicate in Data Frame
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/duplicate.PNG"><br><br>
## Step 3 - Cleaning Data
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean.PNG"><br>
### > Finding null values
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean2.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean3.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean4.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean5.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean6.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean7.PNG"><br><br>
### > Replacing values in Data Frame
This method replaces the specified value with another specified value.<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean8.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean9.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/clean10.PNG"><br><br>
### > Dropping Null values
This method drop null values, if 0 drop rows with null values and if 1 drop columns with missing values.<br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/drop.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/drop2.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/drop3.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/drop4.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/drop5.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/drop6.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/drop7.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/drop8.PNG"><br><br>
### > Working with Null values
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/nu.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/nu2.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/nu3.PNG"><br><br>
# Step 5 - Working with Graphs
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/graph.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/graph2.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/graph3.PNG"><br>
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/graph4.PNG"><br><br>
#### Histogram Chart
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/graph5.PNG"><br><
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/graph6.PNG"><br><br>
#### Pie Chart
<img src="https://github.com/2020Yasir-Sahibzada/DataScienceProject/blob/main/wikiImg/graph7.PNG"><br>