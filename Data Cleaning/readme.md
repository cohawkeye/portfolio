Halloween Candy Data Cleaning Project
📌 Overview

This project focuses on cleaning, transforming, and preparing a dataset of Halloween candy for analysis. The goal is to demonstrate foundational data science skills in handling real-world, imperfect data. The notebook walks through identifying inconsistencies, resolving missing values, standardizing formats, and producing a clean dataset ready for exploration or modeling.

This project is part of my broader data science portfolio, showcasing proficiency in data wrangling using Python and pandas—one of the most critical skills for any data professional.

🧭 Objectives

✔️ Import and inspect raw candy data
✔️ Identify missing, inconsistent, or duplicate values
✔️ Standardize column names and data types
✔️ Clean categorical and numeric fields
✔️ Create derived columns for improved usability
✔️ Export a cleaned version of the dataset

By the end, the messy dataset is transformed into a structured, analysis-ready form.

🗂 Dataset

The raw dataset (candy.csv) contains information about various types of Halloween candy, including:

Candy name

Brand

Sugar content

Chocolate content

Price / Cost

Popularity ratings

Flavor profile (e.g., fruity, chocolate, sour)

The original data contained issues such as inconsistent capitalization, null entries, mixed data types, and redundant categories—ideal conditions to demonstrate real cleaning work.

🛠️ Tools & Technologies
Tool	Purpose
Python	Primary programming language
pandas	Data cleaning, transformation, and export
Jupyter Notebook	Workflow transparency and documentation
🔍 Key Data Cleaning Steps
🧹 1. Standardized Columns

Converted names to snake_case

Fixed inconsistent category labels (e.g., "Chocolate" vs. "chocolate")

🧪 2. Handled Missing Data

Identified null counts

Imputed or removed incomplete entries based on context

🔁 3. Corrected Data Types

Converted price and numeric ratings from strings to numeric types

🔧 4. Feature Engineering

Added new variables such as cost_per_ounce or is_chocolate for richer analysis

📤 5. Exported Clean Dataset

Final dataset saved as candy_cleaned.csv

📈 What You Can Do With the Clean Data

The cleaned dataset is ready for:

Exploratory data analysis

Ranking candies by cost, sugar, or popularity

Machine learning clustering (e.g., sweet vs chocolate profiles)

Visualizations of Halloween candy trends

Market segmentation or brand comparisons

📄 Repository Structure
📁 halloween-candy-cleaning/
│
├── candy.csv                  # Raw dataset
├── candy_cleaned.csv          # Cleaned dataset (output)
├── Portfolio-Halloween-Candy.ipynb   # Data cleaning workflow notebook
└── README.md                  # You're reading it!

🏁 Takeaways

This project demonstrates my ability to:

Work with messy, real-world data

Document data transformation steps clearly

Make datasets reproducible and analysis-ready

Apply industry-standard pandas workflows

Data cleaning is the silent engine behind every successful AI and analytics pipeline — and this project shows I can build it.
