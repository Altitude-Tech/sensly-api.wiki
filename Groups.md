__Contents__
- [Creating a group](#creating-a-group)
    - [Example](#example)
- [Adding users to a group](#adding-users-to-a-group)
    - [Example](#example-1)
- [Getting data about a group](#getting-data-about-a-group)
    - [Example](#example-2)

## Creating a group
To create a group, a user must be logged in and not already member of an existing group. The user that creates the group will be the group admin.

To create a group via the API, send the following to `/v1/groups` as a POST request:
```json
{
    "name": "$group_name",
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
login_data = {'email': 'bill@example.com',
              'password': 'password'}
group_data = {'name': 'My Group Name'}

r1 = session.post(server % '/tokens')
token = r1.json()['token']
login_data['token'] = token

session.post(server % '/users/login', json=login_data)

r2 = requests.post(server % '/tokens')
token = r2.json()['token']
group_data['token'] = token

r3 = session.post(server % '/groups', json=group_data)
print r3.json()
```

## Adding users to a group
To add a user to the group, send the following to `/v1/groups/add_user` as a POST request. Only a logged in group admin may add users to a group. The user being added to the group cannot be a member of an existing group.
```json
{
    "email": "$user_to_add",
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
login_data = {'email': 'bill@example.com',
              'password': 'password'}
user_data = {'email': 'ben@example.com'}

r1 = session.post(server % '/tokens')
token = r1.json()['token']
login_data['token'] = token

session.post(server % '/users/login', json=login_data)

r2 = requests.post(server % '/tokens')
token = r2.json()['token']
user_data['token'] = token

r3 = session.post(server % '/groups/add_user', json=user_data)
print r3.json()
```
## Getting data about a group
To get data about a group, send a GET request to `/v1/groups`. Only members of the group may access the group's data.

The response to this request if no errors occur will be:
```json
{
	"name": "$group_name",
	"admin": "$group_admin_email",
	"users": [
		{
			"name": "$group_admin_name",
			"email": "$group_admin_email"
		},
		{
			"name": "$group_member_name",
			"email": "$group_member_email"
		}
	],
        "devices": []
}
```

### Example
```python
import requests

session = requests.Session()
server = 'http://sensly.io/v1%s'
login_data = {'email': 'bill@example.com',
              'password': 'password'}

r1 = session.post(server % '/tokens')
token = r1.json()['token']
login_data['token'] = token

session.post(server % '/users/login', json=login_data)

r2 = session.get(server % '/groups')
print r2.json()
```