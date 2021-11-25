# **Welcome to FileRenamer!**

The purpose of this project is to build a solution that accepts a csv (comma separated value) file and a collection of marked up assignment files
named according to the convention - randomMyElearningCode1-
randomMyElearningCode2_Name1_Name2_studentOriginalFilename_randomMyElearningCode3
_randomMyElearningCode4.pdf. 

The app produces a collection of renamed assignment files that would be accepted by
myElearning for upload. I.e. conforming to the convention - Name1 Name2_CCCCCC_assignsubmission_file_NNNNNN.pdf


## - _Scope:_

*Project Statement:*
The project is aimed to ensure file names conform to the MyElearning standard for upload. The
the project shall allow for minimal changes to the final application required to achieve the required
objectives.
Objective:
Development begins when the codebase is created for all files to be uploaded. All code will be
written in Java. The team will first analyze the design patterns to be adhered to for written code.
The design patterns used in this project shall be the Command and Factory design patterns. In
addition, all SOLID design principles shall be strictly followed.
The application will include accepting files to rename, accepting a CSV file for the standard to be
adhered for file names, creating a copy of the file to be renamed from a FilestoRename folder
and renaming the accepted files with names from the accepted CSV file according to the specified
the naming convention then placing said files in a nested folder within FilestoRename called
renamed files.
After Development the code will be evaluated using a predetermined suite of test cases.

*Assumptions:*
- All files are in the format of (.pdf).
- Renamed copy of original files to be placed in nested renamedFiles.

*Boundaries/Constraints:*
- The file name shall not exceed 255-260 characters as in accordance with the Windows API
maximum file name length.
- FilesToRenamed cannot exceed a cumulative 1GB to ensure efficiency.
- Code Development shall be completed before 16th November 2021.
- Run-time checks are needed due use of the Composite Design pattern.

*Risks:*
- Poor Productivity may arise in project members resulting in an inability to meet deadlines.
- Members may have technical issues with devices resulting in inability to collectively work on
code.
- Unexpected growth of required code may occur.
- Unforeseen risks may arise resulting in delayed development.



**Team Members:**

Aleksi Olivier

Jamal Ali

Javan Pierre

Jardel Davis




***

## - **Java Doc:**

 Our project API documentation can be found at the following [_javadoc_](https://ce-bit.github.io/FileRenamer/)


## - **Analysis**

- **Here are our Use Cases:**

`Use Case 1: View Missing Submissions

    Actor: Lecturer

    Target: Students that did not hand in a submission

    Major: Reading the CSV file
    
    Basic Flow: The lecturer manually creates a CSV file containing the names and IDs of all students in the class. He places the CSV file, along with existing student submission files, into the FileRenamer package. He then runs the app and the full names of students that did not submit an assignment are written to             MissingList.txt. The number of missing files is also printed on the screen.

Use Case 2: Flag Invalid File Names

    Actor: Lecturer

    Target: Students that did not include their ID and name in the submission filename

    Major Operations: Search CSV file for ID patterns and compare to submissions
    
    Basic Flow: The lecturer manually places student submission files and CSV files into the FileRenamer package, and then runs the app. Any submission file that did not include a valid ID number surrounded by underscores is printed to the screen.

Use Case 3: Upload feedback files

    Actor: Lecturer

    Target: Students that require feedback
    
    Major Operations: File renaming
    
    Basic Flow: The lecturer downloads submission files from myeLearning and adds feedback documentation. They then place the feedback pdf files into the FileRenamer package, along with a CSV file containing the names and IDs of all students in the class. He then runs the app which renames the files according to a convention compatible with the myeLearning upload system.`

***


- Design: 
- **Design patterns**: Factory and Command.

![](https://github.com/Ce-bit/FileRenamer/blob/master/wiki_stuff/FactoryDesign1.jpg)

the data from CorrectFile objects is used in the correctFile() Method

![](https://github.com/Ce-bit/FileRenamer/blob/master/wiki_stuff/FactoryDesign2.jpg)

here the new name is being assembled then applied using the CopyFileCommand
 
- **Class Diagram**: 

![](https://github.com/Ce-bit/FileRenamer/blob/master/wiki_stuff/Untitled_Diagram_1.jpg)

The command design pattern was used to manage reading and copying files. Previously, reading CSV files and pdf files and copying correct files were all handled in the main class (FileFixer.java). 
We opted to house the respective methods in their own classes (FileReader.java and CopyFile.java) and invoke their methods using commands. Thus, the ReadFileCommand and CopyFileCommand were created. 
This was done to reduce the size of main() method in the FileFixer class, reduce code smells and adhere to the single-use design principle. 

The Factory design pattern was used to process incorrect submission files and create a new correctly renamed copy of the submission file. A list of CorrectName objects was and used to store the correct names of each student and their submission ID. OldFile objects were used to hold the file names before corrections and match them to students then assemble the correct file name string using the data from the correct name object.
Finally, the string name from the OldFile object was then used to assemble a new file using the CopyFileCommand.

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



## - Demo Video And Testing:
[Demo Video](https://www.youtube.com/watch?v=_VUH05cBJyM).