# API Specification

This is the specification we will plan on following for our application's REST API.

## Discoverability

All endpoints will point back to their version root (e.g. `/api/v1/`) which returns a list of all the available endpoints you can send requests to. It also returns the URL to the API root (`/api`) which returns each available version of the API. This makes our API fully discoverable but saves bandwidth for the functional endpoints that are frequently used.

## Authentication

The user is able to authenticate via Google, using Firebase. To create an account, send a `GET` request to `/api/v1/user`, with the Google access token in the Authorization header using `Bearer` mode (e.g. `Authorization: Bearer abcd...xyz`). This will return basic account information (namely the account object ID). That ID is then used for other actions related to your account.

Every time you need to access a protected API endpoint, just include the Google authorization token the same way you did when initially creating the account.

## Modifications

This spec is not necessarily complete. As the app progresses and design choices are made, modifications to the spec may need to be made.

## Map

> `GET api/` - Returns all versions of the API. Used for discoverability.<br>
>> `GET v1/` - Returns all available endpoints. Used for discoverability.<br>
>>> `GET user/` - Gets the current user data. Requires auth. Returns: 200, 401<br>
>>>> `PATCH :id/` - Updates an already existing user. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>> `DELETE :id/` - Deletes an already existing user. Requires auth. Returns: 204, 400, 401, 403, 404<br>
>>>> `GET :id/` - Gets a user. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>>> `GET following/` - Get all of the crypto currencies you are currently following. Requies auth. Returns: 200, 401<br>
>>>>>> `PUT :ticker/` - Start following a given crypto currency. Requires auth. Returns: 200, 401, 404<br>
>>>>>> `DELETE :ticker/` - Stop following a given crypto currency. Requires auth. Returns: 200, 401, 404<br>
>>>
>>> `GET classroom/` - Get a list of your current classrooms. Requires auth. Returns: 200, 401, 403<br>
>>> `PUT classroom/` - Create a classroom. Requires auth. Returns: 200, 400, 401, 403<br>
>>>> `POST :code/` - Join a classroom via a classroom code. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>> `GET :id/` - Get a classroom with a specified ID. If the user is an Instructor, they may get different info from a Student. Requires auth. Returns: 200, 401, 403, 404<br>
>>>> `PATCH :id/` - Update classroom settings. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>> `DELETE :id/` - Delete a classroom. Requires auth. Returns: 204, 401, 403, 404<br>
>>>>> `GET members/` - Get a list of members of this classroom, along with their role and a brief summary of their account. Requires auth. Returns: 200, 401, 403, 404<br>
>>>>> `PUT members/` - Add a user to this classroom. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>>>> `GET :member/` - Get membership information about a specific member of this classroom. Requires auth. Returns: 200, 401, 403, 404<br>
>>>>>> `PATCH :member/` - Update membership status of a specific member of this classroom. Requires auth. Returns: 200, 400, 401, 403, 404<br>
>>>>>> `DELETE :member/` - Remove a member from this classroom. Can also remove yourself. Requires auth. Returns: 200, 401, 403, 404<br>
>>>
>>> `GET wallets/` - Get a list of wallets you own. Requires auth. Returns: 200, 401<br>
>>> `PUT wallets/` - Create a new personal wallet. Managed wallets are done via classrooms. Requires auth. Returns: 200, 400, 401<br>
>>>> `GET :address/` - Get information about a specific wallet you own or you manage. Requires auth. Returns: 200, 401, 403, 404<br>
>>>> `PATCH :address/` - Update information about your wallet, or the wallet you manage. Requires auth. Returns: 200, 401, 403, 404<br>
>>>> `DELETE :address/` - Remove yourself from a wallet that you are a member of. Requires auth. Returns: 200, 401, 403, 404<br>
>>>
>>> `GET crypto/` - Get a list of crypto currencies. Returns: 200<br>
>>>> `POST :ticker/` - Submits a transaction to be processed for a given crypto currency under a given account. Requires auth. Returns: 202, 401<br>
>>>
>>> `GET leaderboard/` - Get all of the top positions on a the leaderboard. If authenticated, returns your position as well. Returns: 200, 404<br>
>>>> `GET :user/` - Get a specific user's position on the leaderboard. Returns: 200, 404<br>
>>>
>>> `GET news/` - Get the latest crypto currency news. Returns: 200<br>