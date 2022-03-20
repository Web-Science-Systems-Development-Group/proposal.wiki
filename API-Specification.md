# API Specification

This is the specification we will plan on following for our application's REST API.

## Discoverability

All endpoints will point back to their version root (e.g. `/api/v1/`) which returns a list of all the available endpoints you can send requests to. It also returns the URL to the API root (`/api`) which returns each available version of the API. This makes our API fully discoverable but saves bandwidth for the functional endpoints that are frequently used.

## Authentication

This application is planned to support SAML 2.0 as the main and only way to authenticate in its initial release. For this, use the SAML2 SP protocol. More information on this will come later, if necessary.

During development, you may use a basic `Authorization` header on the `/login` endpoint, where the username is the user you want to log into and the password is a shared password set in your application's config file. This method of Authorization should only work on `localhost`, if the password is correct, and if the application was launched in development mode.

Once authenticated, the browser will receive a bearer token. This token can be sent to the API via the header `Authorization: Bearer <token>`. Eventually, this token will expire, the server will no longer recognize it as valid, and they will have to re-authenticate with the IdP. The client should automatically send a request to the `/login` endpoint.

## Modifications

This spec is not necessarily complete. As the app progresses and design choices are made, modifications to the spec may need to be made.

## Map

> `GET api/` - Returns all versions of the API. Used for discoverability.<br>
>> `GET v1/` - Returns all available endpoints. Used for discoverability.<br>
>>> `GET user/` - Gets the current user data. Requires auth. Returns: 200, 401<br>
>>> `PUT user/` - Creates a user. Returns: 201, 400<br>
>>>> `PATCH :id/` - Updates an already existing user. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>> `DELETE :id/` - Deletes an already existing user. Requires auth. Returns: 204, 400, 401, 403, 404<br>
>>>> `GET :id/` - Gets a user. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>> <br>
>>>> `GET login/` - Initiates login for a user via SAML 2.0. Requires NOT auth. Returns: 200, 403<br>
>>>>>`POST verify/` - Verify a given SAML response. Requires NOT auth. Returns: 200, 400, 401, 403<br>
>>>>
>>>> `GET logout/` - Logs out of a user, if logged in. Returns: 200<br>
>>>
>>> `GET classroom/` - Get a list of your current classrooms. Requires auth. Returns: 200, 401, 403<br>
>>> `POST classroom/` - Join a classroom via a classroom code. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>> `PUT classroom/` - Create a classroom. Requires auth. Returns: 200, 400, 401, 403<br>
>>>> `GET :id/` - Get a classroom with a specified ID. If the user is an Instructor, they may get different info from a Student. Requires auth. Returns: 200, 401, 403, 404<br>
>>>> `PATCH :id/` - Update classroom settings. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>> `DELETE :id/` - Delete a classroom. Requires auth. Returns: 204, 401, 403, 404<br>
>>>>> `GET members/` - Get a list of members of this classroom, along with their role and a brief summary of their account. Requires auth. Returns: 200, 401, 403, 404<br>
>>>>> `PUT members/` - Add a user to this classroom. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>>>> `GET :member/` - Get membership information about a specific member of this classroom. Requires auth. Returns: 200, 401, 403, 404<br>
>>>>>> `PATCH :member/` - Update membership status of a specific member of this classroom. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>>>> `DELETE :member/` - Remove a member from this classroom. Can also remove yourself. Requires auth. Returns: 200, 401, 403, 404<br>
>>>
>>> `GET following/` - Get all of the crypto currencies you are currently following. Requies auth. Returns: 200, 401<br>
>>>> `PUT :ticker/` - Start following a given crypto currency. Requires auth. Returns: 200, 401, 404<br>
>>>> `DELETE :ticker/` - Stop following a given crypto currency. Requires auth. Returns: 200, 401, 404<br>
>>>
>>> `GET accounts/` - Get a list of accounts you own. Requires auth. Returns: 200, 401<br>
>>> `PUT accounts/` - Create a new personal account. Managed accounts are done via classrooms. Requires auth. Returns: 200, 400, 401<br>
>>>> `GET :id/` - Get information about a specific account you own or you manage. Requires auth. Returns: 200, 401, 403, 404<br>
>>>> `PATCH :id/` - Update information about your account, or the account you manage. Requires auth. Returns: 200, 401, 403, 404<br>
>>>> `DELETE :id/` - Delete an account, or an account you manage. Requires auth. Returns: 200, 401, 403, 404<br>
>>>
>>> `GET crypto/` - Get a list of crypto currencies. Returns: 200<br>
>>>> `POST :ticker/` - Submits a transaction to be processed for a given crypto currency under a given account. Requires auth. Returns: 202, 401<br>
>>>>> `GET :time/` - Get more detailed data about a given crypto currency for a given timespan. Returns: 200, 404<br>
>>>
>>> `GET leaderboard/` - Get a list of available leaderboards and their titles. Returns: 200<br>
>>>> `GET :id/` - Get all of the top positions on a given leaderboard. If authenticated, returns your position as well. Returns: 200, 404<br>
>>>>> `GET :user/` - Get a specific user's position on the leaderboard. Returns: 200, 404<br>
>>>
>>> `GET news/` - Get the latest crypto currency news. Returns: 200<br>