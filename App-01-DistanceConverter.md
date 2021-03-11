# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.     
6. A Mobile Phone App version of the converter
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/hnisar01/C0453/blob/master/ConsoleAppProject/Images/App01ClassDiagram.jpg)
This diagram was created in Visual Studio, but it is a feature that must be added during installation (Visual Studio Page).  The relationships (associations) must be added using the toolbox.  In doing that it adds more code to your classes.  Visual Paradigm is better.

## Console Testing: Screen Shots (16 Marks)
![Screen Shot](https://github.com/hnisar01/C0453/blob/master/ConsoleAppProject/Images/miles%20to%20feet1.JPG)
## Unit Testing (24 Marks)
![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*
## Web App Screen Shots (16 Marks)
*A screen shot of the Web App version of the distance converter should be placed here*
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 feet | All tests have been saved as screenshots in images  file. |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 feet |All tests have been saved as screenshots in images  file. |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1 miles | All tests have been saved as screenshots in images  file.|
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2 miles  |All tests have been saved as screenshots in images  file. |
| 05 | Miles to Metres | miles = 1.0 | 1609.34.... | 8 meters |All tests have been saved as screenshots in images  file. |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 8 meters| All tests have been saved as screenshots in images  file.|
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0.... | All tests have been saved as screenshots in images  file.|
| 08 | Metres to Miles | metres = 3218.69 | 2.0 | 8 meters |All tests have been saved as screenshots in images  file. |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 8 feet | All tests have been saved as screenshots in images  file.|
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 8 feet |All tests have been saved as screenshots in images  file. |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 0.99... = 1.0 | All tests have been saved as screenshots in images  file.|
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 1.99... = 2.0 |All tests have been saved as screenshots in images  file. |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | no error message and proceeds with next process but does not show what distances have been chosen | All tests have been saved as screenshots in images  file.|
| 02 | Invalid unit | choice = 55 | Error Message | no error message and proceeds with next process but does not show what distances have been chosen | All tests have been saved as screenshots in images  file.|
| 03 | Invalid number | choice = "miles" | Error Message |error message shown in code. input string was not correct format  |All tests have been saved as screenshots in images  file. |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Have more choices such as yards, inches kilometre
2. Could produce diagrams or images to show the comparing of the distances
3. Have a voice output.
4. Have a font size edit so visually impaired people can see more clearly
5. Have different colours of text for the different measurements
