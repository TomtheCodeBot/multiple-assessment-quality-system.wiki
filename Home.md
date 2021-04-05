# multiple assessment quality system

In this project, we create a system with a server and a client to create conduct, store and display surveys for the school system

# Announcement

At this place, you can find what is new to the project and current progress of the project

## 15/3/2021

Design Database and Implement a stored procedure

### Database constraint:
- A class has a code. The code should be unique. A class has also a size [the number of students in the "class"]

- A module has a code and a name. The code should be unique. The name can be "duplicated" [e.g., "Calculus"]

- A program has a code [e.g., "CSE"] and a name [e.g., "Computer Sciece"]. The code should be unique.

- A faculty has a code and a name. The code should be unique.

- A lecturer has a code and a name. The code should be unique.

- A semester has a code. The code should be unique.

- An academic year has a code. The code should be unique.

- A questionnaire is filled for exactly one class and exactly one lecturer.

+ In each academic year, a faculty may or may not exist.

+ In each academic year, a program is offered by at most one faculty. (A program many not be offered in some academic years)

+ In each academic year, a module is offered by at most one program. (A module may not be offered in a program in some academic years)

+ A class belongs to exactly one module. A class is offered in exactly one semester. A class has any number of lecturers.

### Stored procedure

- Implement a stored procedure GetTotalClassesSize(academic_year, semester, faculty, program, module, lecturer, class). It should return the SUM of the "sizes" of all the classes of the given lecturer, for the given module, in the given program, of the given faculty, in the given semester, for the given academic year. If the value of an argument is "NULL", it means that the corresponding "filter" is not used.