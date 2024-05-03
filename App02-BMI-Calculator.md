# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.
For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered
![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)
## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children
## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
### UML Class Diagram (10 Marks)
![app 2 uml diagram](https://github.com/AsimN2002/CO453/assets/145754922/ea7d3d47-c97e-4975-8897-db47670b9603)


### UML Class Diagram
*The student should add a full class diagram here*

![app2 diagram screenshot](https://github.com/AsimN2002/CO453/assets/145754922/48abcfff-6175-4ca8-ad3b-ae3a160d21b3)


## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    
*Please replace this example console screen shot*    
  
![app 2 screenshot of test](https://github.com/AsimN2002/CO453/assets/145754922/985658ff-680f-4e5a-843a-e5da54d28d2a)

### Web Screen Shots 
*Please replace or remove these web example screen shots*    
   
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Min Normal Metric | height = 1.5, weight = 49.3 kg | BMI = 21.91 | BMI = 21.91 Normal weight  | Test Successful  |
| 02 | Underweight Imperial | Height = 6 feet, height = 7 inches, Weight = 9 stones, weight = 5 pounds | BMI = 14.76 | BMI = 14.76 Underweight  | Test Successful  |
| 03 | Max Underweight Metric | height = 1.90, weight = 44kg | BMI = 12.19 | BMI = 12.19 Underweight  | Test Successful  |
| 04 | Min Normal Imperial | Height = 5 feet, height = 15 inches, Weight = 11 stones, weight = 7 pounds | BMI = 20.12 | BMI = 20.12 Normal Weight  | Test Successful |
| 05 | Min Normal Metric | height = 1.7, weight = 65 kg | BMI = 22.49 | BMI = 22.49 Normal Weight  |Test Successful  |
| 06 | Max Normal Imperial | Height = 5 feet, height = 9 inches, Weight = 11 stones, weight = 0 pounds | BMI = 22.74 | BMI = 22.74 Normal Weight  |Test Successful  |
| 07 | Max Normal Metric | height = 1.77, weight = 62 kg | BMI = 19.79 | BMI = 19.79 Normal Weight  |Test Successful  |
| 08 | Min Overweight Metric | height = 1.6, weight = 70 kg | BMI = 27.34 | BMI = 27.34 Overweight  |Test Successful  |
| 09 | Min Overweight Imperial | Height = 5 feet, Height = 2 inches, Weight = 10 stones, weight = 1pounds | BMI = 25.79 | BMI = 25.79 Overweight  |Test Successful  |
| 10 | Max Overweight Imperial | Height = 6 feet, Height = 6 inches, Weight = 15 Stones, Weight = 10 pounds | BMI = 25.42 | BMI = 25.42 Overweight  | Test Successful |
| 11 | Max Overweight Imperial | Height = 5 feet, Height = 5 inches, Weight = 11 Stones, Weight = 1pounds | BMI = 25.79 | BMI = 25.79 Overweight  | Test Successful |
| 12 | Max Overweight Metric | height = 1.6, weight = 78 kg | BMI = 30.47 | BMI = 30.47 Obese | Test Successful |
| 13 | Min Obese Class1 Imperial | Height = 4 feet, Height = 9 Inches, Weight = 12 Stones, Weight = 4 Pounds | BMI = 37.22 | BMI = 37.22 Obese  |Test Successful  |
| 14 | Min Obese Cl1 Metric | height = 1.4, weight = 80.2 kg | BMI = 40.92 | BMI = 40.92 Obese  |Test Successful  |
| 15 | Max Obese Cl1 Imperial | Height = 5 feet, height = 9 inches, weight = 18 stones, Weight = 7 pounds | BMI = 38.25 | BMI = 38.25 Obese  |Test Successful  |
| 16 | Max Obese Cl1 Metric | height = 1.6, weight = 89 kg | BMI = 34.77 | BMI = 34.77 Obese  |Test Successful  |
| 17 | Min Obese Cl2 Imperial | Height = 5 feet, height= 1 inches, weight = 15 stones, Weight = 14 pounds| BMI = 42.32 |BMI = 42.32 Obese  |Test Successful  |
| 18 | Min Obese Cl2 Metric | height = 1.423, weight = 81kg | BMI = 40.00 | BMI = 40.00 Obese  |Test Successful  |
| 19 | Underweight max | height = 1.5, weight = 85 kg | BMI = 37.78 | BMI = 37.78 Obese  |Test Successful  |
| 20 | Max Obese Cl2 Metric | height = 1.6, weight = 88 kg | BMI = 34.37 | BMI = 34.37 Obese  |Test Successful  |
| 21 | Max Obese Cl3 Imperial | Height = 5 feet, height = 9 inches, weight - 17 stones, Weight = 20 pounds | BMI = 38.10 | BMI = 38.10 Obese |Test Successful  |
| 22 | Min Obese Cl3 Metric | height = 1.625, weight = 100kg | BMI = 37.87 | BMI = 37.87 Obese  |Test Successful  |
| 23 | Min Obese Cl3 Imperial | Height = 5 feet, Height = 2 inches, Weight = 15 stones, Weight = 35 pounds | BMI = 44.81 |BMI = 44.81 Obese  |Test Successful  |
| 24 | Max Obese Cl3 Metric | height = 1.6, weight = 120 kg | BMI = 46.87 | BMI = 46.87 Obese  |Test Successful  |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*

Performance as of right now: The application satisfies the initial set of requirements and provides the fundamental features needed for health tracking.

Visualization: The program is devoid of graphical elements that would enable users to see their development over time. Such visual aids would improve user participation and offer lucid insights into their health patterns.

Goal-setting: As of right now, there isn't a tool that lets users make and monitor their own health-related objectives. By providing consumers with clear goals to strive for, this may be implemented and greatly improve the user experience.

User Profiles and Data Saving: The app's usefulness for numerous users and long-term tracking is limited by the lack of user profiles and a data saving option. Allowing users to create individualized profiles and store and examine historical data could improve the app's ability to support ongoing health management.

Customization Options: At the moment, users are unable to alter BMI categories or other health indicators in accordance with their own or particular medical professionals' recommendations. Offering customization choices would improve the app's relevance and personalization by increasing its ability to adjust to the needs of specific users.

Real-Time Calculations: Including real-time calculation tools that update as the user types will increase functionality and user interaction, making the app more responsive and dynamic. This is especially true for web-based apps.

In conclusion, the app satisfies the necessary needs, but it may be improved significantly in terms of customization, interactive elements, and presentation to become a more complete tool for managing and tracking health.
