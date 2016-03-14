# Schema Definition
Note that every document has a unique field called `_id` used to identify it.

## businesses
* **email:** `String`
* **password:** `String`
* **companyName:** `String`
* **fname:** `String`
* **lname:** `String`
* **phone:** `String`
* **logo:** `String` *(optional)* path to image file
* **walkins:** `boolean`

## employees
* **business:** `ObjectId`
* **password:** `String`
* **phone:** `String` Format is 1234567890, does not include dashes.
* **fname:** `String`
* **lname:** `String`
* **email:** `String`
* **smsNotify:** `Boolean`
* **emailNotify:** `Boolean`
* **role:** `String` see [roles](#roles) for possible values
* **registerToken:** `String` *(optional)* When a business first adds an employee a token is generated for them. They're sent a link with this token attached to it.

#### roles
* **provider:** The person who will give service to the visitor (e.g. doctor, instructor).
* **staff:** The person in charge of managing check-ins and check-outs at the office (e.g. the receptionist).
* **busAdmin:** The administrator of the business (usually the owner(s)).
* **saasAdmin:** The person who bills and provides iReceptionist to businesses (e.g. Peter).


## appointments
* **business:** `ObjectId`
* **employee:** `ObjectId`
* **date:** `Date`
* **fname:** `String`
* **lname:** `String`
* **dob:** `String` (must be in MM/DD/YYYY format. If user inputs single digit MM or DD, 0 will be added for them)
* **email:** `String`
* **state:** `String` see [states](#states) for possible values
* **confirmationCode:** `String`


#### states
1. **Appointment Made:** The person has an appointment in the future but has not yet shown up in the office.
2. **Waiting:** The person is waiting in the lobby to be helped by a provider.
3. **Being Helped:** The person is being provided for.