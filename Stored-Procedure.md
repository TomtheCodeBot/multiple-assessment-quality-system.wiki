# **DISCLAMER**
_This page is dedicated to all the stored procedure we have currently on hand_

***

## **Stored procedure for Questionnare:**

- **GetClassesInfo**(class) that returns the information of academic year, faculty, program, module, semester from corresponding class.

- **GetClassesLecturer**(class) that returns the information of lecturer from corresponding class.

- **GetTotalClassesSize**(academic_year, semester, faculty, program, module, lecturer, class) that returns the SUM of the "sizes" of all the classes of the given lecturer, for the given parameters. If the value of an argument is "NULL", it means that the corresponding "filter" is not used.

- **StoreQuestionnaireDetail**(classname, lecturername, attendance, gender, question_1, question_2, question_3, question_4, question_5, question_6, question_7, question_8, question_9, question_10, question_11, question_12, question_13, question_14, question_15, question_16, question_17, question_18) that adds tuples into Questionnare table based on corresponding inputs.

***

## **Stored procedure for Graph:**

- **GetGenders**(academic_year, semester, faculty, program, module, lecturer, class) that returns number of male and female students from corresponding parameters, If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetAttends**(academic_year, semester, faculty, program, module, lecturer, class) that returns number of students who attends the class never,rarely,sometimes, often, always from corresponding parameters, If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetInfoGraph**(academic_year, semester, faculty, program, module, lecturer, class, **selector**)that returns lists depending on the selector. Selector can be AYName, CName, LName... If the value of an argument is "NULL", it means that the corresponding filter's not being used. when using, make sure the data of selected selector is NULL. 
***Example:*** ```call GetInfoGraph('','','','','','','','AYName')``` gets the list of all AYName.
- **GetQuestionGraph**(academic_year, semester, faculty, program, module, lecturer, class, **question**)that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of any question you inputted from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used. 
***Example:*** ```call GetQuestionGraph('','','','','','','','Q10')``` gets the value for question number 10.
***
## **Stored procedure for Data Management:**

+ database implement 1 function for showing Name and Code of Ayear, faculty, teacher...showing their ID and Name. Input: Faculty, AY, Module ... -> Use prepared statement. 
- **getInfoDatabase**

+ database implement functions for showing year+faculty, year+faculty+program, year+faculty+program+module (includes the id of AcaFac for year+faculty, acafacpro for year+faculty+program, acapromod for year+faculty+program+module) 
- **getInfoYearFac**

- **getInfoYearFacPro**

- **getInfoYearFacProMod**

+ database implement delete function for element year, faculty, teacher... base on Code and Name
- **deleteInfoDatabase** 

+ database implement delete function for connections between year+faculty, year+faculty+program, year+faculty+program+module, based on the id of the connection, AcaFac for year+faculty, acafacpro for year+faculty+program, acapromod for year+faculty+program+module
- **deleteInfoYearFac**

- **deleteInfoYearFacPro**

- **deleteInfoYearFacProMod**

+ database implement insert function for year, faculty, program,.. (input is a name), non link
- **insertInfoDatabase**
