Mutation for creating Tuition Rules. All Tuition Prices can be accessed from tuitionPriceList field (most recently created ones come first).
```
mutation {
    createTuitionRule(
    name: "Elementary School CS",
    hourlyTuition: 40,
    category: 1,
    courseType: CLASS,
    allInstructorsApply: false,
    instructors: [2, 5]
) {
        tuitionRule {
            id
            name
            category {
                name
            }
            courseType
            instructors {
                user {
                    id
                    firstName
                }
            }
            business {
                id
            }
            tuitionPriceList {
                hourlyTuition
                createdAt
                allInstructorsApply
            }
        }
    }
}
```

Mutation for editing Tuition Rules. Creates a new Tuition Price object (any changes to hourly-tuition and/or instructor list).
```
mutation {
    createTuitionRule(id: 8, hourlyTuition: 60, allInstructorsApply: true, instructors: [2, 5]) {
        tuitionRule {
            id
            name
            category {
                name
            }
            courseType
            instructors {
                user {
                    id
                    firstName
                }
            }
            business {
                id
            }
            tuitionPriceList {
                hourlyTuition
                createdAt
                allInstructorsApply
            }
        }
    }
}
```