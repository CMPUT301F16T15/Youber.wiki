**US 01.01.01**

**User Story:** As a rider, I want to request rides between two locations.

**Use case name:** RequestRide

**Participating actors:** Rider, app

**Goal:** A request is created

**Trigger:** Rider selects request button

**Precondition:** User logged in as rider, have valid locations

**Postcondition:** A request has been created

**Basic flow:** 

1. User selects request button

2. System displays a request creation screen

3. System prompts for a pick up location

4. User selects a start location or leaves it default to current location

5. System prompts for drop off location

6. User selects a drop off location

7. System confirms pick up and drop off location

8. User confirms pick up and drop off location

9. System creates request

**Exceptions:**

4.0 If selected pick up location is invalid

4.1. system displays error

4.2. return to step 3

5.0 If selected drop off location is invalid

5.1. system displays error

5.2. return to step 5

8.0 rider does not confirm request

8.1. Rider hits cancel

8.2 system returns to step 2

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 01.02.01**

**User Story:** As a rider, I want to see current requests I have open.

**Use case name:** DisplayOpenRequest

**Participating actors:** Rider, app

**Goal:** See open request

**Trigger:** Rider selects view open request button

**Precondition:** Rider has open request, logged in as rider

**Postcondition:** Display of open request

**Basic flow:** 

1. Rider selects option to view open request

2. System displays open request view

**Exceptions:**

2.0 No open requests

2.1 system tells rider there are no open request

2.2 system displays empty open request screen

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 01.03.01**

**User Story:** As a rider, I want to be notified if my request is accepted.

**Use case name:** NotifyIfAccepted

**Participating actors:** Rider, app

**Goal:** Notify rider their request is accepted

**Trigger:** Rider selects option to view open requests

**Precondition:** Request has been made, request has been accepted, logged in as rider

**Postcondition:** Rider sees request has been accepted

**Basic flow:** 

1. Rider selects view open request option

2. System displays open request

3. System displays if request is accepted

**Exceptions:**

2.0 No request open

2.1 system tells rider no request exists

2.2 system displays empty open request screen

3.0 no request is accepted

3.1 system shows no request is accepted

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 01.04.01**

**User Story:** As a rider, I want to cancel requests.

**Use case name:** CancelRequest

**Participating actors:** Rider, app

**Goal:** Cancel a request

**Trigger:** Rider selects cancel request button

**Precondition:** Open request exists, logged in as rider

**Postcondition:** Request is canceled

**Basic flow:** 

1. Rider selects option to view open request

2. System displays open request

3. Rider selects a request

4. System displays request details

5. Rider selects cancel request button

6. System cancels request

7. System removes request from history

8. System returns to open request view

**Exceptions:**

2.0 No request exists

2.1 system tells rider no request exists

2.2 system displays empty open request screen

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 01.05.01**

**User Story:** As a rider, I want to be able to phone or email the driver who accepted a request.

**Use case name:** PhoneOrEmailDriver

**Participating actors:** Rider, app

**Goal:** Phone or email driver

**Trigger:** Rider selects phone or email driver option

**Precondition:** Request exists, request accepted, logged in as rider

**Postcondition:** Phone or email driver

**Basic flow:** 

1. Rider selects option to view open request

2. System displays open request

3. Rider selects an accepted request

4. System displays request information

5.1 Rider selects phone driver option

5.1.1 system phones driver

5.2 rider selects email driver option

5.2.1 system prompts rider for email to send

5.2.2 rider writes email

5.2.3 system sends email to driver

6. System returns to request view

**Exceptions:**

2.0 no request exists

2.1 system tells rider no request exists

2.2 system displays empty open request screen

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 01.06.01**

**User Story:** As a rider, I want an estimate of a fair fare to offer to drivers.

**Use case name:** OfferFare

**Participating actors:** Rider, app

**Goal:** Get fair fare

**Trigger:** Rider selects fair fare option in a request

**Precondition:** Request exists, logged in as rider

**Postcondition:** Rider gets a fair fare

**Basic flow:** 

1. Rider selects on option to view open request

2. System displays open requests

3. Rider selects on a request

4. System displays request details

5. Rider selects fair fare button

6. System displays a fair fare 

**Exceptions:**

2.0 No request exists

2.1 system tells rider no requests exists

