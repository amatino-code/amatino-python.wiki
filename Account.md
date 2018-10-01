Documentation > Account

_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Entity) > Account_

An Account is collection of related economic activity. For example, an Account might represent a bank account, income from a particular client, or entity equity. Many Accounts together compose an Entity.

Accounts themselves are composed of Transactions, and the sum of constituent transactions yield an Account Balance.

The Accounts that compose an Entity may be viewed together as part of the Tree.

## Properties

### `.id_` - _int_

An identifier for this account, unique within an Entity. Note the trailing underscore, necessary to prevent clobbering of Python's inbuilt `id` property.

_Example_: `42`

---
### `.session` - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-python/wiki/Session) used to initialise this Account

---
### `.entity` - [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)

The [Entity](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Entity) of which this Account is a member

---
### `.name` - _str_

A friendly name for this Account

_Example_: `"Subscription revenue"`

---
### `.am_type` - [_Type_](https://github.com/amatino-code/amatino-python/wiki/Type)

The Amatino type of the Account, one of `.asset`, `.liability`, `.income`, `.expense` or `.equity`

_Example_: `Type.income`

---
### `.parentAccountId` - _int_ or _`None`_

The identifier of this Account's parent, if there is one

_Example_: `154`

---
### `.global_unit_id` - _int_ or _`None`_

The identifier of this Account's denominating Global Unit, or `none` if this Account is denominated by a Custom Unit

_Example_: `5`

---
### `.custom_unit_id` - _int_ or _`null`_

The identifier of this Account's denominating Custom Unit, or `none` if this Account is denominated by a Global Unit

_Example_: `none`

---

### `.denomination` - `Denomination`

The denominating unit of this Account, either a GlobalUnit or a CustomUnit.

_Example_: See Denomination

---

### `.counterPartyEntityId` - _str_ or _`None`_

The identifier of an Entity identified as a counter-party to this Account, if any

_Example_: `None`

---
### `.description` - _str_

Friendly description of this Account

_Example_: `"Sweet loot from accounting API subscriptions"`

---
### `.colour` - _str_

Hex colour value associated with this Account

_Example_: `"#FFFFFF"`

## Methods

[Under Construction]
