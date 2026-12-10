# Methodology

This will describe the process in which I was able to think, analyze, and correct any mistakes I had during the coding process.

## Data Source

I obtained my data through the astronuats.csv file found in the CORGIS Datasets Project on GitHub
Link to the datasets: [CORGIS Datasets](https://corgis-edu.github.io/corgis/csv/)

## Data Preperation/Cleaning

I did not have to modify the current data that was already present in the dataframe, however I did have to add new columns and data as well as modify that data because it wasn't in line with what I needed out of it. For example, a new data set that I needed was to answer the question: 'How does a single mission in an astronauts career compare to their lifetime mission duration?'. I named the new data set Overall.Mission.Duration.Percentage and I created it by dividing the column which contained the length in hours of a single mission, by the column which contained the length in hours of a lifetime of missions. This did work, however it displayed far more decimal places than I wanted. In order to make it look cleaner, I used the // 100 operator to make sure the output was a whole number. I also added a new column to determine an astronaut's age at the time of a mission. I did this by subtracting the column which contained the data for what year the mission took place by the column which contained the data of the astronaut's birth year. Other than that, I utilized Pandas and Matplotlib quite often in order to analyze all of the data I needed. I used it to give me the number of rows and columns in the dataset, the first five rows, the year containig the most missions, the average mission duration, and so on.

## Assumptions

The one thing I made an assumption on was the unit in which the length of missions was measured. I assumed that it was measured in hours and concluded that it was after comparing the length of the mission in the data set, to the length of the mission that was given to me via web search.

## Limitations

With the assumption that the length of missions was measured in hours, I created a scatterplot of the mission time contribution to an astronauts' total career mission time as a perecentage. However, there were outliers that were well above 100% which obviously does not make sense. I went back to check my math and code only to conclude that I believed to have done it correctly which left me to believe that somewhere in the data, the time measurement had switched up as a mistake. With that in mind, I did the only thing I could think to do which is removing the outliers from my scatterplot.