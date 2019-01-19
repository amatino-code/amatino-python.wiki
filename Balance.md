_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation) > Balance_


A Balance represents the sum total value of all [Entries](https://github.com/amatino-code/amatino-python/wiki/entries) party to an [Account](https://github.com/amatino-code/amatino-python/wiki/account).


## Properties

### `.session` - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-python/wiki/Session) used to initialise this Balance

---
### `.entity` - [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)

The [Entity](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Entity) to which the Account described by this Balance belongs.

---
### `.time` - _datetime_

The time at which this Balance holds. Transactions before this time are included, and those after are excluded.

_Example_: `datetime.datetime(2019, 1, 18, 21, 4, 43, 557821)`

---
### `.account` - [_Account_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Account)

The Account that this Balance describes. Retrieving the `.account` property causes a new synchronous call to the API, the `Balance` object only stores a reference to the Account ID (the `.account_id` property), not the whole Account object.

---
### `.account_id` - _int_

The integer ID of the Account that this Balance describes.

_Example_: `42`

---
### `.denomination` - [_Denomation_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Denomination)

The denominating unit of this Balance, either a [GlobalUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/GlobalUnit) or a [CustomUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/CustomUnit). Retrieving the `.denomination` property will cause a synchronous call to the API.

---
### `.is_recursive` - _bool_

An assertion that this is not a [RecursiveBalance](https://github.com/amatino-code/amatino-code/amatino-python/wiki/RecursiveBalance)

_Example_: `False`

---
### `.generated_time` - _datetime_

The time at which this Balance object was generated.

_Example_: `datetime.datetime(2019, 1, 18, 21, 4, 43, 557821)`

---
### `.global_unit_id` - _Optional[int]_

The integer identifier of the [GlobalUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/GlobalUnit) denominating this Balance, if any.

_Example_: `5`

---
### `.custom_unit_id` - _Optional[int]_

The integer identifier of the [CustomUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/CustomUnit) denominating this Balance, if any.

_Example_: `None`

---
### `.page` - _int_

The integer number of the page of all potential Ledger data that this Ledger instance presents.

_Example_: `1`


## Methods

### classmethod `.retrieve()` -> Balance

Return a new `Balance` instance. 

#### Parameters

1. entity - [_Entity_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Entity)
2. account - [_Account_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Account)
3. balance_time - _Optional[datetime]_
4. denomination - _Optional[[Denomination](https://github.com/amatino-code/amatino-python/wiki/Denomination)]_

#### Example

```python
balance = Balance.retrieve(
  entity=mega_corp,
  account=cash_account
)
print(balance.magnitude)
```