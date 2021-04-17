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

------

### Graph

GET /graph/general?filter=''&ayname=''&sname=''&fname=''&pname=''&mname=''&lname=''&cname=''

- description: get general information from questionaire's database.

- query parameter(s):

  - filter
    - Required: true 
    - Type: String 
    - Value: "gender" or "attends"
  - - ayname
      - Required: false
      - Type: String 
      - Description: academic year
    - sname
      - Required: false
      - Type: String 
      - Description: semester name
    - fname
      - Required: false
      - Type: String 
      - Description: faculty name 
    - pname
      - Required: false
      - Type: String 
      - Description: program name
    - mname
      - Required: false
      - Type: String 
      - Description: module name
    - lname
      - Required: false
      - Type: String 
      - Description: lecturer name
    - cname
      - Required: false
      - Type: String 
      - Description: class name

- stored procedure: GetAttends and GetGenders

- produce: application.json 

- Ex: 

  - /graph/general?filter=gender&cname=001

    ```json
    {
       "Female":"9",
       "Male":"8",
       "Other":"3"
    }
    ```

  - /graph/general?filter=attends&cname=001

    ```json
    {
       "Never":"3",
       "Rarely":"7",
       "Sometime":"2",
       "Often":"5",
       "Always":"3"
    }
    ```

    

GET graph/resources?selector=''&ayname=''&sname=''&fname=''&pname=''&mname=''&lname=''&cname=''

- description: get specific resources using selector(filter)

- query parameters:

  - selector
    - Required: true
    - Type: String 
    - Value: "cname", "ayname",  "mname", "lname", "fname", "sname", "pname".

  - ayname
    - Required: false
    - Type: String 
    - Description: academic year
  - sname
    - Required: false
    - Type: String 
    - Description: semester name
  - fname
    - Required: false
    - Type: String 
    - Description: faculty name 
  - pname
    - Required: false
    - Type: String 
    - Description: program name
  - mname
    - Required: false
    - Type: String 
    - Description: module name
  - lname
    - Required: false
    - Type: String 
    - Description: lecturer name
  - cname
    - Required: false
    - Type: String 
    - Description: class name

- produce: application.json

- Ex: **http://localhost:8080/PEsample/rest/graph/resources?selector=cname** =>results:[{"cname":"024"},{"cname":"025"},{"cname":"021"},{"cname":"022"},...]
------

### Datamanagement

GET: management/resources?filter={mode}
- filter
    - Required: true 
    - Type: String 
    - mode: "infodatabase", "AcaFacProMod","AcaFacPro","AcaFac"
- when using "infodatabase":

GET: management/resources?filter=infodatabase&choice={choice}
- choice
    - Required: true 
    - Type: String 
    - mode: "academic_year", "faculty","program","module",'class',"lecturer","semester"
- return:

```
    json
    {
       "Code":"",
       "Name":""
    }
```



- GET: management/resources?filter=AcaFac
- return:


```json
    {
       "AFCode":"",
       "AYName":"",
       "FName":""
    }
    ```



- GET: management/resources?filter=AcaFacPro
- return:


```json
    {
       "PFCode":"",
       "AYName":"",
       "FName":"",
       "PName":""
    }
    ```



- GET: management/resources?filter=AcaFacProMod
- return:


```json
    {
       "PFCode":"",
       "MCode":"",
       "AYName":"",
       "FName":"",
       "PName":"",
       "MName":""
    }
    ```