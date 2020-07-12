## Registration Description
A registration is an enrollment and the number of sessions a student intends to take. It also provides information to calculate other payment related fields such as the number of sessions left for an enrollment as well as the last paid sessions date. 

NOTE: registrations are created through the payment endpoint. You cannot directly create a registration without a payment.

Example Request Body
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

Example Request Body
NOTE: the request bodies for /payment/payment is identical to /pricing/price-quote in addition to the Registration list. Do NOT use what Swagger says for payment
```
mutation {
    createPayment(method: "cash",
                            disabledDiscounts: [1],
                            priceAdjustment: 10,
                            classes: [
                                {
                                    course: 2,
                                    sessions: 5,
                                    student: 6
                                }
                            ],
                            tutoring: [
                                {
                                    category: 3,
                                    academicLevel: HIGH_LVL,
                                    duration: 1,
                                    sessions: 10
                                }
                            ],
                            parent: 3,
                            registrations: [
                                {
                                    enrollment: 9,
                                    numSessions: 5
                                },
                                {
                                    enrollment: 11,
                                    numSessions: 5
                                }
                            ]) {
        payment {
            parent {
                user {
                    firstName
                }
            }
            subTotal
            priceAdjustment
            total
            accountBalance
            discountTotal
            method
            enrollments {
                student {
                    user {
                        firstName
                    }
                }
                course {
                    title
                }
            }
        }
    }
}
```
## Price Quote Description
This is a helper endpoint for the frontend to quickly get calculated total of course tuitions with discounts and price adjustments.

NOTE: this is a POST request since the request body is complex. The response contains what needs to be displayed for a price quote.

### Example GraphQL query
NOTE: the request bodies for /payment/payment is identical to /pricing/price-quote. Do NOT use what Swagger says for payment

```
query {
    pricequote: priceQuote(method: "cash",
                            disabledDiscounts: [1],
                            priceAdjustment: 10,
                            classes: [
                                {
                                    course: 2,
                                    sessions: 5,
                                    student: 2
                                }
                            ],
                            tutoring: [
                                {
                                    category: 3,
                                    academicLevel: HIGH_LVL,
                                    duration: 1,
                                    sessions: 10
                                }
                            ],
                            parent: 3) {
        subTotal
        priceAdjustment
        accountBalance
        total
        discounts {
            id
            name
            amount
        }
    }
}
```

### payment_method
This can take 4 possible values: 
1. cash
2. credit_card
3. chourse_credit
4. check
5. intl_credit_card

This MUST BE applied to receive a price quote. This is because there may be associated discounts with the selected payment_method. 
### classes
This field takes an array of simplified course registration objects (i.e. includes number of sessions, course_id, and student_id). If the enrollment exists (i.e. the student's already enrolled in the course), then the payment will be added to the enrollment balance; this can be done by specifying the enrollment_id in the enrollment object.

Classes and Tutoring are lists of json strings that contain the same key-value pairs as those from the REST implementation.