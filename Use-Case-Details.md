### Title: Check train schedule

**Actors:** Passenger

**Scenario:**
* 	Passenger enters the metro-rail home page 
* 	Passenger finds the option named “train schedule” on the navigation bar of the homepage
* 	Passenger clicks on that option and it takes them to a page where he/she has to provide the information of the source, destination, and date
* 	System shows the basic information of that train and also shows the arrival time at the source station and reaching time at the destination.

**Precondition:**
*         Passengers have internet connection and device
*  	URL of Login Page or Access to Homepage
*  	Passengers are familiar with web browsing and can interact with website
*  	Passenger have basic knowledge of online payment method and have a card or a mobile banking number

**Postcondition:**
* 	Successful: Passenger can check the train schedule with names so that they can know the metro-rail timetable
* 	Unsuccessful: Due to wrong password, network error or heavy traffics, passengers can’t check the train schedule

**Exception:**  
* 	Due to Database related issues or System error, user may fail to check the train schedule 
   
### Title: Purchase Ticket  

**Actor:** Passenger
 
**Scenario:**
* 	Passenger chooses an option named “Buy Tickets” on the navigation bar of the homepage
* 	Passenger is shown a page for their ticket purchase, allowing them to provide some information(source, destination, trip date)
* 	Passenger enters his name, email address, phone number
* 	System validates the passenger information
* 	Passenger selects a payment method
* 	System validates the payment details.
* 	System creates a ticket number for validity
* 	Passenger gets the soft copy of ticket and a confirmation SMS/email
* 	Passenger has to print the soft copy of the ticket

**Precondition:**
* 	Passengers have internet connection and device
* 	URL of Login Page or Access to Homepage
*  	Passengers are familiar with web browsing and can interact with the website

**Postcondition:**
* 	Successful: Passenger can purchase a ticket successfully
* 	Unsuccessful: Due to wrong password, network error or heavy traffics, passenger can’t buy the ticket

**Exception:** 
* 	User gives the wrong email address/phone number
* 	User has insufficient balance
* 	Due to Database related issues or System error, user may fail to buy a ticket

### Title: Check train information

**Actor:** Passenger

**Scenario:**
* 	Passengers enters the metro rail homepage
* 	Passenger find an option named “About Us” on the navigation bar of the homepage
* 	Passenger click on that option and can read about the security and environment of the metro rail
* 	System provides some pictures of the inside and outside of train
* 	Passenger is ensured about their traveling safety by metro rail.
**Precondition:**
* 	Passengers have internet connection and device
* 	URL of Login Page or Access to Homepage
* 	Passengers are familiar with web browsing and can interact with website
**Postcondition:**
* 	Successful: Passenger can view check the information about the metro rail
* 	Unsuccessful: Due to network error or heavy traffics, passengers will unable to see the information

**Exception:**
* 	Due to Database related issues or System error, user may fail to check the train information


### Title: Cancel Ticket

**Actor:** Passenger

**Scenario:** 
* 	Passenger chooses an option named “Cancel Tickets” on the navigation bar of the homepage
* 	Passenger is shown a page for their ticket cancelling, allowing them to provide some information(ticket number)
* 	System validates the passenger ticket number
* 	Passenger gets the soft copy of ticket cancelling slip.
* 	Passenger has to print the soft copy of that ticket, and they can get a full refund by showing that slip. And if they cancel the tickets before two days of the train schedule, otherwise they will get half.

**Precondition:** 
* 	Passengers have internet connection and device
* 	URL of Login Page or Access to Homepage
* 	Passengers are familiar with web browsing and can interact with website
* 	At least one passenger bought a ticket before and has a valid ticket number

**Postcondition:**
*       Successful:    Passenger can cancel a ticket successfully.
* 	Unsuccessful:  Due to network error or heavy traffics, passenger will unable to cancel the ticket
**Exception:** 
* 	Passenger provides wrong ticket number
* 	Passenger doesn’t have a valid ticket number/ticket is expired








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
