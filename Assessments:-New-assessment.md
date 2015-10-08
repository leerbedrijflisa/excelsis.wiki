`POST /assessments/`

Creates a new assessment.

**Parameters**
```
{
   "student": {
       "name": "Arthur van Strien",
       "number": "99887766"
   },
   "assessors": [{
       "username": "joostronkesagerbeek"
   },{
       "username": "petersnoek"
   }],
   "assessed": "2015-09-29T14:07:34Z",
   "observations":[{
        "criteriumorderid":1,
        "result": "seen",
        "marks":["maybe", "wtf"]
   }]
}
```
**Result**
```
{
   "id": 1,
   "student": {
       "name": "Arthur van Strien",
       "number": "99887766"
   },
   "assessors": [{
       "username": "joostronkesagerbeek"
   },{
       "username": "petersnoek"
   }],
   "assessed": "2015-09-29T14:07:34Z",
   "observations":[{
        "criteriumorderid":1,
        "result": "seen",
        "marks":["maybe", "wtf"]
   }]
}
```
