

Here, the development of the front-end portion of the RideShare application will be documented.
***

## Cognito Authentication
AWS Cognito is utilized within Rideshare Client's Authentication Service to authenticate existing users within the Cognito User Pool.
Upon registration with valid credentials, user details (including password) are passed to server-side, where username and password is registered within the Cognito User Pool, and all registered details except password are stored in the relevant database table.

### Implementation Details
* auth.service.ts is the core Authentication Service communicating with AWS Cognito and persisting logged in user.

* When a user attempts to log-in the authenticate(email, password) method is called, internally consulting AWS Cognito to verify existence of passed credentials within specified User Pool.
* If credentials confirmed, request is sent to back-end to retrieve full user information for given email.
* If credentials do not exist, appropriate error messages are displayed.


## Resources 
* [AWS Cognito](https://aws.amazon.com/cognito/)