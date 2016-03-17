# Schema Definition
Note that every document has a unique field called `_id` used to identify it.

## appointments
* **checkinTime:** `Int`
* **provider:** `String`
* **apptTime:** `String`
* **visitor:** `String`
* **businessInfo:** `String`
* **business:** `ObjectId`
* **providers:** `ObjectId`
* **state:** `String` see [states](#states) for possible values

## businesses
* **email:** `String`
* **password:** `String`
* **companyName:** `String`
* **phone:** `String`
* **fname:** `String`
* **lname:** `String`
* **logo:** `String` *(optional)* path to image file
* **walkins:** `boolean`

## employees
* **business:** `ObjectId`
* **fname:** `String`
* **lname:** `String`
* **email:** `String`
* **registrationToken:** `String` *(optional)* When a business first adds an employee a token is generated for them. They're sent a link with this token attached to it.
* **password:** `String`
* **phone:** `String` Format is 1234567890, does not include dashes.
* **smsNotify:** `Boolean`
* **emailNotify:** `Boolean`
* **role:** `String` see [roles](#roles) for possible values

#### roles
* **provider:** The person who will give service to the visitor (e.g. doctor, instructor).
* **staff:** The person in charge of managing check-ins and check-outs at the office (e.g. the receptionist).
* **busAdmin:** The administrator of the business (usually the owner(s)).
* **saasAdmin:** The person who bills and provides iReceptionist to businesses (e.g. Peter).


#### states
1. **Appointment Made:** The person has an appointment in the future but has not yet shown up in the office.
2. **Waiting:** The person is waiting in the lobby to be helped by a provider.
3. **Being Helped:** The person is being provided for.