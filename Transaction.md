[_Documentation_](https://github.com/amatino-code/amatino-python/wiki/Documentation) > Transaction

A Transaction is an exchange of value between two or more Accounts. For example, the raising of an invoice, the incrurring of a liability, or the receipt of a payment. Many Transactions together, each touching the same Account, form an Account Ledger, and the cumulative sum of the Transactions form an Account Balance.

Transactions are composed of Entries, each of which includes a debit or credit (The fundamental Sides). The sum of all debits and credits in all the Entries that compose a Transaction must always equal zero.

Transactions may be retrieved and created in arbitrary units, either a Global Units or Custom Units. Amatino will transparently handle all unit conversions. For example, a Transaction could be created in Australian Dollars, touch an Account denominated in Pounds Sterling, and be retrieved in Bitcoin.

## Properties

### `.session` - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The underlying credentials used to retrieve this Transaction instance

---
### `.entity` - [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)

The Entity which this Transaction describes
---
### `.time` - _datetime_

The time at which this Transaction was or is to be executed

---
### `.description` - _str_

A human-friendly description of this Transaction

_Example_: `'Recognise receipt of sweet loot'`

---
### `.entries` - _List[[Entry](https://github.com/amatino-code/amatino-python/wiki/Entry)]_

A list Entry instances that comprise this Transaction

---
### `.global_unit_id` - _Optional[int]_

The integer identifier of the [GlobalUnit](https://github.com/amatino-code/amatino-python/wiki/GlobalUnit) that denominates this Transaction, if any

_Example_: `5`

---
### `.customer_unit_id` - _Optional[int]_

The integer identifier of the [CustomUnit](https://github.com/amatino-code/amatino-python/wiki/CustomUnit) that denominations this Transaction, if any

_Example_: `None`

---
### `.denomination` - [_Denomination_](https://github.com/amatino-code/amatino-python/wiki/Denomination)

The unit denominating this Transaction - Either a [GlobalUnit](https://github.com/amatino-code/amatino-python/wiki/GlobalUnit) or [CustomUnit](https://github.com/amatino-code/amatino-python/wiki/CustomUnit)

## Methods

### classmethod `.create()` -> Transaction

Return a new Transaction, created using the supplied parameters

#### Parameters

1. session: [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. entity: [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)
3. time: _datetime_
4. entries: _List[[Entry](https://github.com/amatino-code/amatino-python/wiki/Entry)]_
5. denomination: [_Denomination_](https://github.com/amatino-code/amatino-python/wiki/Denomination)
6. description: _Optional[str]_

#### Example

```python
transaction = Transaction.create(
  session=session,
  entity=mega_corp,
  time=datetime.utcnow(),
  entries=[
    Entry(Side.debit, Decimal(10), asset_account),
    Entry(Side.credit, Decimal(5), liability_account),
    Entry(Side.credit, Decimal(5), another_account)
  ]
  denomination=USD
)
```

---
### classmethod `.retrieve()` -> Transaction

Return an existing Transaction.

Note that a Denomination is required - A Transaction may touch Accounts with heterogenous denominations, a circumstance under which default behaviour would be non-deterministic. Therefore, you are required to explicitly provide the denomination with which you wish to view the Transaction. You can get a convenient reference to `.denomination` from `Account` and other `Transaction` instances.

#### Parameters

1. session: [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. entity: [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)
3. id_: _int_
4. denomination: Denomination

#### Example

```python
transaction = Transaction.retrieve(
  session=session,
  entity=mega_corp,
  id_=458923,
  denomination=USD
)
```

---
### `.update()` -> Transaction

Return an updated Transaction. *NB:* The Transaction instance is *not* updated in place. The updated Transaction is returned.

All parameters are optional. Those that you do not supply will be set to existing values.

#### Parameters

1. time: _Optional[datetime]_
2. entries: _Optional[List[[Entry](https://github.com/amatino-code/amatino-python/wiki/Entry)]]_
3. denomination: _Optional[[Denomination](https://github.com/amatino-code/amatino-python/wiki/Denomination)]_
4. description: _Optional[str]_

#### Example

```python
updated_transaction = existing_transaction.update(
  description='New, fancier description',
  time=datetime.utcnow()
)
```

---
### `.delete()` -> None:

Return `None` after destroying this Transaction, such that it will be no longer included in any view of this Entity's accounting information.

#### Parameters

_None_

#### Example

```python
existing_transaction.delete()
```



