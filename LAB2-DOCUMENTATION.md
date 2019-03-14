# LAB-2
### Name: Yerranagula Venkata Sai Teja 
### Class ID: 45
### Name: Abilash Pandit
### Class ID: 25
### Name: Vineeth Dudipalli
### Class ID: 11

## Question 1:
### OBJECTIVE:
The objective of the first question is to perform exploratory data analysis on the data set like changing the null values to different values or changing the categorical values to numerical and we have to apply the three classification algorithms Naïve Baye’s, SVM and KNN.

### APPROACH:
It is started with a regular approach of reading the dataset(train.csv) and applying some operations like changing all the alphabetical values to numerical and changing the categorical like male and female to numerical 0 and 1. Then we are printing the mean values of the one of the column(survived) with different repeated values of the other columns which we
applied operations. So coming to the second part of the question in which we will be removing or dropping the attributes which are not required and start applying the 3 classification algorithms which are Naïve Baye’s, SVM and KNN.

### PARAMETERS:
We don’t have much parameters in these all we got is the dataset parameter which is retrieved using pandas and will be using that throughout the program to apply operations.

### RESULT:
For the output below we can clearly see that Nayes Bayes has got better score when compared to SVM and KNN.

## Question 2:
### OBJECTIVE:
The Objective of this question is to apply Kmeans on the selected dataset and visualize theclusters using matplotlib or seaborn and report which K is the best using the elbow method and evaluate with silhouette score or other scores relevant for unsupervised approaches.

### APPROACH:
* In this we analyze a data set called stocks_sample_data, we apply Kmeans starting with setting a range values then we fit the data for Kmeans and then plot a graph with squared error and K values as shown in the code. Then we define the x and y coordinate names and display the graph.
* In this we go through the unsupervised approach by applying the Kmeans, and then we find silhouette score and then scatter plotting plotting the graph to show the required results.

### PARAMETERS:
We don’t have much parameters in these all we got is the dataset parameter which is retrieved using pandas and will be using that throughout the program to apply operations.

## Question 3:
### OBJECTIVE:
Write a program in which we take an Input file, and use a  simple approach to summarize the text file and apply some NLP techniques on it.

### APPROACH:
* We save the data given in the link into a file named data_set.txt and take it as input.
* After that we apply the tokenization and lemmatization on the data.
* After that we find all the trigrams for the words.
* Then we extract the top 10 most repeated trigrams using the wordFreq function.
* In the last part, we find all sentences with most repeated trigrams, concatenate them into an
array and then print the result.

## Question 4:
### OBJECTIVE:
Apply multiple regression on any data set. Evaluate the model using RMSE and R2 and also report any improvement before and after the EDA.

### APPROACH:
* First we select a dataset of our choice. In this question we are using the “advertising.csv” data set.
* We clean the data using the EDA techniques like removing the null values etc.
* We divide the data into train data and test data.
* After that we evaluate the model using the mean_squared_error and r2 score.
* After that we compare the results.

### RESULT:
After comparing the data before and after EDA we find that there was no noticeable change in the mean_squared_error and r2 score.

## CODE SNIPPETS:
### Question 1:
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_1_1.PNG)

![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_1_2.PNG)

### Question 2(a):
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_2_a_code.PNG)

### Question 2(b):
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_2_b_code.PNG)

### Question 3:
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_3_code_1.PNG)
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_3_code_2.PNG)
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_3_code_3.PNG)

### Question 4:
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_4_code1.PNG)
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_4_code2.PNG)

## OUTPUT:
### Question 1:
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task1_output.PNG)

### Question 2(a):
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_2_a_output.PNG)

### Question 2(b):
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_2_b_output.PNG)
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_2_b_output_graph.PNG)
### Question 3:
### Tokenization & Lemmatization:
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_3_output_lemmatization.PNG)

### Trigrams & concatenated Sentences:
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_3%20_output_trigrams.PNG)

### Question 4:
![](https://github.com/VineethDvv/Python-Lab-2/blob/master/lab2%20screenshots/task_4_result.PNG)