2.2 system displays empty open request screen

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 01.07.01**

**User Story:** As a rider, I want to confirm the completion of a request and enable payment.

**Use case name:** ConfirmCompletion

**Participating actors:** Rider, app, driver

**Goal:** Confirm a completion

**Trigger:** Rider arrived to destination and selects the complete button on a request

**Precondition:** Request exists, rider arrived to destination, logged in as rider

**Postcondition:** Request is confirmed to be complete and payment is enabled

**Basic flow:** 

1. Rider arrived at destination

2. Rider selects option to view open request

3. System displays open requests

4. Rider selects request

5. System display request details

6. Rider selects complete button on request

7. System tags request as complete and closes it

8. System transfers money from rider to driver

**Exceptions:**

2.0 No request exists

2.1 system tells rider no requests exists

2.2 system displays empty open request screen

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 01.08.01**

**User Story:** As a rider, I want to confirm a driver's acceptance. This allows us to choose from a list of acceptances if more than 1 driver accepts simultaneously.

**Use case name:** ConfirmDriverAcceptance

**Participating actors:** Rider, app, driver

**Goal:** Confirm a driver’s acceptance

**Trigger:** Rider selects confirm on a driver

**Precondition:** Request exists, request is accepted, logged in as rider

**Postcondition:** A driver is confirmed

**Basic flow:** 

1. Rider selects option to view open request

2. System displays open request

3. Rider selects a request

4. System displays request details including the acceptance from drivers

5. Rider selects a driver

6. System displays option to see driver detail and to accept driver

7. Rider accepts driver by selecting accept button

8. System marks request as accepted and assigns driver to request

9. System removes other drivers from request detail

**Exceptions:**

2.0 no request exists

2.1 system tells rider no request exists

2.2 system displays empty open request screen

4.0 no driver has accepted request

4.1 system only shows request details

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 02.01.01**

**User Story:** As a rider or driver, I want to see the status of a request that I am involved in.

**Use case name:** SeeInvolvedRequest

**Participating actors:** Rider, app, driver

**Goal:** Display involved request

**Trigger:** Rider or driver selects option to view request and selects a request

**Precondition:** Request exists, request accepted, logged in as a rider or driver

**Postcondition:** Display a request status

**Basic flow:** 

1. User selects option to view open request

2. System displays open request

3. User selects a request

4. System displays request details

**Exceptions:**

2.0 no request exists

2.1 system tells user no requests exists

2.2 system displays empty open request screen

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 03.01.01**

**User Story:** As a user, I want a profile with a unique username and my contact information.

**Use case name:** CreateProfile

**Participating actors:** User, app

**Goal:** Create a profile

**Trigger:** User selects sign up button

**Precondition:** User has app

**Postcondition:** Profile with unique username with contact information is created

**Basic flow:** 

1. User opens app

2. System displays welcome screen

3. User selects sign up button

4. System displays sign up screen

5. System prompts for username

6. User inputs a username

7. System prompts for contact information

8. User inputs contact information

9. User selects sign up button

10. System saves profile

11. System returns to welcome screen

**Exceptions:**

6.0 username is not unique

6.1 system tells user username is already taken

6.2 return to step 5

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 03.02.01**

**User Story:** As a user, I want to edit the contact information in my profile.

**Use case name:** EditProfile

**Participating actors:** User, app

**Goal:** Edit contact information

**Trigger:** User selects edit button in profile page

**Precondition:** User has a profile, logged in

**Postcondition:** User contact information is updated

**Basic flow:** 

1. User selects option to view their profile

2. System displays user’s profile

3. User selects edit button

4. System makes contact information editable

5. User enters new contact information

6. User selects save button

7. System saves new contact information

**Exceptions:**

6.0 no contact information is entered

6.1 system notifies user that contact information is missing

6.2 system returns to step 4

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 03.03.01**

**User Story:** As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.

**Use case name:** RetrieveContactInformation

**Participating actors:** User, app

**Goal:** Retrieve a user’s contact information

**Trigger:** User clicks on a username

**Precondition:** Logged in, a username is presented

**Postcondition:** Contact information is displayed from a user

**Basic flow:** 

1. User selects on a username

2. System displays selected user’s contact information

**Exceptions:**

2.0 profile of selected username is deleted

2.1 system notifies user that selected user does not exists anymore

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 04.01.01**

