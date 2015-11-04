`GET /assessments/{assessment}`

Retrieves an assessment with a list of all criteria belonging to the specific assessment.

**Parameters**

TBD.

**Result**
```
{
    "id": 1,
    "student": 
    {
        "id": 1,
        "name": "Arthur ",
        "number": "99010896"
    },
    "assessors": [
    {
        "username": "joostronkesagerbeek"
    }],
    "assessed": 
    {
        "date": "30/10/2015",
        "time": "10:10"
    },
    "exam": 
    {
        "id": 1,
        "name": "Spreken",
        "subject": "Nederlands",
        "cohort": "2015"
    },
    "observations": [
    {
        "id": 1,
        "criterium": 
        {
            "id": 1,
            "order": 1,
            "description": "De kandidaat doet wat van hem verwacht wordt.",
            "value": "V",
            "examId": 1
        },
        "result": "",
        "marks": [""]
    }]
}
```

