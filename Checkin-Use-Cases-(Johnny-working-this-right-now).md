# Checkin Use Cases
These use cases detail the process a patient will go through.

## Checkin Start
**URL:** /office/:id/checkin

**Wireframe:** <https://projects.invisionapp.com/share/TR220C7KB#/screens/58398056>

**Purpose:** The initial page a patient will see when walking in that will call attention to them so they know the tablet/computer is what they should be interacting with.

**Brief:** The patient clicks/taps the button that allows them to start the check-in process of filling necessary information or the assistance button if there are any confusion or technical difficulties. 

**General Workflow:**
* The application system provides a page/interface for the user with the two main features of buttons specifying the option of checking in or asking for assistance. 
* If the check-in option is selected with a click/tap, the patient enters into a new page where he is asked entered basic information to identify themselves. 
* If the assistance option is selected with a click/tap, the system informs the user to be wait with patience for assistance. 
* After filling in information for the check-in process, the user saves and submit the check-in information. 
* The system saves the information and finish any necessary post processing. 

**Technical Workflow:**
* Retrieve company info using supplied `:id`
* If no company with that `:id` exists redirect to TODO
* If user clicks "Check In" button redirect to TODO
* If user clicks "I don't have an appointment" redirect to TODO

**Other:** N/A


## "Help Me" Button or Assistance Button

**Purpose:** Many users might need help checking in (some users are not as tech-savvy as other). So a "Help Me" kind of button will be present at all stages of the patient check-in.

**Trigger:** The user presses/clicks on the "Help Me" button.

**General Workflow:**

* The patient presses the "Help Me" button.
* The pre-defined helper/employee is notified via email (or other pre-defined way).
* The helper/employee comes to help the patient
