## Logs
The Log Query is similar to the search queries. Several filters are available along with page and page size pagination capabilities.
Logs are created automatically for all modifying actions (create, edit, delete) performed by Admins.

### Field Types
* date (date-time)
* userId (id)
* adminType (AdminEnum): OWNER, RECEPTIONIST, ASSISTANT
* action (ActionEnum): ADDITION, CHANGE, DELETION
* objectType (ObjectEnum): PARENT, INSTRUCTOR, ADMIN, PAYMENT, COURSE, DISCOUNT, PRICERULE
* page (int)
* pageSize (int)

### Query
```
query {
    # date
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