**User Story:** As a driver, I want to browse and search for open requests by geo-location.

**Use case name:** DriverSearchByLocation

**Participating actors:** Driver, app

**Goal:** Find all open requests with a start location within a chosen radius from a specified point on the map

**Trigger:** Rider selects search option

**Precondition:** User is logged in and navigated to the driver section

**Postcondition:** On success, a screen listing all of the open requests that match the search criteria will appear

**Basic flow:** 

1. Driver clicks on search button

2. Driver chooses search by geo-location

3. Driver selects a location on a map, or leaves location as driver’s current location

4. Driver selects a radius within which to perform the search

5. Search is performed on all current open requests

**Exceptions:**

1.0 There are no open requests 

1.1. Prompt displays saying there are no open requests at this time

1.2. Return to Step 2

2.0 There are no open requests within the specified area

2.1. Prompt displays saying there are no open requests within your specified area

2.2. Return to step 2

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 04.02.01**

**User Story:** As a driver, I want to browse and search for open requests by keyword.

**Use case name:** DriverSearchByKeyword

**Participating actors:** Driver, app

**Goal:** Return a list of requests that match a keyword being used to search

**Trigger:** Rider inputs search keyword and hits OK

**Precondition:** User is logged in and navigated to the driver section

**Postcondition:** On success, a list of requests matching the keyword is returned, ordered by the distance from the driver’s location

**Basic flow:** 

1. Driver clicks on Search button

2. Driver clicks on Search by keyword

3. Driver inputs keyword to search by

4. Search is performed on all requests matching the keyword

5. List of all requests matching the keyword is shown, sorted by their distance from the driver

**Exceptions:**

1.0 There are no open requests 

1.1. Prompt displays saying there are no open requests at this time

1.2. Return to Step 2

2.0 There are no open requests within the specified area

2.1. Prompt displays saying there are no open requests within your specified area

2.2. Return to step 2

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 05.01.01**

**User Story:** As a driver,  I want to accept a request I agree with and accept that offered payment upon completion.

**Use case name:** DriverAcceptRequest

**Participating actors:** Driver, app, rider

**Goal:** Accept request made by a rider and accept payment upon completion

**Trigger:** Driver clicks on “Accept Request” and “Accept Payment”

**Precondition:** User is logged in and navigated to the driver section

**Postcondition:** On success, request is accepted and payment is transferred from the rider to the driver, and the request is no longer open

**Basic flow:** 

1. Driver clicks on View Requests button

2. Driver clicks on an open request

3. Driver clicks “Accept” on the request

4. Rider is notified that the request is accepted

5. Upon completion of the request, driver clicks on “Accept Payment”

6. Payment is transferred from the rider to the driver

**Exceptions:**

1.0 Driver does not wish to fulfill the request for the suggested sum

1.1 Driver denies the request

1.2 Return to step 1

2.0 Driver does not complete the request

2.1 Request is cancelled

2.2 No payment is transferred from rider to driver

2.3 Return to Step 1

3.0 Rider has insufficient funds to fulfill suggested payment

3.1 Other means of payment (e.g. credit card) are used (not important in this class)

3.2 Return to step 1

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 05.02.01**

**User Story:** As a driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations.

**Use case name:** DriverViewPendingRequests

**Participating actors:** Driver, app

**Goal:** View all requests that a driver has accepted but are still pending confirmation from the rider

**Trigger:** Driver clicks on “View Pending Requests”

**Precondition:** User is logged in and navigated to the driver section

**Postcondition:** On success, a list of all pending requests is shown to the driver

**Basic flow:** 

1. Driver clicks on View Requests button

2. Driver clicks on “View Pending Requests” button

3. List of requests is shown to the driver

**Exceptions:**

1.0 No requests are pending

1.1 Dialog shows up telling the driver that there are no pending requests

1.2 Return to step 1

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 05.03.01**

**User Story:** As a driver, I want to see if my acceptance was accepted.

**Use case name:** DriverViewAcceptedRequestsByRide

**Participating actors:** Driver, app

**Goal:** View a list of requests that have been accepted by both the driver and the rider

**Trigger:** Driver clicks on “View Accepted Requests”

**Precondition:** User is logged in and navigated to the driver section

**Postcondition:** On success, a list of Accepted requests is shown to the driver

