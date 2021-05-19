# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period (will have to be minutes in the console app)
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
*to be inserted by the student*
### UML: Class Diagram (14 marks)
*to be replaced by the student*
![Class Diagram](https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Diagrams/App04_Classes.cd)
## Testing (18 marks)
1. https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Images/App04_BB1.JPG
2. https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Images/App04_BB2.JPG
3. https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Images/App04_BB3.JPG
4. https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Images/App04_BB4.JPG
5. https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Images/App04_BB5.JPG
6. https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Images/App04_BB6.JPG
7.1. https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Images/App04_BB7_1.JPG
7.2. https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Images/App04_BB7_2.JPG
8. https://github.com/DaniilsPucko/ConsoleApps15-DaniilsPucko/tree/master/ConsoleAppProject/Images/App04_BB8.JPG


### Black Box Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Message Post | Message post  | Added message post| Added message post| ok |
| 02 | Add Photo Post   | Photo Post    | Added photo post  | Added photo post  | ok |
| 03 | Display all posts| Display choice| Displays all posts| Displays all posts| ok |
| 04 | Display by time  | Displays by time | Displays all posts by time | Displays all posts by time| ok |
| 05 | Display by author| Author name   | Displays all post of the author | Displays all post of the author | ok |
| 06 | Remove post      | Remove post 3 | Removes post number 3| Removes post number 3 | ok |
| 07 | Add comment      | Add comment to post 1| Comment added| Comment added |  ok  |
| 08 | Like post        | Like post number 1 | Post liked | Post liked | ok |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement - Web user interface - for user convenience.
2. Extension - Database - to save all the posts even after shutting down the program.
3. Limitation - No database - all posts are lost after shutting down the program.
4. Improvement + Extension - Host - if web user interface already added, so the program is never being shut down.
5. Extension - Dislike the post - show likes and dislikes separately not in form of one counter.

