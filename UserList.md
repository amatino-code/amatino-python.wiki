_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation)_ > UserList

A User List is a collection of Users for whom the retrieving User has billing responsibility, and who were created using the Amatino API.

The User List excludes Users managed by the [billing dashboard](https://amatino.io/billing/manage-users). See the [User object documentation page](https://github.com/amatino-code/amatino-python/wiki/User) for a description of the distinction between API-created users and those managed by the billing dashboard.

UserList complies with the Python `Sequence` protocol, meaning you can iterate over constituent `Users`, call `len()`, and access elements by integer subscript.

## Properties

### `.generated_time` - _datetime_

The time at which this UserList was computed.

---
### `.number_of_pages` - _int_

The total number of pages required to display the entire UserList. Each UserList instance represents a single page.

_Example_: `3`

---
### `.page` - _int_

The single page this UserList represents.

_Example_: `1`

---
### `.users` - _List[User]_

A list of Users.

---
### `.state` - _State_ enum

The state of the Users in this UserList, either `State.ALL`, `State.DELETED`, or `State.ACTIVE`.

_Example_: `State.ACTIVE`

---
### `.has_more_pages` - _bool_

Boolean indication of whether there are more pages to retrieve to fully display this UserList.

_Example_: `False`

## Methods

### classmethod `.retrieve()` -> UserList

Return a newly created User.

#### Parameters

1. session - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. state - _State_ enum
3. page - `_int_ = 1`

#### Example

```python
from amatino import State, UserList
user_list = UserList.retrieve(
   session=session,
   state=State.ACTIVE
)
```