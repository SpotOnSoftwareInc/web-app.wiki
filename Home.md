
***
***
This wiki houses our use cases and workflow diagrams. Edit as you see fit.
***
***

### SpotOnSpoftware Roles
* Sean Ippolito - Team Lead
* Kurt Lang - Front-End
* Julie Phakoom - Front-End
* Mark Darmadi - Front-End
* Orion Ou - Front-End
* Wesley Wong - Front-End
* Oscar Gonzalez - Front-End
* Bhavik Upadhyaya - Back-End
* Alexander Adams - Back-End
* William Lewis - Back-End
* Yule Lin - Communication
* Alvin Yan - Communication
* Tianyi Zhang - Communication

### Bugs and Suggestions
| Issue | Type | File | Line Number | Function | Result | Possible Solutions |
| :------------: | :----:| :--------:| :-----:| :-----:|:-------------:|:------------:|
| Filling Registration on Landing Page | Suggestion | \views\admin\landing.hjs | N/A | N/A | Lands on Login Tab rather than Registration Tab, can confuse users | Perhaps on Landing Page, give a signal/flag where to default onto the Register page |
| Requesting Forgotten Password | Suggestion | N/A | N/A | N/A | Should check and notifies if existing Email | Perhaps use a boolean and detect if email exists or not, then proceeds |
| Logging Issues | Bug | N/A | N/A | N/A | Unable to Properly Login | Review Login Code |
| Slack Hard-coded to a Channel  | Bug | routes\webapp\business\checkin.js | 12 | N/A | Checkin notification is only sending to a specific channel | Add a "Add to Slack" button in register process and get authorization to post on the channel the business choose |