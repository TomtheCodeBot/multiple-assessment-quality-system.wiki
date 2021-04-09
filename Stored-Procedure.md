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

- **GetClassGraph**(academic_year, semester, faculty, program, module, lecturer) that returns classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetFacultyGraph**(academic_year, semester, program, module, lecturer, class) that returns classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetModuleGraph**(academic_year, semester, faculty, program, lecturer, class) that returns classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetProgramGraph**(academic_year, semester, faculty, module, lecturer, class) that returns classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetSemesterGraph**(academic_year, faculty, program, module, lecturer, class) that returns classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetLecturerGraph**(academic_year, semester, faculty, program, module, class) that returns classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetAcademicYearGraph**(semester, faculty, program, module, lecturer, class) that returns classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. 

- **GetInfoGraph**(academic_year, semester, faculty, program, module, lecturer, class, **selector**)that returns lists depending on the selector. Selector can be AYName, CName, LName... If the value of an argument is "NULL", it means that the corresponding filter's not being used. when using, make sure the data of selected selector is NULL. ***Example: call GetInfoGraph('','','','','','','','AYName') gets the list of all AYName.***

- **GetNumberOfEachRateQ5**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 5 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ6**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 6 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ7**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 7 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ8**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 8 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ9**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 9 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ10**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 10 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ11**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 11 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ12**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 12 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ13**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 13 from corresponding parameters. If the value of an argument*  is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ14**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 14 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ15**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 15 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ16**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 16 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetNumberOfEachRateQ17**(academic_year, semester, faculty, program, module, lecturer, class) that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of question 17 from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used.

- **GetQuestionGraph**(academic_year, semester, faculty, program, module, lecturer, class, **question**)that returns the total number of students surveyed, an average of ratings (1 to 5), the standard deviation of ratings (1 to 5), percentage of students participating in the survey, percentage of respondents in each rating (1 to 5) of any question you inputted from corresponding parameters. If the value of an argument is "NULL", it means that the corresponding filter's not being used. ***Example: call GetQuestionGraph('','','','','','','','Q10') gets the value for question number 10.***
***
