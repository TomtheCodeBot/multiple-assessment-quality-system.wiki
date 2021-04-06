# **DISCLAMER**
_This page is dedicated to all the stored procedure we have currently on hanh_

***

## **Stored procedure for Questionnare:**

- **GetClassesInfo**(class) that returns the information of academic year, faculty, program, module, semester from corresponding class.

- **GetClassesLecturer**(class) that returns the information of lecturer from corresponding class.

- **GetTotalClassesSize**(academic_year, semester, faculty, program, module, lecturer, class) that returns the SUM of the "sizes" of all the classes of the given lecturer, for the given parameters. If the value of an argument is "NULL", it means that the corresponding "filter" is not used.

- **StoreQuestionnaireDetail**(classname VARCHAR(10), lecturername VARCHAR(20), attendance VARCHAR(10), gender VARCHAR(10), question_1 VARCHAR(10), question_2 VARCHAR(10), question_3 VARCHAR(10), question_4 VARCHAR(10), question_5 VARCHAR(10), question_6 VARCHAR(10), question_7 VARCHAR(10), question_8 VARCHAR(10), question_9 VARCHAR(10), question_10 VARCHAR(10), question_11 VARCHAR(10), question_12 VARCHAR(10), question_13 VARCHAR(10), question_14 VARCHAR(10), question_15 VARCHAR(10), question_16 VARCHAR(10), question_17 VARCHAR(10), question_18 VARCHAR(500)) that adds tuples into Questionnare table based on corresponding inputs.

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
