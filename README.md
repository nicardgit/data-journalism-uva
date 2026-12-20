# Overview
This project is a requirement for the Data Journalism course of the Erasmus Mundus MA Journalism Programme - Politics and Communication specialisation at the University of Amsterdam. It is an investigation of the AI and Data Training jobs listed on Remowork, a remote work marketplace.

# Table of contents
## R Code. 
The file final_script.Rmd is the R markdown that contains all the codes used for this project. 

### Packages used.

install.packages("httr2")

install.packages("tidyverse")

install.packages("rvest")

install.packages("jsonlite")

install.packages(c("plotly", "htmlwidgets"))

install.packages("ggplot2")

library(dplyr) 

library(jsonlite) # reading JSON

library(httr2) # sending requests to APIs

library(rvest) # reading web pages

library(tidyverse) # data wrangling, also loads lubridate (dates) and stringr (text)

library(plotly)

library(htmlwidgets)

library(ggplot2)

#### params only exists when you Knit. This line lets you run chunks one by one too.
if (!exists("params")) params = list(live = TRUE)

## Datasets.
You will find three datasets:

1. AI_jobs_clean.csv contains 605 AI and data training job listings scraped from Remowork.

2. jobs_table_complete.csv contains 1440 job listings scraped from Remowork. 

3. jobs_table_2.csv contains 1200 job listings scraped from Remowork.

## Visualization. 
The data visualization uploaded here was for experimental purposes only. It was not used in the final output.

### Brief introduction
My name is Nica Hanopol, a journalist and graduate student at the University of Amsterdam. You can view my previous work here.
