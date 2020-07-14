### createInstructorAvailabilities
Allows you to bulk create several InstructorAvailabilities in the same graphql mutation

```
mutation {
    createInstructorAvailabilities(
        availabilities: [
            { 
                instructor: 8,
                dayOfWeek: MONDAY,
                startTime: "5:00",
                endTime: "6:00"
            },
            { 
                instructor: 8,
                dayOfWeek: MONDAY,
                startTime: "5:00",
                endTime: "6:00"
            }
        ]
    ) 
    {
        instructorAvailabilities {
            dayOfWeek
            startTime
            endTime
        }
    }
}
```