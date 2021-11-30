### Title: Check train schedule

## Actor: Passenger
## Scenario:
•	Passenger enters the metro-rail home page 
•	Passenger finds the option named “train schedule” on the navigation bar of the homepage
•	Passenger clicks on that option and it takes them to a page where he/she has to provide the information of the source, destination, and date
•	System shows the basic information of that train and also shows the arrival time at the source station and reaching time at the destination.
## Precondition:
•	Passengers have internet connection and device
•	URL of Login Page or Access to Homepage
•	Passengers are familiar with web browsing and can interact with website
•	Passenger have basic knowledge of online payment method and have a card or a mobile banking number

## Postcondition:
•	Successful: Passenger can check the train schedule with names so that they can know the metro-rail timetable
•	Unsuccessful: Due to wrong password, network error or heavy traffics, passengers can’t check the train schedule
## Exception:  
•	Due to Database related issues or System error, user may fail to check the train schedule    



### Title: Login
**Actors:** Passenger, Employee, Administrator

**Scenario:**
* Passengers, Employees and Administrators will reach to homepage
* They will find the Login option on Homepage
* They will Log in to the system using their Username and Password
* Passengers who have premium membership will see Premium member page after Login
* Employees will see ticket selling tab and ticket checking option after login
* Administrators will see selling history, feedbacks, complains and other information related to the system after Login.

**Pre-Condition:** 
* 	Passenger , Employees and Administrator to have internet connectivity and device
* 	Passenger, Employees and Administrator to have registered account with valid Username and Password.
* 	URL of Login Page or Access to Homepage

**Post-Condition:**
* 	Login Successful: Successful login to the site for respective actors
* 	Login Unsuccessful: Due to wrong Username, Password or Network error actor will be unable to Log into the system.

**Exception:**
* 	Due to Database related issues or System error, actors may fail to Log in.


### Title: Register
**Actors:** Passenger, Administrator

**Scenario:**
* 	Passengers and Administrators will reach to homepage
* 	They will find the Register option on Homepage
* 	They will register for an account by providing required personal and security information. 
* 	They will choose a unique Username and Password for themselves for login in future.
* 	Administrators will register for employee accounts and provide the Username and Password to them.
* 	Passengers and Administrator will get registration confirmation through SMS or Email.
* 	Passengers will achieve Premium member status after successful registration.

**Pre-Condition:**

* 	Passenger , Employees and Administrator to have internet connectivity and device
* 	URL of Login Page or Access to Homepage
* 	Actors to have Valid NID, Address and Mobile Number or Email account.

**Post-Condition:**
* 	 Successful: Successful Registration of an account for respective actors. They will receive confirmation email or sms.
* 	Unsuccessful: Due to wrong or invalid Personal information or because of providing information in wrong format actors will be unable to Register.

**Exception:** 
* 	Due to Database related issues or System error, actors may fail to Register.

### Zaman's Part(to be added)

### Title: Receive Confirmation
**Actors:** Passenger

**Scenario:**
* 	Passenger will receive Email or SMS for confirmation when they open Premium account or apply for Premium card.

**Pre-Condition:**
* 	Passenger must have an email address or phone number
* 	Passenger must register to the system.

**Post-Condition:**
* 	Passenger will receive SMS or Email as confirmation.

**Exception:**
* 	Passenger may not receive SMS or Email due to System error.

### Title: Pay Online
**Actors:** Passenger

**Scenario:**
* 	While Purchasing Ticket, Passenger will use mobile banking platform or card to pay for the ticket.
* 	To get Premium deal, Passengers will use mobile banking platform or card to pay for the premium deal.

**Pre-Condition:** 
* 	Passenger must have account or balance on mobile banking platform or bank account.

**Post-Condition:**
*	Passenger will successfully pay for their ticket or premium deals and receive confirmation SMS or Email.

**Exception:**
* 	Due to system error or insufficient balance, Passenger may fail to pay online.

### Fowzia's Part (to be added)
