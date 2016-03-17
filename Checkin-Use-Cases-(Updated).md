# Checkin Use Cases
These use cases detail the process a customer will go through.

## Checkin Start
**URL:** /checkin

**Purpose:** For the business to be notified when a customer with an appointment has arrived. 

**Brief:** The customer will fill in his/her name and phone number, then clicking on the check in button will notice the business through both Slack and SMS. 

**General Workflow:**
* A customer has made an appointment with the business.
* The customer will be check in providing a name and a phone number.
* If the customer checking has not made an appointment with the business clicking on the check in button will be directed to an error page saying appointment could not be found.
* Else the clicking on the Check in button will redirect to a confirmation page saying that the customer has been checked in.
* Check-in message will be sent to the Slack channel specified as well as SMS.

**Technical Workflow:**
* Get the business id and customer name.
* The customer presses the "Check In" button which calls the post function in the JS file.
* If the customer name does not appear in the database redirect to error page.
* Else redirect to the confirm check in page.


## Support Button in the lower right corner.

**Purpose:** Allow the customer to have a live chat with representatives from the business through Slack.

**Trigger:** Once the customer clicks on the "Support" button. 

**General Workflow:**
* The customer presses the "Support" button.
* The customer will be prompted to input a name and Email. 
* Then in the business' "General" channel in Slack it will automatically open a new channel for the live chat.
