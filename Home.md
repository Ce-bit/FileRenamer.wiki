# **Welcome to FileRenamer!**

The purpose of this project is to build a solution that accepts a csv (comma separated value) file and a collection of marked up assignment files
named according to the convention - randomMyElearningCode1-
randomMyElearningCode2_Name1_Name2_studentOriginalFilename_randomMyElearningCode3
_randomMyElearningCode4.pdf. 

The app produces a collection of renamed assignment files that would be accepted by
myElearning for upload. I.e. conforming to the convention - Name1 Name2_CCCCCC_assignsubmission_file_NNNNNN.pdf


_Scope:_

_scope goes here_


**Team Members:**

Aleksi Olivier

Jamal Ali

Javan Pierre

Jardel Davis




***



- **Here are our Use Cases:**

`Use Case 1: View Missing Submissions

    Actor: Lecturer

    Target: Students that did not hand in a submission

    Major: Reading the CSV file
    
    Basic Flow: Lecturer manually creates a csv file containing the names and IDs of all students in the class. He places the csv file, along with existing student submission files, into the FileRenamer package. He then runs the app and the full names of students that did not submit an assignment are written to             MissingList.txt. The number of missing files is also printed to the screen.

Use Case 2: Flag Invalid File Names

    Actor: Lecturer

    Target: Students that did not include their ID and name in the submission filename

    Major Operations: Search CSV file for ID patterns and compare to submissions
    
    Basic Flow: Lecturer manually places student submission files and csv file into the FileRenamer package, and then runs the app. Any submission file that did not include a valid ID number surrounded by underscores in printed to the screen.

Use Case 3: Upload feedback files

    Actor: Lecturer

    Target: Students that require feedback
    
    Major Operations: File renaming
    
    Basic Flow: Lecturer downloads submission files from myeLearning and adds feedback documentation. They then place the feedback pdf files into the FileRenamer package, along with a csv file containing the names and IDs of all students in the class. He then runs the app which renames the files according to a convention compatible with the myeLearning upload system.`

***


- Design: Design patterns used, Conformance to SOLID, 
- **Class Diagram**: ![](https://imgur.com/0XFY6sB)

***

## - How to run:

Setup is easy and quick. You will need:
* PDF files to be renamed
* CSV database

1. Insert your pdf files + CSV into \src\main\java\com\school\renamer\filesToRename
2. Run FileFixer.java

All valid files that have been renamed have been sent to \src\main\java\com\school\renamer\filesToRename\renamedFiles

Based on the CSV database, student names that were not found in any PDF's were written to MissingList.txt

***



- Testing and Evaluation: Test Cases and Suites, Demo video link