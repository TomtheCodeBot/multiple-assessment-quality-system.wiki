# **DISCLAMER**
_This page is dedicated to all the stored procedure we have currently on hanh_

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

- **GetClassGraph**(academic_year, semester, faculty, program, module, lecturer) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetFacultyGraph**(academic_year, semester, program, module, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetModuleGraph**(academic_year, semester, faculty, program, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetProgramGraph**(academic_year, semester, faculty, module, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetSemesterGraph**(academic_year, faculty, program, module, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetLecturerGraph**(academic_year, semester, faculty, program, module, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetAcademicYearGraph**(semester, faculty, program, module, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

***
