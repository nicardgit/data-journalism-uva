
# Analyzing AI and Data Training Job ads data on Remowork

## Overview

This project is a requirement for the Data Journalism course of the Erasmus Mundus MA Journalism Programme - Politics and Communication specialisation at the University of Amsterdam. It looks into AI and Data Training jobs listed on Remowork, a remote work marketplace.

## Repository contents

- `final_script.Rmd` — R Markdown file containing the analysis and code.
- `data/AI_jobs_clean.csv` — cleaned dataset containing 520 job listings.
- `data/jobs_table_2.csv` — dataset containing 1,200 job listings.
- `data/work_type.csv` — dataset containing summary of work types
- `data/salary_summary.csv` — dataset containing summary of average min and max salaries

The raw data was scraped from Remowork. 

## How to run the analysis

1. Download or clone this repository.
2. Open `final_script.Rmd` in RStudio.
3. Install the required packages once by running this in the R console:

   ```r
   install.packages(c(
     "httr2",
     "dplyr",
     "tidyverse",
     "rvest",
     "jsonlite",
     "plotly",
     "htmlwidgets", 
     "ggplot2",
   ))
   ```

## Methodology note:

In total, I was able to scrape 1440 job postings, but only 605 of them were explicitly labeled as  "AI and data training" jobs. After counting the distinct number of posts, I ended up with 520 listings used for the final analysis. 

## About me

My name is Nica Hanopol. I'm a journalist and graduate student at the University of Amsterdam. You can view my previous work here
https://sites.google.com/view/nica-rhiana-hanopol/journalism-portfolio

