# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Console-BMI.jpg)    
### Web Screen Shots (12 Marks)
*Please replace these examples*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
## Testing: Black Box (48 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Output Heading | Run |Body Mass Index Calculator By Hassan Nisar | Body Mass Index Calculator By Hassan Nisar| All tests have been saved|
| 02 | Input Imperial | Please enter your choice 1 | Please enter your weight in pounds and Please enter your height in inches | Please enter your weight in pounds and Please enter your height in inches |All tests have been saved |
| 03 | Input Metric | Please enter your choice 2 | Please enter your weight in kg and Please enter your height in centimetres | Please enter your weight in kg and Please enter your height in centimetres |All tests have been saved |
| 04 | Calculate Metric | Metric has |  |   | |
| 05 | Calculate Imperial | Imperial has |  |  | |
| 06 | Output Metric | Metric is |  | | |
| 07 | Output Imperial | Imperial is | |  | |
| 08 | Allow choices | Run | Please enter your Choice | Please enter your Choice |Choose between Imperial and Metric |
| 09 | Input Stones | Stones = |  |  | |
| 10 | Input Pounds | Pounds = 158 | Calculates BMI | Your BMI index is 158 | |
| 11 | Input Feet | Feet = |  |  | |
| 12 | Input Inches | Inches = 67 | Calculates BMI | Your BMI index is 158 | |
| 13 | Input Kilograms | Kilograms = 72 | Calculates BMI | Your BMI index is 72 | All tests have been saved|
| 13 | Input Centimetres | Centimetres = 172 | Calculates BMI | Your BMI index is 72 |All tests have been saved |
| 13 | Input Meters | Meters =  |  |  | |
| 14 | Output BMI | Inputted Metric Values Kg = 72 and height = 172 | Your BMI index is | Your BMI index is 72 | All tests have been saved|

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Have Diagrams at the end to show the comparison between healthy individual and the individual itself.
2. Have a method that allows the user to see how much they need to lose or gain to reach their preferred BMI.
3. Allow the Data to be saved for medical purposes.
4. Allow the Data to be shared in more than one language.
5. Have methods so age can be inputted to show where an average individual of that age BMI should be at.