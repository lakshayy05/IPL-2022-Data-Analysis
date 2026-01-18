# IPL 2022 Data Analysis 🏏

A comprehensive data analysis project exploring the 2022 season of the Indian Premier League (IPL). This notebook utilizes Python's data science stack to uncover trends in match outcomes, toss decisions, player performances, and venue statistics.

## 🚀 Project Overview

The goal of this project is to provide a statistical summary of IPL 2022, answering key questions about team dominance, the impact of the toss, and individual brilliance.

## 📊 Key Insights & Analysis

The notebook performs the following analyses:

* **Team Performance:**
    * Identified the most successful teams based on match wins.
    * Analyzed the distribution of matches won by **Runs** vs. **Wickets**.
* **Toss Analysis:**
    * **Toss Decision Trends:** Visualized the preference for Batting vs. Fielding.
    * **Toss Impact:** Calculated the percentage probability of winning the match after winning the toss.
* **Player Highlights:**
    * **Player of the Match:** Ranked the top 10 players with the most awards.
    * **Top Scorers:** Analyzed high scores to identify consistent batting performers.
    * **Bowling Figures:** Parsed complex bowling statistics (e.g., "4--20") to rank the top 10 bowling performances.
* **Venue Stats:**
    * Determined which stadiums hosted the most matches.
* **Record Breakers:**
    * Highest victory margin by runs.
    * Highest individual batting score of the season.
    * Best individual bowling figures.

## 🛠️ Tech Stack

* **Language:** Python 3.13.3
* **Libraries:**
    * `pandas` (Data Manipulation & Cleaning)
    * `numpy` (Numerical Operations)
    * `matplotlib` & `seaborn` (Data Visualization)

## 📂 Project Structure

1.  **Data Loading:** Imports the `IPL.csv` dataset.
2.  **Data Cleaning:** Checks for null values and examines dataset shape.
3.  **Exploratory Data Analysis (EDA):**
    * **Univariate Analysis:** Count plots for toss decisions and match results.
    * **Bivariate Analysis:** Bar plots connecting teams/players to their performance metrics.
4.  **Feature Engineering:** Custom lambda functions to extract wicket counts from bowling figure strings.

## 💻 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/LakshayGarg/IPL-2022-Analysis.git](https://github.com/LakshayGarg/IPL-2022-Analysis.git)
    ```
2.  **Install dependencies:**
    ```bash
    pip install pandas numpy matplotlib seaborn
    ```
3.  **Run the Notebook:**
    Open `IPL_Project.ipynb` in Jupyter Notebook or Google Colab.
    *(Note: Ensure `IPL.csv` is uploaded to the environment)*

## 👤 Author

**Lakshay Garg**
* [GitHub Profile](https://github.com/lakshayy05)

---
*This project demonstrates the use of data visualization to derive actionable insights from sports data.*