**Basic flow:** 

1. Driver clicks on “View Requests”

2. Driver clicks on “View Accepted Requests”

3. A list of accepted requests are shown to the driver

**Exceptions:**

1.0 No accepted requests are pending

1.1 Dialog shows up telling the driver that there are no accepted requests available

1.2 Return to step 1

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 05.04.01**

**User Story:** As a driver, I want to be notified if my ride offer was accepted.

**Use case name:** DriverNotifiedOfRideAcceptance

**Participating actors:** Driver, app, rider

**Goal:** A visual notification that a ride-offer was accepted by the rider

**Trigger:** Acceptance of a ride-offer by a rider

**Precondition:** User is logged in, navigated to the driver section and has already accepted the request in question

**Postcondition:** On success, dialog box pops up saying that Request X has been accepted

**Basic flow:** 

1. Driver is utilizing the app

2. Notification pops up saying that a specific request had been accepted

**Exceptions:**

1.0 No requests are made

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 08.01.01**

**User Story:** As a driver, I want to see requests that I already accepted while offline.

**Use case name:** OfflineDriverViewRequests

**Participating actors:** Driver, app

**Goal:** View requests already accepted while offline

**Trigger:** Driver clicks on “View Accepted Requests" while offline

**Precondition:** User is logged in and navigated to the driver section

**Postcondition:** On success, a list of accepted requests is shown to the driver

**Basic flow:** 

1. Driver clicks on View Requests button

2. Driver clicks on View Accepted Requests

**Exceptions:**

1.0 No requests are accepted

1.1 Dialog pops up saying no accepted requests exist

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 08.02.01**

**User Story:** As a rider, I want to see requests that I have made while offline.

**Use case name:** OfflineRiderViewRequests

**Participating actors:** Rider, app

**Goal:** View requests that a rider has already made, while offline

**Trigger:** Rider clicks on "View Requests"

**Precondition:** User is logged in and navigated to the rider section

**Postcondition:** On success, a list of all requests made will be visible to the rider

**Basic flow:** 

1. Driver clicks on View Requests button

**Exceptions:**

1.0 No requests have been made

1.1 Dialog shows up telling the driver that there are no requests

1.2 Return to step 1

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 08.03.01**

**User Story:** As a rider, I want to make requests that will be sent once I get connectivity again.

**Use case name:** OfflineRiderAddRequests

**Participating actors:** Rider, app

**Goal:** Add requests while offline that will be sent out when an internet connection is reestablished

**Trigger:** Rider clicks on “Add Requests”

**Precondition:** User is logged in and navigated to the rider section

**Postcondition:** On success, a list of requests will be sent into a queue and sent out once online

**Basic flow:** 

1. Rider clicks on Add Requests button

2. Rider creates a request

3. Request is moved into a queue that will be sent out once online

**Exceptions:**

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 08.04.01**

**User Story:** As a driver, I want to accept requests that will be sent once I get connectivity again.

**Use case name:** OfflineDriverAcceptRequests

**Participating actors:** Driver, app

**Goal:** Accept requests while offline that will be sent out when an internet connection is reestablished

**Trigger:** Driver clicks on “Accept Request” while offline

**Precondition:** User is logged in and navigated to the driver section

**Postcondition:** On success, accepted request is moved into a queue and will be sent out to the Driver when internet connection is established

**Basic flow:** 

1. Driver clicks on View Requests button

2. Driver clicks on a specific request

3. Driver clicks “Accept” on the request

4. Request is sent to a queue 

5. Internet connection is established

6. Request is accepted and sent out to the rider

**Exceptions:**

1.0 No requests are pending

1.1 Dialog shows up telling the driver that there are no pending requests

1.2 Return to step 1

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 10.01.01**

**User Story:** As a rider, I want to specify a start and end geo locations on a map for a request.

**Use case name:** RiderViewStartEndLocations

**Participating actors:** Rider, app

**Goal:** view start and end locations on a map for a request

**Trigger:** Rider clicks on request and selects “view on map

**Precondition:** User is logged in and navigated to the Rider section

**Postcondition:** On success, start and end locations are shown on the map

**Basic flow:** 

1. Rider clicks on View Requests button

2. Rider clicks on a specific request

3. Rider clicks on view on map button

4. Request  start and end locations are shown on map

