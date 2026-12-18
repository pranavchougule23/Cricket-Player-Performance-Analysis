**Cricket Player Performance Analysis**

Overview
A data analysis project using Python to clean, transform, explore, and visualize cricket player statistics. The notebook works with a cricket dataset and derives career and batting-performance insights.

Objectives
- Prepare raw cricket statistics for analysis.
- Examine missing and duplicate values.
- Create useful player and career fields.
- Calculate summary statistics and compare player performance.
- Visualize batting strike rates and player statistics.

Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

Data
The notebook reads cricket-data.xls. Missing-value markers represented by - are interpreted as missing values.
Expected input file: cricket-data.xls (place it in the notebook's working directory, or update the file path in the notebook).

Main Analysis Steps
1. Load the dataset with Pandas.
2. Rename abbreviated columns, including Mat, NO, HS, Ave, BF, and SR.
3. Inspect missing values and fill selected missing values in Ball_Faced, Strike_Rate, and 0 with zero.
4. Check for duplicate rows.
5. Split Span into Start_Date and End_Date, then remove the original Span column.
6. Split the Player field into player name and country.
7. Clean symbols from selected numeric fields and convert them to numeric data types.
8. Create Career_Length by subtracting Start_Date from End_Date.
9. Calculate average career length, average strike rate for careers longer than 10 years, the number of players who started before 1960, and the highest innings score by country.
10. Create visualizations for strike-rate distribution, career length versus batting average by country, and the top 10 players by highest innings score.

How to Run
1. Install the required packages:pip install numpy pandas matplotlib seaborn
2. Put cricket-data.xls in the notebook's working directory.
3. Open cricket-player-performance-analysis.ipynb in Jupyter Notebook or JupyterLab.
4. Run the cells from top to bottom.
Depending on your Pandas installation, reading an .xls file may also require an Excel-reading engine such as xlrd.

Notes
- The notebook labels the HS field as Highest_Strike, but uses it as the highest innings score in its analysis.
- The career-length calculation is End_Date - Start_Date; it does not add one to the result.
- The notebook's results depend on the exact dataset supplied.
