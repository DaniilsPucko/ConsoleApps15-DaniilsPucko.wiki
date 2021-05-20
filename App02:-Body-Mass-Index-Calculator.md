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
<img src="https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/blob/master/ConsoleAppProject/Images/App02_ClassDiagram.PNG">


## Testing
### Console Screen Shots (12 Marks)
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups  

### Screenshots
<img src="https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/blob/master/ConsoleAppProject/Images/App02_Application.PNG">
<img src="https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/blob/master/ConsoleAppProject/Images/App02_Application2.PNG">
<img src="https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/blob/master/ConsoleAppProject/Images/App02_Application3.PNG">


### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight max test(metric)| Height = 157,4; Weight = 45,5| You are underweight| You are underweight (BMI = 18)| ok | 
| 02 | Underweight max test (imperial)| Height = 5,2; Weight = 100| You are underweight| You are underweight (BMI = 18)| ok | 
| 03 | Underweight min test(metric)| Height = 193; Weight = 45,5| You are underweight| You are underweight (BMI = 12)| ok | 
| 04 | Underweight min test(imperial)| Height = 6,4; Weight = 100| You are underweight | You are underweight (BMI = 12)| ok | 
| 05 | Healthy min test(metric)| Height = 152,4; Weight = 45,5| Your weight status is normal| Your weight status is normal (BMI = 19)| ok | 
| 06 | Healthy min test(imperial)| Height = 5,0; Weight = 100| Your weight status is normal| Your weight status is normal (BMI = 19)| ok | 
| 07 | Healthy max test (metric)| Height = 193; Weight = 90,9| Your weight status is normal| Your weight status is normal (BMI = 24)| ok | 
| 08 | Healthy max test (imperial)| Height = 6,4; Weight = 200| Your weight status is normal| Your weight status is normal (BMI = 24)| ok | 
| 09 | Overweight min test(metric)| Height = 152,4; Weight = 59,1| Yoo are overweight| Yoo are overweight (BMI = 25)| ok | 
| 10 | Overweight min test(imperial)| Height = 5,0; Weight = 130;| Yoo are overweight| Yoo are overweight (BMI = 25)| ok | 
| 11 | Overweight max test(metric)| Height = 182,8; Weight = 97,7;| Yoo are overweight| Yoo are overweight (BMI = 29)| ok | 
| 12 | Overweight max test(imperial)| Height = 6,0; Weight = 215;| Yoo are overweight| Yoo are overweight (BMI = 29)| ok | 
| 13 | Obese Class 1 min test(metric)| Height = 152,4; Weight = 70,5 ;| Your weight status is Obese Class 1| Your weight status is Obese Class 1 (BMI = 30)| ok | 
| 14 | Obese Class 1 min test(imperial)| Height = 5,0; Weight = 155;| Your weight status is Obese Class 1| Your weight status is Obese Class 1 (BMI = 30)| ok | 
| 15 | Obese Class 1 max test(metric)| Height = 152,4; Weight = 79,5;| Your weight status is Obese Class 1| Your weight status is Obese Class 1 (BMI = 34)| ok | 
| 16 | Obese Class 1 max test(imperial)| Height = 5,0; Weight = 175;| Your weight status is Obese Class 1| Your weight status is Obese Class 1 (BMI = 34)| ok | 
| 17 | Obese Class 2 min test(metric)| Height = 152,4; Weight = 81,8;| Your weight status is Obese Class 2| Your weight status is Obese Class 2 (BMI = 35)| ok | 
| 18 | Obese Class 2 min test(imperial)| Height = 5,0; Weight = 180;| Your weight status is Obese Class 2| Your weight status is Obese Class 2 (BMI = 35)| ok | 
| 19 | Obese Class 2 max test(metric)| Height = 152,4; Weight = 90,9;| Your weight status is Obese Class 2| Your weight status is Obese Class 2 (BMI = 39)| ok | 
| 20 | Obese Class 2 max test(imperial)| Height = 5,0; Weight = 200;| Your weight status is Obese Class 2| Your weight status is Obese Class 2 (BMI = 39) | ok | 
| 21 | Obese Class 3 min test(metric)| Height = 152,4; Weight = 93,2;| Your weight status is Obese Class 3| Your weight status is Obese Class 3 (BMI = 40)| ok | 
| 22 | Obese Class 3 min test(imperial)| Height = 5,0; Weight = 205;| Your weight status is Obese Class 3| Your weight status is Obese Class 3 (BMI = 40)| ok | 
| 23 | Obese Class 3 max test(metric)| Height = 152,4; Weight = 97,7;| Your weight status is Obese Class 3| Your weight status is Obese Class 3 (BMI = 42)| ok | 
| 24 | Obese Class 3 max test(imperial)| Height = 5,0; Weight = 215;| Your weight status is Obese Class 3| Your weight status is Obese Class 3 (BMI = 42)| ok | 
    
*## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Extension - add web user interface.
2. Extension - add the converter to BMI, so user will see his data converted to another unit system.
3. Extension - add advice for overweight and obese groups on how to change their BMI.
4. Limitation - console interface - user has to type data instead of choosing it.
5. Extension - add database for users, so they can save their BMI and look at changes after time.