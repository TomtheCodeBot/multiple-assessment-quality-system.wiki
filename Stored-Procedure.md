# **DISCLAIMER**
_This page is dedicated to all the stored procedure we have currently on hand_

***

## **Stored procedure for Questionnaire:**

- **GetClassesInfo**(class) that returns the information of academic year, faculty, program, module, semester from the corresponding class.

- **GetClassesLecturer**(class) that returns the information of lecturer from corresponding class.

- **GetTotalClassesSize**(academic_year, semester, faculty, program, module, lecturer, class) that returns the SUM of the "sizes" of all the classes of the given lecturer, for the given parameters. If the value of an argument is "NULL", it means that the corresponding "filter" is not used.

- **StoreQuestionnaireDetail**(classname, lecturername, attendance, gender, question_1, question_2, question_3, question_4, question_5, question_6, question_7, question_8, question_9, question_10, question_11, question_12, question_13, question_14, question_15, question_16, question_17, question_18) that adds tuples into Questionnare table based on corresponding inputs.

***

## **Stored procedure for Graph:**

- **GetGenders**(academic_year, semester, faculty, program, module, lecturer, class) that returns the number of male and female students from corresponding parameters, If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetAttends**(academic_year, semester, faculty, program, module, lecturer, class) that returns the number of students who attends the class never, rarely, sometimes, often, always from corresponding parameters, If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetInfoGraph**(academic_year, semester, faculty, program, module, lecturer, class, **selector**)that returns lists depending on the selector. Selector can be AYName, CName, LName... If the value of an argument is "NULL", it means that the corresponding filter's not being used. when using, make sure the data of selected selector is NULL. 
***Example:*** ```call GetInfoGraph('','','','','','','','AYName')``` gets the list of all AYName.
- **GetQuestionGraph**(academic_year, semester, faculty, program, module, lecturer, class, **question**)that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of any question you inputted from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used. 
***Example:*** ```call GetQuestionGraph('','','','','','','','Q10')``` gets the value for question number 10.

***

## **Stored procedure for Data Management:**

- **GetInfoDatabase**(parameter) that returns the Code and Name of that parameter (Academic Year, Faculty, Program, Module, Class, Lecturer, Semester)
***Example:*** ```call getInfoDatabase('academic_year')``` gets the AYCode and AYName.

- **getClassesDatabase**() Return the CCode,CName,Size,MName,SName if the existing classes.(Duy)

- **GetModuleForInsert**(SCode) Return MCode and MName of the Module that is in that semester.(Duy)

- **getInfoYearFac** shows the id of AcaFac table for year+faculty.

- **getInfoYearFacPro** shows the id of AcaFacPro table for year+faculty+program.

- **getInfoYearFacProMod** shows the id of AcaProMod table for year+faculty+program+module.

- **deleteInfoDatabase**(parameter, Code, Name) that deletes the tuple corresponding the input parameters.
***Example:*** ```call deleteInfoDatabase('academi_year','A02012','2012',)``` delete the tuple ('A02012','2012') in Academic Year table.

- **deleteInfoYearFac**(AFCode) deletes the connection between Academic Year and Faculty.

- **deleteInfoYearFacPro**(PFCode) deletes the connection between Academic Year, Faculty and Program.

- **deleteInfoYearFacProMod**(PFCode, MCode) deletes the connection between Academic Year, Faculty, Program and Module.

- **InsertAcademicYear**(AYName) insert data for an academic year.

- **InsertFaculty**(FName) insert data for a faculty.

- **InsertProgram**( PName) insert data for a program.

- **InsertModule**(MName) insert data for a module.

- **InsertSemester**(SName, AYCode) insert data for a semester.

- **InsertClass**( CName, Size, MCode, SCode) insert data for a class .

- **InsertLecturer**(LCode, LName, CCode) insert data for a lecturer.

- **InsertAcaFac**(AYCode,FCode) insert the relation between Academic year and faculty.

- **InsertAcaFacPro**(AFCode,PCode) insert the relation between aca-fac relation and program.

- **InsertAcaFacProMod**(PFCode,MCode) insert the relation between aca-fac-pro relation and module.

- **ModifyClassesSize**(CCode,size) insert the class code and the size to change to, return 0 if cannot change, 1 if can.(Duy)

***

## **Stored procedure for RBAC:**

- **CheckLogin**(Login, Pass) returns true if the combination of Login and Pass is correct, otherwise returns false.

- **CheckRole**(Login) returns the user name of Dean and Cordinator based on Login.

- **CheckLecturer**(Login) returns the user name of Teacher based on Login
