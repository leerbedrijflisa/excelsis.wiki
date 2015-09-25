`GET /exams/`

Retrieves a list of all exams.

**Parameters**

None.

**Result**
```
{
    "id": 1,
    "name": "Spreken",
    "subject": "Nederlands",
    "cohort": "2015",
    "organization": "Da Vinci College"
}
```

* `Id` is the primarykey of the exam, this is always identical.
* `Name` is the name of the exam, it gives the information what type of exam it is. 
* `Subject` is the subject type of the exam, it describes which subject the exam is made for.
* `Cohort` defines the year of the exam.
* `Organization` defines the name of the school(organization) where the exam belongs to.

