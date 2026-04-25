# StudentEnrollmentSystem
Hi! Sir this is my Java project. It is a simple CRUD application that lets you manage students, courses, and their enrollments. I built this using Java Swing for the design and MySQL for the database.

What my app does
Main Menu: I added a main dashboard with a background image so it is easy to open the different windows.

Student Management: You can add new students, view a list of everyone, update their details, and delete them.

Course Management: You can add, view, update, and delete courses and their credits.

Enrollment Management: You can pick a student and a course from dropdown menus to enroll them. You can also view all enrollments or delete them.

What I used to build this
Java

• Java Swing (for the GUI)

• Apache NetBeans (to write the code)

• MySQL Workbench (for the database)

• MySQL Connector/J 9.6.0 (to connect my Java code to my database)

How to run my project:
If you want to test my code, here are the steps to make it work on your computer:

1. Set up the Database
First, open MySQL Workbench and connect to your local server. Open the database_setup.sql file I included in this folder and run all the code inside it. This will automatically create the enrollment_db database and the three tables I used.

2. Open in NetBeans and add the Driver
Download and open the project zip folder using NetBeans. Before you run anything, you need to add the MySQL driver. Go to the Projects tab on the left, right-click the Libraries folder, click Add JAR/Folder, and select the mysql-connector-j-9.6.0.jar file.

3. Update the Database Password
Open my DatabaseConnection.java file. Look for the PASSWORD variable and change it to your own MySQL root password. If you skip this, the app will give an error and won't connect.

4. Run the Main Menu
To start the app, don't run the individual windows. Just right-click on the MainMenuWindow.java file and click Run File. The main dashboard will open up and you can click the buttons to test everything.

(Note: If the background image on the main menu doesn't show up, try clicking the "Clean and Build" button at the top of NetBeans first).

Files inside this folder
• MainMenuWindow.java - The starting point of my app.

• StudentManagementWindow.java - Code for the student window.

• CourseManagementWindow.java - Code for the course window.

• EnrollmentManagementWindow.java - Code for the enrollment window.

• DatabaseConnection.java - The code that connects to MySQL.

• BackgroundPanel.java - A small file I made to make the background image work.

•database_setup.sql - The code to create my database and tables.
