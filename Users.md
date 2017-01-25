The users API is for managing a user's account and its associated details.

__Contents__
- [Creating a new account](#creating-a-new-account)
    - [Example](#example)
- [Logging in](#logging-in)
    - [Example](#example-1)
- [Retrieving user details](#retrieving-user-details)
    - [Example](#example-2)
- [Updating user details](#updating-user-details)
    - [Example](#example-3)
- [Resetting a password](#resetting-a-password)
    - [Example](#example-4)
- [Logging out](#logging-out)
    - [Example](#example-5)


## Creating a new account
To create an account, send the following to `/v1/users` with a POST request:
```json
{
	"name": "$name",
	"email": "$email",
	"password": "$password",
	"token": "$token"
}
```

The response to this request if no errors occur will be:
```json
{
	"result": "success"
}
```

### Example
```python
import requests

server = 'http://sensly.io/v1%s'
create_data = {'name': 'Bill',
               'email': 'bill@example.com',
               'password': 'password'}

r1 = requests.post(server % '/tokens')
token = r1.json()['token']
create_data['token'] = token

r2 = requests.post(server % '/users', json=create_data)
print r2.json()
```

## Logging in
To log in via the API, send the following to `/v1/users/login` using a POST request:
```json
{
	"email": "$email",
	"password": "$password",
	"token": "$token"
}
```

The response to this request if no errors occur will be:
```json
{
	"result": "success"
}
```
### Example
```python
import requests

session = requests.Session()
server = 'http://sensly.io/v1%s'
login_data = {'email': 'bill@example.com'
              'password': 'password'}

r1 = session.post(server % '/tokens')
token = r1.json()['token']
login_data['token'] = token

r2 = session.post(server % '/users/login', json=login_data)
print r2.json()
```

## Retrieving user details
To get a user's details, send a GET request to `/v1/users`. This action requires a user to be logged in and will return the details of the currently logged in user.

The response to this request if no errors occur will be:
```json
{
	"name": "$name",
	"password": "$password"
}
```
### Example
```python
import requests

session = requests.Session()
server = 'http://sensly.io/v1%s'
login_data = {'email': 'bill@example.com'
              'password': 'password'}

r1 = session.post(server % '/tokens')
token = r1.json()['token']
login_data['token'] = token

session.post(server % '/users/login')

r2 = session.get(server % '/users')
print r2.json()
```

## Updating user details
To update a user's details, send the following to `/v1/users` as a PUT request. This requires a user to be logged in.
```json
{
	"name": "$new_name",
	"token": "$token"
}
```

The attributes of a user that can currently be updated are: `name`.

The response to this request if no errors occur will be:
```json
{
	"name": "$new_name"
}
```

### Example
```python
import requests

session = requests.Session()
server = 'http://sensly.io/v1%s'
login_data = {'email': 'bill@example.com'
              'password': 'password'}
update_data = {'name': 'Bob'}

r1 = session.post(server % '/tokens')
token = r1.json()['token']
login_data['token'] = token

session.post(server % '/users/login', json=login_data)

r2 = session.post(server % '/tokens')
token = r2.json()['token']
update_data['token'] = token

r3 = session.put(server % '/users', json=update_data)
print r3.json()
```

## Resetting a password
*This describes an action that is under development and may not work at this time.*

### Example

## Logging out
To log out via the API, send a POST request to `/api/users/logout`.

The response to this request if no errors occur will be:
```json
{
	"result": "success"
}
```

### Example
```python
import requests

session = requests.Session()
server = 'http://sensly.io/v1%s'
login_data = {'email': 'bill@example.com'
              'password': 'password'}

r1 = session.post(server % '/tokens')
token = r1.json()['token']
login_data['token'] = token

session.post(server % '/users/login', json=login_data)

r2 = session.post(server % '/users/logout')
print r2.json()
```