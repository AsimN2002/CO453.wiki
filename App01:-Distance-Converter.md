# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*

![JourneyMap-Page-3 drawio](https://github.com/AsimN2002/CO453/assets/145754922/e9a1d6ac-7a47-4586-bfbd-1e693bf00fa8)

### Class Diagram
*The student should add a Class diagram of their completed App01 here*

![image](https://github.com/AsimN2002/CO453/assets/145754922/95f19ed9-826c-4bb7-8bae-c7ff181e123d)


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![1st screenshot](https://github.com/AsimN2002/CO453/assets/145754922/60427b41-76fc-4c82-a1c8-5c1c278aa12e)

### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

![2nd screenshot](https://github.com/AsimN2002/CO453/assets/145754922/dcc54e9a-4e59-4ea1-9b0d-2a4354923aac)

### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![3rd screenshot](https://github.com/AsimN2002/CO453/assets/145754922/97ecf468-c6a3-4d5d-8245-ab072d2d85b3)

### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![test run screenshot](https://github.com/AsimN2002/CO453/assets/145754922/5290d6d6-5290-43a7-bac9-993dd45bd797)


*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 5.0  | 26400  | 26400  |Test was successful |
| 02 | Feet to Miles | feet = 6500 | 1.23 | 1.23  | Test was successful |
| 03 | Miles to Metres | metres = 2.0 | 3218.68  | 3218.68  | Test was successful |
| 04 | Metres to Miles | metres = 2500.55 | 1.55 | 1.55  | Test was successful |
| 05 | Metres to Feet | metres = 3.0 | 9.84 | 9.84  | Test was successful |
| 06 | Feet to Metres | feet = 5.45  | 1.66 | 1.66  | Test was successful |
| 07 | Metres to Miles | metres= 3500 | 2.17 | 2.17  | Test was successful |
| 08 | Metres to Feet | metres=4.0 | 13.12 | 13.12  | Test was successful |
| 09 | Feet to Miles | feet = 7000 | 1.33 | 1.33  | Test was successful |
| 10 | Miles to Feet | miles= 3.1 | 4988.95 | 4988.95  | Test was successful |
| 11 | Feet to Metres | feet = 3.5 | 1.07 | 1.07  | Test was successful |
| 12 | Feet to Metres | feet = 5.0 | 1.52 | 1.52  | Test was successful |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 3.0m | Error Message & repeat|  invalid entry & repeat  | test has worked |
| 02 | Invalid distance | miles = -40 | Error Message & repeat | invalid entry & repeat  | test has worked |
| 03 | Invalid unit choice | choice = 35 | Error Message & & repeat | invalid entry & repeat  | test has worked |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*

Restricted Unit Options: The user's options are limited as there are currently just three units supported by the application. Adding more units to this, such as yards, kilometers, and inches, would improve the app's usefulness.

Absence of Conversion History: A feature that records users' conversion histories would be helpful. This would improve the user experience by enabling them to refer to previous conversions without having to do the conversion again.

Custom Conversion Inputs: Custom unit conversions are needed in order to enable users to customize the tool to meet more specialized requirements.

Experience and User Interface: The program might be more user-friendly and has a weak user interface. One way to improve the tool's usability would be to enable users to go back to prior steps without having to restart the application.

Single Conversion constraint: One could argue that the system's ability to manage just one conversion at a time is a constraint. For users working with different units, it could be more effective to allow numerous concurrent conversions.

Web Version Availability: Although the program satisfies the criteria for having a web version, more enhancements to the online interface may draw and keep users.

Rounding Options: Adding the ability to round the results would give users a more accurate and personalized converting experience.

In conclusion, even though the app satisfies the minimum standards, it may be much improved to better satisfy the demands of its users in the areas of unit variety, user experience, functionality, and interface design.
