`GET /assessments/{assessment}`

Retrieves an assessment with a list of all criteria belonging to the specific assessment.

**Parameters**

None.

**Result**
```
{
    "id": 1,
    "examId": 2,
    "teacherId": 16,
    "Examinee": "Jim",
    "Criteria": [
    {
        "id": 1,
        "question": "Hier komt de vraag te staan.",
        "assessmentId": 1,
        "Rating": "goed",
        "answer": null,
        "criteriumBoxes": null       
    }]
}
```

