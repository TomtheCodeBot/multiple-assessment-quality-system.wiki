# API documentation 

------

### Questionaire

GET / classes

- description: get all the classes from the database.

- input: none

- stored procedure: GetClasses()

- produce: application.json

- Ex: /classes

  ```json
  [
     {
        "Class":"001"
     },
     {
        "Class":"002"
     },
     {
        "Class":"003"
     },
     {
        "Class":"004"
     },
     ...
     {
        "Class":"030"
     }
  ]
  ```

GET / info / {Cname}

- description: get relevant information according to class name 

- path paramenter

  - Cname
    - Required: true
    - Type: string 
    - Description: class name 

- stored procedure: GetClassesInfo(class_name) 

- producre: application.json

- Ex: /info/001

  ```json
  {
     "academic_name":"2014",
     "semester_name":"Summer Semester 2014",
     "faculty_name":"Social",
     "program_name":"History",
     "module_name":"World War I"
  }
  ```

GET / lecturer / {Cname}

- description: get all the lecturers teaching that class

- path paramenter

  - Cname
    - Required: true
    - Type: string 
    - Description: class name 

- store procedure: GetClassesLecturer(class_name)

- output: application.json

- Ex: /lecturer/001

  ```json
  [{"Lecturer_Name":"Vincent Law"}]
  ```

POST / answers 

- description: submit an answer to database 
- parameter: none
- store procedure: StoreQuestionnaireDetail(class_code, lecturer_code, attendance, gender, Q1, Q2, Q3, Q4, Q5, Q6, Q7, Q8, Q9, Q10, Q11, Q12, Q13, Q14, Q15, Q16, Q17, Q18)
- produce: return status code 
- Ex: /answers
-  