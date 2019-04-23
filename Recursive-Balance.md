_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation) > Recursive Balance_


A Recursive Balance represents the sum total value of all [Entries](https://github.com/amatino-code/amatino-python/wiki/entries) party to an [Account](https://github.com/amatino-code/amatino-python/wiki/account), and all of that Account's children.


## Properties

### `.session` - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-python/wiki/Session) used to initialise this RecursiveBalance

---
### `.entity` - [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)

The [Entity](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Entity) to which the Account described by this RecursiveBalance belongs.

---
### `.time` - _datetime_

The time at which this RecursiveBalance holds. Transactions before this time are included, and those after are excluded.

_Example_: `datetime.datetime(2019, 1, 18, 21, 4, 43, 557821)`

---
### `.account` - [_Account_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Account)

The Account that this RecursiveBalance describes. Retrieving the `.account` property causes a new synchronous call to the API, the `RecursiveBalance` object only stores a reference to the Account ID (the `.account_id` property), not the whole Account object.

---
### `.account_id` - _int_

The integer ID of the Account that this Balance describes.

_Example_: `42`

---
### `.denomination` - [_Denomation_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Denomination)

The denominating unit of this RecursiveBalance, either a [GlobalUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/GlobalUnit) or a [CustomUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/CustomUnit). Retrieving the `.denomination` property will cause a synchronous call to the API.

---
### `.is_recursive` - _bool_

An assertion that this is a [RecursiveBalance](https://github.com/amatino-code/amatino-code/amatino-python/wiki/RecursiveBalance).

_Example_: `True`

---
### `.generated_time` - _datetime_

The time at which this RecursiveBalance object was generated.

_Example_: `datetime.datetime(2019, 1, 18, 21, 4, 43, 557821)`

---
### `.global_unit_id` - _Optional[int]_

The integer identifier of the [GlobalUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/GlobalUnit) denominating this RecursiveBalance, if any.

_Example_: `5`

---
### `.custom_unit_id` - _Optional[int]_

The integer identifier of the [CustomUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/CustomUnit) denominating this RecursiveBalance, if any.

_Example_: `None`

## Methods

### classmethod `.retrieve()` -> RecursiveBalance

Return a new `RecursiveBalance` instance. 

#### Parameters

1. entity - [_Entity_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Entity)
2. account - [_Account_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Account)
3. balance_time - _Optional[datetime]_
4. denomination - _Optional[[Denomination](https://github.com/amatino-code/amatino-python/wiki/Denomination)]_

#### Example

```python
recursive_balance = RecursiveBalance.retrieve(
  entity=mega_corp,
  account=cash_account
)
print(recursive_balance.magnitude)
```