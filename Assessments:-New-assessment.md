`POST /assessments/`

Creates a new assessment.

**Parameters**
```
{
    ExamId (int) //required
    TeacherId (int) //required
    Examinee (string) //required
}
```
**Result**
```
{
    "id": 1,
    "examId": 2,
    "teacherId": 16,
    "Examinee": "Jim"
}
```
