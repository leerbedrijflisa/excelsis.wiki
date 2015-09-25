`GET /exams/{exam}`

Retrieves an exam with a list of all questions belonging to the specific exam.

**Parameters**

TBD.

**Result**
```
{
    "id": 1,
    "name": "Spreken",
    "subject": "Nederlands",
    "cohort": "2015",
    "organization": "Da Vinci College"
    "questions": [
    {
        "id": 1,
        "description": "De examen kandidaat leest niet voor.",
        "rating": "voldoende"
    },
    …
}
```

* `Id` is the primarykey of the exam, this is always identical.
* `Name` is the name of the exam, it gives the information what type of exam it is. 
* `Subject` is the subject type of the exam, it describes which subject the exam is made for.
* `Cohort` defines the year of the exam.
* `Organization` defines the name of the school(organization) where the exam belongs to.
* `Questions` is a list of questions that belongs to the exam.
* `Questions -> Id` is the primarykey of the exam, this is always identical.
* `Questions -> Description` is the question that you would see on a paper.
* `Questions -> Rating` defines whether it a good, adequate or inadequate answer value.


