# Excelsis exams

`GET /exams`

Retrieves a list of all exams.

**Parameters**
TBD

**Result**
```
{
    "id": (int), //1
    "name": (string), //Spreken
    "subject": (string), //Nederlands
    "cohort": (string), //2015
    "organization": (string) //Da Vinci College
}
```

* `Id` is the primarykey of the exam, this is always identical.
* `Name` is the name of the exam, it gives the information what type of exam it is. 
* `Subject` is the subject type of the exam, it describes which subject the exam is made for.
* `Cohort` defines the year of the exam.
* `Organization` defines the name of the school(organization) where the exam belongs to.

