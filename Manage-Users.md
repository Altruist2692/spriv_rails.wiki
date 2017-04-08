Here is the list of Methods which you can use to make API calls to Spriv to manage users.

Instantiate your Spriv client like, 

`spriv_client = Spriv::Client.new`

1. **add_user_to_company** :
  Add a single user to your company. Upon successful completion you will get the ID of the new user. Later you can use this ID to send pairing SMS to that user.

**Options**:
  * strAccount - User Login
  * nClientID - User Company ID
  * strFirstName -  User's first name
  * strLastName - User's last name
  * strEmail - User's email address
  * strMobilePhone - Account’s mobile phone number
  * bAsHTML - true
  * strPersonID - user ID on your company system
  * nStatusID - should be 1
  * nStatusTimeout - should be 0

**Usage** : 
  `spriv_client.add_user_to_company(options)`