# Standards

* Arrow functions everywhere
* Stateless components preferred if possible

# Schema 

## Tables 

* User Table: User + Auth information + Status
   * id (Primary Key)
   * Username 
   * Name
   * Auth_token 

* Contact-Means Table: Phone, SMS, Slack, etc. (You can have several preferred contact selections)
   * user_id (You can have multiple per person)
   * contact_mean

* Contact-Information Table: Contact usernames/information (Phone #, Slack ID)
   * user_id 
   * contact_mean
   * contact_value
