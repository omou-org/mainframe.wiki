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

Mutation for editing Tuition Rules. Creates a new Tuition Price object (any changes to hourly-tuition and/or instructor list). The following creates a new Tuition Price (hourlyTuition: 60, allInstructorsApply: true) linked to Tuition Rule (id=8, with instructors [6, 7]).
```
mutation {
    createTuitionRule(id: 8, hourlyTuition: 60, allInstructorsApply: true, instructors: [6, 7]) {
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