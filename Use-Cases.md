**US 01.01.01**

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

4. If selected pick up location is invalid

4.1. system displays error

4.2. return to step 3

5. If selected drop off location is invalid

5.1. system displays error

5.2. return to step 5

8. rider does not confirm request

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
2. No open requests

2.1 system tells rider there are no open request

2.2 return to home screen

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
2. No request open

2.1 system tells rider no request exists

2.2 system returns to home screen

3 no request is accepted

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
2. No request exists

2.1 system tells rider no request exists

2.2 system returns to home screen

**Qualities:**

**Constraints:**

**Real map:**

**Includes:**

**Extends:**

**Related artifacts:**

**Notes:**

**Open issues:**

***
