_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation) > Account_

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
### `.parent_id` - _Optional[int]_ (_int_ or _`None`_)

The identifier of this Account's parent, if there is one

_Example_: `154`

---
### `.parent` - _Optional[[Account](https://github.com/amatino-code/amatino-python/wiki/)]_ ([_Account_](https://github.com/amatino-code/amatino-python/wiki/Account) or `_None_`)

The parent of this Account, if it has one

---
### `.global_unit_id` - _Optional[int]_ (_int_ or _`None`_)

The identifier of this Account's denominating Global Unit, or `none` if this Account is denominated by a Custom Unit

_Example_: `5`

---
### `.custom_unit_id` - _Optional[int]_ (_int_ or _`None`_)

The identifier of this Account's denominating Custom Unit, or `none` if this Account is denominated by a Global Unit

_Example_: `none`

---

### `.denomination` - _Denomination_

The denominating unit of this Account, either a GlobalUnit or a CustomUnit.

_Example_: See Denomination

---

### `.counterPartyEntityId` - _Optional[str]_ (_str_ or _`None`_)

The identifier of an Entity identified as a counter-party to this Account, if any

_Example_: `None`

---
### `.description` - _str_

Friendly description of this Account

_Example_: `"Sweet loot from accounting API subscriptions"`

---
### `.color` - [_Color_](https://github.com/amatino-code/amatino-python/wiki/Color)

Hex colour value associated with this Account, stored in an instance of [Color](https://github.com/amatino-code/amatino-python/wiki/Color)

_Example_: See [Color](https://github.com/amatino-code/amatino-python/wiki/Color)

## Methods

### classmethod `.create()` -> Account

Create a new Account

#### Parameters

1. session: [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. entity: [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)
3. name: _str_
4. am_type: [_AMType_](https://github.com/amatino-code/amatino-python/wiki/AMType)
5. denomination: [_Denomination_](https://github.com/amatino-code/amatino-python/wiki/Denomination)
6. description: _Optional[str]_
7. parent: [_Optional[Account]_](https://github.com/amatino-code/amatino-python/wiki/Account)
8. counter_party: [_Optional[Entity]_](https://github.com/amatino-code/amatino-python/wiki/Entity)
9. color: [_Optional[Color]_](https://github.com/amatino-code/amatino-python/wiki/Color)

#### Example

```python
cash_on_hand = Account.create(
  session=session,
  entity=mega_corp,
  description='Cash on hand',
  am_type=AMType.asset,
  denomination=USD
)
```
---
### classmethod `.retrieve()` -> Account

Retrieve an existing Account.

#### Parameters

1. session: [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. entity: [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)
3. account_id: _int_

#### Example

```python
cash_on_hand = Account.retrieve(
  session=session,
  entity=mega_corp,
  account_id=42
)
```
---
### `.update()` -> Account

Update this Account with new metadata. *NB:* The Account instance is *not* updated in place. A new instance of Account is returned, containing the prescribed changes.

All parameters are optional. Any parameter that you do not provide will be assigned the existing Account value.

#### Parameters

1. name: _Optional[str]_
2. am_type: [_Optional[AMType]_](https://github.com/amatino-code/amatino-python/wiki/AMType)
3. parent: [_Optional[Account]_](https://github.com/amatino-code/amatino-python/wiki/Account)
4. description: _Optional[str]_
5. denomination: [_Optional[Denomination]_](https://github.com/amatino-code/amatino-python/wiki/Denomination)
6. counterparty: [_Optional[Entity]_](https://github.com/amatino-code/amatino-python/wiki/Entity)
7. color: [_Optional[Color]_](https://github.com/amatino-code/amatino-python/wiki/Color)

#### Example

```python
updated_account = cash_on_hand.update(
  description='An updated, Mk 2.0, revised, epic description'
)
```

---
### `.delete()`

Not yet implemented.