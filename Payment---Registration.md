## Registration Description
A registration is an enrollment and the number of sessions a student intends to take. It also provides information to calculate other payment related fields such as the number of sessions left for an enrollment as well as the last paid sessions date. 

```
{
  "id": 0,
  "attendance_start_date": "2020-02-29T19:10:24.140Z",
  "payment": 0,
  "enrollment": 0,
  "num_sessions": 0,
  "enrollment_details": {
    "student": "string",
    "course": 0
  },
  "updated_at": "2020-02-29T19:10:24.140Z",
  "created_at": "2020-02-29T19:10:24.140Z"
}
```
### attendance_start_date
By default, the "attendance_start_date" is assumed to be the day the registration was made. However, setting this field to a previous date allows the student to pay for unpaid sessions in the past. 

NOTE: If a student joins in the middle of a **class**, there must be validation on the frontend to not count the previous sessions. 
### num_sessions
This describes the number of sessions the student intends to take with this registration. 
### enrollment_details
This is parsed out for ease of use for the frontend. 
### payment
This is the amount paid towards this registration.

## Payment Description
A payment is the total amount required to be paid by a parent given a registration cart. This is done by calculating the total tuition based on the selected courses, number of sessions to register for each course, and any discounts/price adjustments. 

```
[
  {
    "id": 0,
    "parent": "string",
    "base_amount": "string",
    "price_adjustment": "string",
    "total_amount": "string",
    "method": "cash",
    "registrations": [
      {
        "id": 0,
        "attendance_start_date": "2020-02-29T19:10:24.140Z",
        "payment": 0,
        "enrollment": 0,
        "num_sessions": 0,
        "enrollment_details": {
          "student": "string",
          "course": 0
        },
        "updated_at": "2020-02-29T19:10:24.140Z",
        "created_at": "2020-02-29T19:10:24.140Z"
      }
    ],
    "updated_at": "2020-02-29T19:10:24.140Z",
    "created_at": "2020-02-29T19:10:24.140Z"
  }
]
```
