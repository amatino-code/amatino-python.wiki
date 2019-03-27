_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation)_ > User

A User is a human producer and consumer of data stored by Amatino. When you create an Amatino account at [Amatino.io](https://amatino.io), a User is generated in your name. You can create other Users at will to serve the needs of your application. For example, you might wish to create an Amatino User to associate with each end-user of your application, in order to link financial information stored in Amatino with that end-user.

Users created via the Amatino API cannot login or otherwise interact with the [amatino.io](https://amatino.io) website in any way. They are not eligbile to receive customer support from us directly (though you are most welcome to request customer support to assist you with users you create), and don't generate associated [discussion forum accounts](https://amatino.io/discussion). You have absolute control over their lifecycle. They can make requests to the Amatino API on their own behalf.

Generally, if you are creating User accounts for your fellow developers, you will want to do so in your [billing dashboard](https://amatino.io/billing/dashboard). Doing so will allow them to manage their password, post to the discussion forums, and contact us for support. If you are creating Users to manage financial data inside your application, you will want to do so via the Amatino API.

Users and [Entities](https://github.com/amatino-code/amatino-python/wiki/Entity) are woven together using permission graphs. Any User may be granted read and or write access to any [Account](https://github.com/amatino-code/amatino-python/wiki/Account) in any Entity, whether they were created in the billing dashboard or via the Amatino API.

If you are on a Fixed Price plan, each additional user you create in the Amatino API will count towards your monthly bill. If you are on a Pay Per Use plan, creating additional Users incurs no direct marginal cost. You can change your plan at any time.

## Properties

### `.id_` - _int_

The integer identifier of this Amatino user. Unique across all of Amatino.

_Example_: `572423945834412`

---
### `.email` - _Optional[str]_

The email address of this User. If the User is a white-label user created via the Amatino API, this value will be `None`.

_Example_: `clever@cookie.org`

---
### `.name` - _Optional[str]_

The name of this User. If the User is a white-label user created via the Amatino API, this value may be `None`.

_Example_: `'Tony Stark'`

---
### `.handle` - _Optional[str]_

A nickname for this User. This value will be `None`.

_Example_: `'Ironman`'

### `.avatar_url` - _Optional[str]_

The URL of an image representing this User. If the User is a white-label user created via the Amatino API, this value will be `None`.

_Example_: `None`

## Methods

### classmethod `.create()` -> User

Return a newly created User.

#### Parameters

1. session - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. secret - _str_
3. name - _Optional[str]_
4. handle - _Optional[str]_

#### Example

```python
elon = User.create(
  session=session,
  secret='very good passphrase',
  name='Elon Musk'
)
```

---
### classmethod `.retrieve()` -> User

Return an existing User

#### Parameters

1. session - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. id_ - _int_

#### Example

```python
elon = User.retrieve(
  session=sessionl
  id_=8973009721414582153
)
```

---
### `.delete()` -> None

Delete this User.

#### Parameters

None.

#### Example

```python
elon = User.retrieve(
  session=sessionl
  id_=8973009721414582153
)

elon.delete()
```