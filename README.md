========================================
1. CREATE USER
========================================

{
  "adId": "V12369852",
  "groupCode": "BIZ",
  "firstName": "Rahul",
  "lastName": "Patil",
  "designation": "Manager",
  "mobilePhone": "9876543210",
  "emailId": "rahul.patil123@example.com",
  "officeAddress": "Navi Mumbai",
  "primaryRoleCode": "CHANNEL_MANAGER"
}


========================================
2. UPDATE USER
========================================

{
  "adId": "V123698522",
  "userCreationRequest": {
    "adId": "V123698522",
    "groupCode": "BANK_IT",
    "firstName": "Rohit",
    "lastName": "Patil",
    "designation": "Software Engineer",
    "mobilePhone": "9876543210",
    "emailId": "rohit125@example.com",
    "officeAddress": "Navi Mumbai",
    "primaryRoleCode": "CHANNEL_MANAGER"
  }
}


========================================
3. SECONDARY ROLE ASSIGNMENT
========================================

{
  "adId": "V12369852",
  "secondaryRoleAssignment": {
    "secondaryRoleCode": "ONBOARDING_MANAGER",
    "secondaryAdId": "V123698522",
    "fromDate": 1795824000000,
    "toDate": 1827360000000,
    "remarks": "Secondary role assignment"
  }
}


========================================
4. RELIEVED STATUS - TRUE
========================================

{
  "adId": "V12369852",
  "relievedStatus": true
}


========================================
5. RELIEVED STATUS - FALSE
========================================

{
  "adId": "V12369852",
  "relievedStatus": false
}


========================================
6. ACTIVATION
========================================

{
  "adId": "V12369852",
  "status": "Active"
}


========================================
7. INACTIVATION
========================================

{
  "adId": "V12369852",
  "status": "Inactive"
}
