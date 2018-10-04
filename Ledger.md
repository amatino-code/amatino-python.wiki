_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation) > Ledger_

A Ledger is a list of [Transactions](https://github.com/amatino-code/amatino-python/wiki/transactions) from the perspective of a particular [Account](https://github.com/amatino-code/amatino-python/wiki/account). Ledgers are ordered by Transaction time, and include a running [Account Balance](https://github.com/amatino-code/amatino-python/wiki/) for every line.

You can request Ledgers in arbitrary [Global](https://github.com/amatino-code/amatino-python/wiki/GlobalUnit) or [Custom Units](https://github.com/amatino-code/amatino-python/wiki/CustomUnit), not just the native unit of the target Account. If you request a Ledger in a unit other than the target Account native unit, Amatino will compute and return unrealised gains and losses.

Amatino will return a maximum total of 1,000 [Ledger Rows](https://github.com/amatino-code/amatino-python/wiki/LedgerRow) per retrieval request. If the Ledger you define spans more than 1,000 rows, it will be broken into pages you can retrieve separately.

Ledger complies with the Python iterator (`__iter__`) and length (`__len__`) protocols, meaning you can iterator over and call `len()` on a Ledger instance.

## Properties

### `.session` - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-python/wiki/Session) used to initialise this Ledger

---
### `.entity` - [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)

The [Entity](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Entity) of which this the data described in this Ledger are members

---
### `.account_id` - _int_

The integer identifier of the [`Account`](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Account) this Ledger describes

_Example_: `420`

---
### `.account` - [_Account_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Account)

The Account that this Ledger describes.

---
### `.denomination` - [_Denomation_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Denomination)

The denominating unit of this Ledger, either a [GlobalUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/GlobalUnit) or a [CustomUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/CustomUnit)

---
### `.start_time` - _datetime_

The earliest Transaction time presented by this Ledger.

---
### `.end_time` - _datetime_

The latest Transaction` time presented by this `Ledger.

---
### `.recursive` - _bool_

An assertion that this is not a [RecursiveLedger](https://github.com/amatino-code/amatino-code/amatino-python/wiki/RecursiveLedger)

_Example_: `False`

---
### `.generated_time` - _datetime_

The time at which this Ledger object was generated.

---
### `.global_unit_id` - _Optional[int]_

The integer identifier of the [GlobalUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/GlobalUnit) denominating this Ledger, if any.

_Example_: `5`

---
### `.custom_unit_id` - _Optional[int]_

The integer identifier of the [CustomUnit](https://github.com/amatino-code/amatino-code/amatino-python/wiki/CustomUnit) denominating this Ledger, if any.

_Example_: `None`

---
### `.page` - _int_

The integer number of the page of all potential Ledger data that this Ledger instance presents.

_Example_: `1`

---
### `.number_of_pages` - _int_

The integer number of pages that in total cover all potential Ledger data meeting the parameters supplied

---
### `.order` - [_LedgerOrder_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/LedgerOrder)

The order in which [LedgerRows] are presented in this Ledger instance, either youngest first or oldest first.

_Example_: `LedgerOrder.YOUNGEST_FIRST`

---
### `.rows` - _List[[LedgerRow](https://github.com/amatino-code/amatino-code/amatino-python/wiki/LedgerRow)]_

A list of LedgerRow instances describing all the Transactions satisfying the parameters supplied to this Ledger

## Methods

### classmethod `.retrieve()` -> Ledger

Return a new `Ledger` instance. 

#### Parameters

1. session - [_Session_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Session)
2. entity - [_Entity_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Entity)
3. account - [_Account_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Account)
4. order - [_LedgerOrder_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/LedgerOrder) (Defaults to `.YOUNGEST_FIRST`)
5. page - _int_ (Defaults to `1`)
6. start_time - _Optional[datetime]_
7. end_time - _Optional[datetime]_
8. denomination - _Optional[[Denomination](https://github.com/amatino-code/amatino-python/wiki/Denomination)]_

#### Example

```python
ledger = Ledger.retrieve(
  session=session,
  entity=mega_corp,
  account=cash_account
)
for row in ledger:
  print(row.balance)
```