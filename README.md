# 🎬 Netflix Movies & TV Shows Analysis
This project performs Exploratory Data Analysis (EDA) on the Netflix Movies & TV Shows dataset using Python (NumPy, Pandas, Matplotlib, and Seaborn).

---

# 📖 Overview
The Netflix Movies & TV Shows dataset contains information about content available on the platform, including genres, ratings, release years, countries, and content types. This project analyzes the dataset to identify content trends and extract meaningful business insights through data cleaning, exploratory data analysis, and visualization.

---

# 🎯 Problem Statement
The Netflix dataset contains information about thousands of titles available on the platform. The objectives of this project is to analyze the dataset and uncover meaningful patterns related to generes,popularity,ratigs,release trends, and other content characteristics through EDA.

This project aims to answer the follwing business questions:

- what is the most frequent genre of movies released on netflix.
- highest vote in vote average column
- which movie has the highest popularity ? what its genre?
- which movie has the lowest popularity ? what its genre?
- which movie has the most filmed seasons

---

# 📂 Dataset

**Dataset Name:** mymoviedb.csv
**Source:** Internet
**Rows:** 9,827
**Columns:** 9
**Description:** This dataset contains information about the Release_Date,Title,Overview of the movies,Popularity counts,	Vote_Count,Vote_Average,Original_Language,Genre,Poster_Ur

--- 

# 🛠 Tools & Technologies

- Python
- Pandas 
- Numpy
- Matplotlib
- Seaborn
- Vs code (.ipynb)

--- 

# Methods

### Data Cleaning

- Removed the unnecessary columns like Overview , poter_url and language
- Release date was in String type. I converted it into date_time format and extracted only year of release.

### Feature Engineering

- Categorized the `Vote_Average` column into rating categories to make movie ratings easier to interpret.
- Split movies with multiple genres into separate rows to enable accurate genre-wise analysis.

### Exploratry Data Analysis (EDA)

Performed exploratory analysis to identify:

- The most common movie genres.
- Movies with the highest audience votes.
- The most popular movies and their genres.
- Release years with the highest number of movie releases.


---

# 📌 Results & Conclusion


This project analyzed the Netflix Movies & TV Shows dataset using Exploratory Data Analysis (EDA) to understand movie trends and audience preferences. The analysis showed that **Drama** is the most common movie genre, with around **3,744** movies. Movies in the **Average** rating category received the highest number of audience votes.

The project also found that **Spider-Man: No Way Home** is the most popular movie in the dataset, while **United States vs. Billie Holiday** and **Threads** have the lowest popularity. In addition, **2021** had the highest number of movie releases, with more than **1,600** movies.

Overall, this project demonstrates how Python can be used to clean data, perform exploratory data analysis, create visualizations, and extract meaningful insights from a real-world movie dataset.


--- 

# ▶️ How to Run
Clone this repository.
Install the required libraries.
Open the Jupyter Notebook.
Run all cells.

---

# 👨‍💻 Author

Adarsh Pandey
Data Analyst
Email: workwithadarsh89@gmail.com

--- 