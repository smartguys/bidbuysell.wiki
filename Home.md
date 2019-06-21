Welcome to the bidbuysell wiki!

# April 7, 2019
* We're using REACT + a fake server [JSON server](https://github.com/typicode/json-server) for the back-end

### Milestones:
1. Build E/R diagram of database
2. Build wireframes of the front-end 
3. Start building pages 
    * home page
    * products page (search results): button to report if no item available
    * product listing page (buyer view and seller view) : in the seller view seller can choose buyer once listing over
    * registration page
    * login page
    * submit request to sell page 
    * user panel (super-user, ordinary):
      * super-user: management of complaints, users, products, taboo word list, messaging, transaction statistics
      * ordinary-user: transaction history (buying page, selling page -> link to sell request), messaging (messaging between friends), account management, friends list 
    * feedback page : shows feedback profile for any user (default: user him/herself)
    * leave feedback page : a link to this is provided next to purchase transactions (consider bidirectional rating feature)

### Links/Tutorials:
* https://github.com/typicode/json-server

### Possible creative extensions:
* shipping/delivery 
* trading option for payment 

## Deadlines: 
4/10/19
* Nabil: Wireframes/stories
* Angelique: ER Diagrams (Products)
* Ramon: ER Diagrams (Users) 
* Eric: JSON-server get a demo working with fake schema 

# April 14, 2019 
Phase II Report Details
[Google Doc Link](https://docs.google.com/document/d/1UKqRfXSnGldIZFlfue3Ed7mKeXrhesuT-a9163MqKkM/edit?ts=5cb35470)
 1. Introduction
    an overall picture of the system using collaboration class diagram 

 2. All use cases
    *Scenarios for each use case: normal AND exceptional scenarios
    * Collaboration or sequence class diagram for each use case ?? 
    * State diagram for each case 

 3. E-R diagrams for the entire system attributes and key for each class should be provided

 4. Detailed design:
    for EVERY method use pseudo-code to delineate the input/output and main functionalities
    1. User management functions
       * login
       * submitApplication
       * approveApplication 
       * logout 
       * editProfile

    2. user account details
       * seeWarnings
       * seeTransactionHistory 
       * currentlyBuying
       * currentlySelling 

 5. System screens:
    demonstrate major GUI screens of the system and a prototype of one functionality of your own choice.

 6. Minutes of group meetings 

 7. Address of the git repo (github, gitlab, bitbucket, etc) of your team's work so far - put all materials including this report there

## Deadlines: 
4/17/19
* Nabil: update Wireframes/stories, front-end for user management for testing 
* Angelique: ER Diagrams, Collaboration Class Diagram 
* Ramon: Build User Management functions
* Eric: User authentication with user session 
  * User Sessions 
  * user_id
  * session_id "_____" 
  * expiration
Next Meeting: Wednesday after Software Engineering 

## May 11, 2019
**1.  Front End (Pages):**

**Nabil**
- [X] Homepage
- [X] Login Page
- [X] Apply Page

**Angelique**
- [ ] My Account Overview Page
- [ ] My Account Buying Page
- [ ] My Account Selling Page
- [ ] My Account Messages Page
- [ ] My Account New Messages Page
- [ ] My Account Edit Profile Page
- [ ] My Account Transaction History Page
- [ ] My Account Friends Page 

- [ ] Administrator User Management Page
- [X] Administrator Application Management Page
- [ ] Administrator Listing Management Page
- [ ] Administrator Transactions Management Page 

**Nabil**
- [X] New Item Selling Page
- [X] Listing Search Results Page
- [X] Individual Listing Page 
- [X] Listing Leave Feedback Page
- [ ] Listing View Feedback Page 

**2. Backend (Models and Routes)**

**Nabil**
- [ ] User Model: 
    - [X] Create User
    - [ ] Modify User Type
    - [ ] Manage User (active, suspend etc.) 
    - [ ] Delete user 
    - [X] Get specific user
    - [X] Get all users 
    - [X] Sign in

**Nabil**
- [ ] Applications Model
    - [X] Create Application
    - [X] Update Application Status
    - [X] Application -> User
    - [X] Reject Application 
    - [X] Get specific Application
    - [X] Get all applications 
    - [ ] Delete application 

**Ramon**
- [ ] Listing Model
    - [X] Create listing
    - [X] Update listing status: approve/reject
    - [ ] ~~Delete listing~~
    - [X] Get all listing
    - [X] Get specific listing
    - [X] Get listings match search query 
    - [ ] ~~Update listing details~~
    - [X] Update listing status
    - [X] Submit bid to listing
    - [X] Get all bidders 
    - [ ] Get winning bidder
    - [X] Listing -> Transaction 

**Eric**
- [ ] MessageThread Model
    - [ ] Create new message thread
    - [ ] Add user to message thread
    - [ ] Remove user from message thread
    - [ ] Get users in message thread
    - [ ] Get all messages
    - [ ] Get messages for certain user
    - [ ] Get specific message
    - [ ] Create (add) new message
    - [ ] Delete message

**Eric**
- [ ] Feedback Model
    - [ ] Submit feedback
    - [ ] Get listing feedback
    - [ ] Get all user feedback
    - [ ] Update feedback
    - [ ] Delete feedback 

**Ramon**
- [ ] Transactions Model
    - [X] New transaction
    - [X] Get specific transaction
    - [X] Get all transaction by user
    - [X] Get all transactions by date/user
    - [X] Get all transactions
    - [ ] Delete transaction

**Eric**
- [ ] Notification Model
    - [ ] Create notification
    - [ ] Update notification
    - [ ] Get notification
    - [ ] Delete notification 

3. Connections
- [X] Home Page
- [X] Search Results
- [ ] Search Result Filters
- [X] Login
- [ ] Logout
- [X] Application
- [X] View Listing
- [ ] Choose listing winner
- [X] Submit Bid
- [X] My Account Overview Page
- [ ] My Account Buying Page
- [ ] My Account Selling Page
- [ ] My Account Messages Page
- [ ] My Account New Messages Page
- [ ] My Account Edit Profile Page
- [ ] My Account Transaction History Page
- [ ] My Account Friends Page 
- [ ] Administrator User Management Page
- [X] Administrator Application Management Page
- [X] Administrator Listing Management Page
- [ ] Administrator Transactions Management Page 
- [ ] Leave feedback page

We also have to secure the routes but for now just make them. The above splits are just suggestions. 





