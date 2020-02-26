## Enrollment Description
An enrollment is the relationship between a student and a course. 

```
[
  {
    "id": 0,
    "student": "string",
    "course": 0,
    "payment_list": [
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
            "attendance_start_date": "2020-02-26T18:14:44.711Z",
            "payment": 0,
            "enrollment": 0,
            "num_sessions": 0,
            "enrollment_details": {
              "student": "string",
              "course": 0
            },
            "updated_at": "2020-02-26T18:14:44.711Z",
            "created_at": "2020-02-26T18:14:44.711Z"
          }
        ],
        "updated_at": "2020-02-26T18:14:44.711Z",
        "created_at": "2020-02-26T18:14:44.711Z"
      }
    ],
    "enrollment_balance": "string",
    "sessions_left": "string",
    "last_paid_session_datetime": "string"
  }
]
```

### Enrollment Balance
Additional/new payments are credited to an enrollment's balance. 
### Sessions Left & Last Paid Session Datetime
These fields are necessary to determine the payment status of a session. 

**Sessions Left**: this is a field calculated by taking the total payments in an enrollment balance subtracted by the total tuition of past sessions (i.e. sumOfEach(session_duration * hourly_tuition) ) divided by the duration of a session (set in a course). This will round to the nearest tenth of a session to indicate a partially paid session.
 
**Last Paid Session Datetime**: This is a field calculated based on the projected number of sessions paid for by the total amount paid towards this enrollment (i.e. sum of the total tuition of past sessions and the total tuition of the future n sessions) as well as the start date of the course. This field indicates the date of last fully paid session.

## Enrollment Actions

### DELETE /course/enrollment/{enrollment_id}
When a specified enrollment is requested to be deleted, the remaining enrollment balance of the course (i.e. tutoring, small group, and class) will be credited to the parent account's balance. 