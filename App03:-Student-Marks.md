# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
<img src="https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/blob/master/ConsoleAppProject/Images/App03_UseCaseDiagram.png">

### UML: Class Diagram (16 Marks)
<img src="https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/blob/master/ConsoleAppProject/Images/App03_ClassDiagram.PNG">

## Testing
### Example Screen Shots (36 Marks)

<img src="https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/blob/master/ConsoleAppProject/Images/App03_InsertMarks.PNG">
<img src="https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/blob/master/ConsoleAppProject/Images/App03_PrintMarks.PNG">
<img src="https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/blob/master/ConsoleAppProject/Images/App03_CalculateGrades.PNG">

### BlackBox Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 1 | First Class max | Daniel Mark = 100 | Grade = A, First Class | Grade = A, First Class | ok |
| 2 | First Class min | Daniel Mark = 70  | Grade = A, First Class | Grade = A, First Class | ok |
| 3 | Upper Second class max| Daniel Mark = 69| Grade = B, Upper second class | Grade = B, Upper second class | ok |
| 4 | Upper Second class min | Daniel Mark = 60| Grade = B, Upper second class | Grade = B, Upper second class | ok |
| 5 | Lower Second class max| Daniel Mark = 59| Grade = C, Lower Second class | Grade = C, Lower Second class | ok |
| 6 | Lower Second class min | Daniel Mark = 50| Grade = C, Lower Second class | Grade = C, Lower Second class | ok |
| 7 | Third Class max| Daniel Mark = 49  | Grade = D, Third Class | Grade = D, Third Class | ok |
| 8 | Third Class min | Daniel Mark = 40  | Grade = D, Third Class | Grade = D, Third Class | ok |
| 9 | Fail max| Daniel Mark = 39 | Grade = F, Fail | Grade = F, Fail | ok |
| 10 | Fail min | Daniel Mark = 0  | Grade = F, Fail | Grade = F, Fail | ok |


## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Extension - add web user interface
2. Extension - add database - save data about students.
3. Limitation - console user interface.
4. Extension - add functionality - example: marks for particular modules or subjects.
5. Extension - divide groups of students for user convienience