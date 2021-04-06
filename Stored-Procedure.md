# Stored procedure WIKI
### This page is dedicated to all the stored procedure we have currently on hand
## Stored procedure for Questionnare

***

## Stored procedure for Graph

- **GetGenders**(academic_year, semester, faculty, program, module, lecturer, class) that returns number of male and female students from corresponding parameters, If the value of an argument is "NULL", it means that the corresponding filter's not being used. **BÁCH**

- **GetAttends**(academic_year, semester, faculty, program, module, lecturer, class) that returns number of students who attends the class never,rarely,sometimes, often, always from corresponding parameters, If the value of an argument is "NULL", it means that the corresponding filter's not being used. **BÁCH**

- **GetClassGraph**(academic_year, semester, faculty, program, module, lecturer) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. **BÁCH**

- **GetFacultyGraph**(academic_year, semester, program, module, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. **THÁI**

- **GetModuleGraph**(academic_year, semester, faculty, program, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used.  **THÁI**

- **GetProgramGraph**(academic_year, semester, faculty, module, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used.  **THÁI**

- **GetSemesterGraph**(academic_year, faculty, program, module, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. **DƯƠNG**

- **GetLecturerGraph**(academic_year, semester, faculty, program, module, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. **DƯƠNG**

- **GetAcademicYearGraph**(semester, faculty, program, module, lecturer, class) that returns number of classes,faculty,module...from corresponding parameters If the value of an argument is "NULL", it means that the corresponding filter's not being used. **DƯƠNG**