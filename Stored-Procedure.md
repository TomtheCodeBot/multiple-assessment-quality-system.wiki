# **DISCLAMER**
_This page is dedicated to all the stored procedure we have currently on hanh_

***

## **Stored procedure for Questionnare:**

- **GetClassesInfo**(class) that returns the information of academic year, faculty, program, module, semester from corresponding class.

- **GetClassesLecturer**(class) that returns the information of lecturer from corresponding class.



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