**Exceptions:**

1.0 No requests are made

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 10.02.01**

**User Story:** As a driver, I want to view start and end geo locations on a map for a request.

**Use case name:** DriverViewStartEndLocations

**Participating actors:** Driver, app

**Goal:** view start and end locations on a map for a request

**Trigger:** Driver clicks on request and selects “view on map”

**Precondition:** User is logged in and navigated to the Driver section

**Postcondition:** On success, start and end locations are shown on the map

**Basic flow:** 

1. Driver clicks on View Requests button

2. Driver clicks on a specific request

3. Driver clicks on view on map button

4. Request  start and end locations are shown on map

**Exceptions:**

1.0 No requests are made

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 1.09.01**

**User Story:** As a rider, I should see a description of the driver's vehicle

**Use case name:** RiderViewDriverVehicleDescription

**Participating actors:** Rider, app

**Goal:** view description of a driver's vehicle

**Trigger:** Rider clicks on driver name

**Precondition:** User is logged in as a Rider and navigated to the View Requests page

**Postcondition:** On success, driver's vehicle description is displayed

**Basic flow:** 

1. Rider clicks on a specific request

2. Rider clicks on a specific driver's name

3. Driver's information, including a description of their vehicle is displayed to the rider

**Exceptions:**

1.0 No requests are made

3.0 Driver has not added a description of their vehicle

3.1 Rider can return to the list of requests and select another driver

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 03.04.01**

**User Story:** As a driver, in my profile I can provide details about the vehicle I drive

**Use case name:** DriverAddVehicleDescription

**Participating actors:** Driver, app

**Goal:** add description of your vehicle

**Trigger:** Driver clicks on Edit Vehicle Info button

**Precondition:** User is logged in as a Driver and navigated to the Profile page

**Postcondition:** On success, driver's vehicle description is saved to the profile

**Basic flow:** 

1. Driver clicks on Edit Vehicle Info button

2. Driver enters the Make, Model, Colour and Year of their vehicle

3. Driver clicks on Save Vehicle Info button

4. Information is saved to the driver's profile via elastic search

**Exceptions:**

3.0 Driver has not entered requisite information into the text fields

3.1 Driver is notified to fill the required fields

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 04.03.01**

**User Story:** As a driver, I should be able filter request searches by price per KM and price.

**Use case name:** DriverFilterRequestByPrice

**Participating actors:** Driver, app

**Goal:** filter request searches by price per kilometre and price

**Trigger:** Driver clicks on the search button

**Precondition:** User is logged in as a Driver and navigated to the Map Activity

**Postcondition:** On success, a list of requests matching the chosen search criteria is shown

**Basic flow:** 

1. Driver enters a specific price or price per km

2. Driver clicks on search button

3. A list of matching requests is shown

**Exceptions:**

1.0 Driver did not enter valid prices (i.e. a negative value)

3.0 No requests matching the search criteria exist

3.1 Empty list is shown to the driver

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 04.04.01**

**User Story:** As a driver, I should be able to see the addresses of the requests.

**Use case name:** DriverSeeRequestAddress

**Participating actors:** Driver, app

**Goal:** See the addresses for a request

**Trigger:** Driver clicks on the View Requests button

**Precondition:** User is logged in as a Driver

**Postcondition:** On success, a list of requests with their addresses is shown

**Basic flow:** 

1. Driver clicks on View Requests button

2. A list of requests along with their addresses is shown to the Driver

**Exceptions:**

1.0 There are no requests to view

1.1 An empty list is shown to the Driver

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***

**US 04.05.01**

**User Story:** As a driver, I should be able to search by address or nearby an address.

**Use case name:** DriverSearchByAddress

**Participating actors:** Driver, app

**Goal:** Return a list of requests within a specified range of a given address

**Trigger:** Driver clicks on the Search button

**Precondition:** User is logged in as a Driver and navigated to the Map

**Postcondition:** On success, a list of requests within the specified address range is returned

**Basic flow:** 

1. Driver enters an address and a distance to search by

2. The driver clicks on the Search button

3. A list that matches the input criteria is returned and shown to the Driver

**Exceptions:**

1.0 Driver enters an invalid address or range

1.1 Driver is notified to input a new address/range

3.0 No requests matching the given address/range exist

3.1 An empty list is shown to the Driver

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**