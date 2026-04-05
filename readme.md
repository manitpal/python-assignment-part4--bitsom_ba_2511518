# Student Performance Analysis & Prediction  
**Assignment Part 4  Data Visualization & Machine Learning**

---

## Project Description
In this project, I worked with a small dataset of student scores to understand their performance and predict whether a student will pass or fail.

I used:
- **Pandas** for data analysis  
- **Matplotlib** and **Seaborn** for visualization  
- **Scikit-learn** to build a prediction model  

The goal was to go step-by-step from raw data  insights  prediction.

---

##  Files Included
- `part4_visualization_ml.ipynb`  Main notebook with all code and outputs  
- `students.csv`  Dataset used  
- `plot1_bar.png`  `plot5_line.png`  Matplotlib graphs  
- `plot6_seaborn_bar.png`, `plot7_seaborn_scatter.png`  Seaborn graphs  
- `plot8_feature_importance.png`  Model feature importance chart  

---

##  Task 1: Data Exploration
First, I loaded the dataset and checked:
- First few rows using `.head()`
- Shape and data types
- Summary statistics using `.describe()`

I also:
- Counted how many students passed and failed  
- Calculated average subject scores for both groups  
- Found the student with the highest overall average  

To do that, I created a temporary average column across all subjects.

---

##  Task 2: Matplotlib Visualizations
I created 5 different plots:

1. **Bar Chart**  Average score for each subject  
2. **Histogram**  Distribution of math scores with mean line  
3. **Scatter Plot**  Study hours vs average score (Pass vs Fail)  
4. **Box Plot**  Attendance comparison (Pass vs Fail)  
5. **Line Plot**  Math and Science scores for each student  

These plots helped in understanding patterns like:
- Students who study more tend to score higher  
- Attendance also affects performance  

---

##  Task 3: Seaborn Visualizations
I created 2 plots using Seaborn:

- Bar plot comparing math and science scores (Pass vs Fail)  
- Scatter plot with regression lines for attendance vs performance  

### My Observation:
Seaborn was easier for statistical plots and grouping data.  
Matplotlib required more manual work but gave better control over customization.

---

##  Task 4: Machine Learning Model
I built a **Logistic Regression model** to predict pass/fail.

### Steps:
1. Selected features (scores, attendance, study hours)  
2. Split data into training and testing sets (80/20)  
3. Scaled features using `StandardScaler`  
4. Trained the model  

### Results:
- Printed training and test accuracy  
- Compared predicted vs actual results for test students  

---

##  Feature Importance
I used model coefficients to see which features matter most.

- Positive values  increase chance of passing  
- Negative values  increase chance of failing  

This was plotted using a horizontal bar chart.

---

##  Bonus: New Student Prediction
I tested the model on a new student example and printed:
- Prediction (Pass/Fail)  
- Probability score  

---

##  How to Run

1. Install required libraries:
pip install pandas matplotlib seaborn scikit-learn


2. Open the notebook:

jupyter notebook part4_visualization_ml.ipynb


3. Run all cells

---

##  Conclusion
Even with a small dataset, some clear patterns were visible:
- Higher **study hours**  better scores  
- Better **attendance**  higher chance of passing  

The model is simple but shows how real-world prediction systems work.

---