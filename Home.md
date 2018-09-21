**INTRODUCTION:**
This lab assignment familiarizes with the below concepts:
1.	Sets
2.	Lists
3.	Loops and conditional statements
4.	Object Oriented Concepts
5.	Web page Parsing
6.	Writing into files

**OBJECTIVE:**
These concepts are used in the below 5 tasks to provide solutions in the form of features.
•	To search in a string and find the first non-repeated character in the given string
•	Given two files, output the content of file 1 that is not in file2
•	Given a list of students attending Python class and a list of students attending Web Application class, we have to find the list of students who are attending Python class and not Web Application class.
•	To write a python program to create a hospital admission system
•	To download webpage that contains a table using request library and then parse the page using Beautifulsoup library. Save all the information to the table








**FEATURES:**
The features in each task are:
Task 1: Find First Non-Repeated Character in a String
The user provides a string when prompted for an input. The given string consists of characters which may be repeated or non-repeated. Our goal is to find the first non-repeated character among all the characters.

Task 2: Contents of file 1 that are not in file 2
In the given files file 1 and file 2 and prints:
The content/words in file 1 that are not present in file 2.  This is being written in to a new file.

Task 3: Find students attending Python but not Web Application
This task gives us two inputs. One is the list of students who are attending the Python class. 
The second input gives the list of students attending Web Application class.
Among the students, our aim is to find the students that are attending Python class but not Web Application class.

Task 4: Design a hospital admission system
The task is to design a hospital admission system that has the below features.
1.	Contains a book that allows to enter patient details
2.	Patient name, age and the disease symptoms can be entered.
3.	It is an admission system that stores the patient details sends it over to the nurse.
4.	The default nurse is assigned to each patient
5.	The doctor has the ability to change the nurse based on the patient’s disease.
6.	The nurse, clerk and doctor details are printed once the admission is taken.

Task 5: Download a webpage and parse the table in it
The goal of this task is to download a webpage that contains a table and then parse it using Beautifulsoup library. Save all the table data into a file
TOOLS:
PyCharm tool was used which uses Python 3 to execute the programs and get the output.

**INPUT AND OUTPUT:**
**Task 1: **
To find the first non-repeated character, the user provides a string as a input. This input is validated and the find the first non-repeated character is printed as output.

Here we use dictionary to store the count of each character. We increase the value once a value is repeated. At the end, the character with count 1 is displayed in the order of the characters given by the user.

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/1_Code.png)

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/1_Output.png)

Input: Deep data structure

Output: p

**Task 2:**
The task is remove the repeated content. The content present in file 1 is compared with the content in file 2 and then the non repeated content is written to new_file.txt.
File 2 is read word by word and added to a set.  Then file 1 is read word by word and if it is not present in the wordSet , then it is added to new_file.txt

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/2_Code.png)

Input: File 1

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/2_Input.png)

Input: File 2

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/2_Input_2.png)

Output:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/2_Output.png)

**Task 3:**
In this task, two inputs are given. First Input is a list of students attending Python class. 
Second input is a list of students attending Web Application class.

Traverse though the list of students in python class and then look if that student is not present in web app class. If not present, then add to the list. Finally, output the list

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/3_Code.png)

Input:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/3_Input.png)

Output:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/3_Output.png)

Task 4: 

The task is to build a hospital admission system that takes in patient details and assigns to a doctor, who can assign to a nurse and clerk to take care of the patient. The patient details are then saved to the system.

There are 5 classes in the hospital admission system which implements below OOPS concepts
1.	Each class has a constructor
2.	Uses private variables
3.	Uses static variables
4.	Uses super and self
5.	Uses multiple inheritance
6.	Has super and sub classes
7.	Implements most of the object oriented concepts

Patient Class:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/4_Patient.png)

Doctor class:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/4_Doctor.png)

Book Class:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/4_Book.png)

Nurse Class:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/4_Nurse.png)

Clerk Class:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/4_Clerk.png)

Output:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/4_Output.png)

**Task 5:**
The task takes the web page as input and outputs the table contents into a file.

Input : Web page with the below URL 
https://www.fantasypros.com/nfl/reports/leaders/qb.php?year=2015

Code:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/5_Code.PNG)

Output:
The contents of the table are written to the file in the below format:

![](https://github.com/Harshin1/Python-and-DL/blob/master/Labs/Lab%201/Screenshots/5_Output.png)
