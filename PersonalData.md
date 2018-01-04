This is an overview of the personal data we collect directly on elmah.io and why we do it.

## User

|Field|Description|
|-|-|
|Email|We collect user email in order to send them help during their trial, mails when new errors are logged in their subscription, daily digest and other types of emails that the user opts-in to.|
|ProviderName|We store the name of the social provider used to log in on elmah.io, to be able to log users in next time they try from the same provider and to avoid problems where two social accounts would user same user id|
|Created|A date and time is stored on all users in order to see when their trial expires|
|LastLoggedIn|The last time the user logged in is stored to show organization admins if their users log in or not and not optimize the search user feature to show results from people the logged in first|
|Name|The users name is stored in order to show a name rather than an email througout both the UI and the notification channels (mail, Slack, etc.).|
|Timezone|Timezone is used throughout the UI to make sure that dates are handled correct. We store everything in UTC, but need the timezone to convert back to the users time.|
|FailedLoginAttempts|When a login using username/password fails, we increment a counter on the user.|

## Organization

|Field|Description|
|-|-|
|Name|The name of the organization is stored to be able to generate a correct invoice and to show in different locations on the UI.|
|Created|A date and time is stored on all organizations in order to see when their trial expires|
|CompanyName|The name of the organization is stored to be able to generate a correct invoice and since users want their organization named differently than their company name (like if they have more organization on a single company).|
|Address|The address of the organization is stored to be able to generate a correct invoice.|
|Zipcode|The zipcode of the organization is stored to be able to generate a correct invoice.|
|City|The city of the organization is stored to be able to generate a correct invoice.|
|Country|The country of the organization is stored to be able to generate a correct invoice.|
|Vat|The vat of the organization is stored to be able to generate a correct invoice.|
