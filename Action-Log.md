## Logs
The Log Query is similar to the search queries. Several filters are available along with page and page size pagination capabilities.
Logs are created automatically for all modifying actions (create, edit, delete) performed by Admins.

### Field Types
* startDateTime (date-time)
* endDateTime (date-time)
* userId (id)
* adminType (AdminEnum): OWNER, RECEPTIONIST, ASSISTANT
* action (ActionEnum): ADDITION, CHANGE, DELETION
* objectType (ObjectEnum): PARENT, INSTRUCTOR, ADMIN, PAYMENT, COURSE, REGISTRATION, DISCOUNT, PRICERULE
* page (int)
* pageSize (int)

### Query
```
query {
    # startDateTime
    # endDateTime
    # userId
    # adminType
    # action
    # objectType
    # page
    # pageSize
    # page
    # pageSize

    logs() {
        results {
            date
            userId
            adminType
            action
            objectType
            objectRepr
        }
        total
    }
}
```
Example Return
```
{
    "data": {
        "logs": {
            "results": [
                {
                    "date": "2020-07-27T04:53:17.614317+00:00",
                    "userId": "16",
                    "adminType": "OWNER",
                    "action": "Delete",
                    "objectType": "price rule",
                    "objectRepr": "7"
                },
                {
                    "date": "2020-07-27T04:53:06.132332+00:00",
                    "userId": "16",
                    "adminType": "OWNER",
                    "action": "Edit",
                    "objectType": "price rule",
                    "objectRepr": "7"
                },
                {
                    "date": "2020-07-27T04:52:48.676183+00:00",
                    "userId": "16",
                    "adminType": "OWNER",
                    "action": "Add",
                    "objectType": "price rule",
                    "objectRepr": "7"
                },
                {
                    "date": "2020-07-27T04:51:43.067927+00:00",
                    "userId": "16",
                    "adminType": "OWNER",
                    "action": "Add",
                    "objectType": "instructor",
                    "objectRepr": "Instructor: Bruce Wayne"
                }
            ],
            "total": 4
        }
    }
}
```