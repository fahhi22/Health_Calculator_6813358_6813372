# Health_Calculator_6813358_6813372

## 📊 Health & Fitness Calculator (Gradio App)
This is a comprehensive, interactive web application built with Gradio, designed to help users calculate key health metrics and track their daily calorie intake.

The application is split into three main tabs:

**BMI Calculator:** Calculates Body Mass Index and tracks history.

**Daily Metabolic Rate Calculator:** Calculates Basal Metabolic Rate (BMR) and Total Daily Energy Expenditure (TDEE).

**Food Tracker:** Allows logging of daily food and compares intake against the calculated TDEE.

## 🚀 Features
**Body Mass Index (BMI):** Calculate BMI using metric (cm/kg) or imperial (inches/lbs) units.

**BMI History Plot:** Visualizes BMI trends over time with color-coded markers for different categories (Underweight, Normal, Overweight, Obese).

**Basal Metabolic Rate (BMR):** Calculates the calories burned at rest using the Harris-Benedict equation, requiring DOB, gender, height, and weight.

**Total Daily Energy Expenditure (TDEE):** Calculates estimated daily calorie needs based on BMR and activity level.

**Goal Calorie Recommendations:** Provides customized daily calorie targets for weight loss (TDEE - 500), maintenance, and weight gain (TDEE + 500).

**Calorie Logging:** Easily add common foods or manually enter custom food and calorie amounts.

**TDEE Comparison:** Automatically compares the logged daily calorie total against the calculated TDEE.

**Daily Calorie Plot:** Visualizes the current day's calorie intake against the TDEE target line.

## 🛠️ Installation and Setup
This application is built entirely in Python using the Gradio, Pandas, and Matplotlib libraries.

**Prerequisites**
Python 3.7+

## Steps to Run
**Install Dependencies:**
You will need to install the required Python packages.
```bash
pip install gradio pandas matplotlib
```

**Save the Code:**
Save the provided Python code (from the Jupyter Notebook cells) into a single file named health_calculator.py.

**Run the Application:**
Execute the Python script from your terminal:
```bash
python health_calculator.py
```

**Access the Interface:**
The application will launch and provide a local and a public URL in your terminal. Open the local URL (usually http://127.0.0.1:7860) in your web browser.

## 📖 How to Use
**1. BMI Calculator**
Use this tab to quickly assess your Body Mass Index (BMI).

1. Enter your Height and select the corresponding Height Unit (cm or inches).

2. Enter your Weight and select the corresponding Weight Unit (kg or lbs).

3. Click the "Calculate BMI" button.

4. The result will display your numerical BMI, the Category (e.g., Normal weight), and an updated BMI Over Time plot showing your historical entries.

**2. Daily Metabolic Rate Calculator**
This tab calculates your estimated daily calorie needs for different goals.

1. Input your Date of Birth in the format DD-MM-YYYY (e.g., 15-10-1990).

2. Select your Activity Level from the dropdown (this is crucial for an accurate TDEE).

3. Select your Gender (Male/Female).

4. *Note*: Ensure you have entered your Height and Weight in the BMI Calculator tab first, as these values are automatically used here.

5. Click the "Calculate Metabolic Rate" button.

6. The outputs will show your BMR, TDEE, and recommended calories for Weight Loss, Maintenance, and Weight Gain.

**3. Food Tracker**
Use this tab to log your food intake and track your daily calorie count against your TDEE target.

1. *Important*: Run the Daily Metabolic Rate Calculator first to ensure the TDEE value is populated and available for comparison.

2. Log a Food:

- Option A (Common Food): Select a food item from the Select Common Food dropdown.

- Option B (Manual Entry): Enter the Food Name and Calories manually in the boxes below.

3. Click the "Add Food Entry" button.

4. The Daily Summary section will update, showing your Daily Calorie Total and a Comparison to TDEE.

5. The Daily Calories Intake plot will visualize your current day's total calories against your TDEE goal line (red dashed line).
   
