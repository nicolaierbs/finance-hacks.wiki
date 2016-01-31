How to send notifications for bank account balance and transactions

# Installation
* Check out this maven project
* Edit properties `accountnotification.properties`
   * You need to create a [figo](http://figo.io) account and add your bank account
   * You will also need a [developer account](http://docs.figo.io) to access figo
   * Add all other properties as shown below
* Edit mail properties 
* Verify your properties by running `BalanceInformationRobot`
* Package runnable jar and create a cron job starting the jar

# Properties
There are two properties files
## `accountnotification.properties`
`CLIENT_ID=`
`CLIENT_SECRET=`
`FIGO_USER=`
`FIGO_PASSWORD=`
`ACCOUNT_GIRO=`
`NOTIFICATION_FREQUENCY_DAYS=7`
`MAIL_RECIPIENT=`

## `mailserver.properties`
`MAIL_HOST=`
`MAIL_USER=`
`MAIL_PASSWORD=`

# Results