[_Documentation_](https://github.com/amatino-code/amatino-python/wiki/Documentation) > Entry

Entries compose [Transactions](https://github.com/amatino-code/amatino-python/wiki/Transaction). An individual entry allocates some value to an [Account](https://github.com/amatino-code/amatino-python/wiki/Account) as either one of the fundamental [Sides](https://github.com/amatino-code/amatino-python/wiki/Side): a debit or a credit. All together, those debits and credits will add up to zero, satisfying the fundamental double-entry accounting equality.

When consuming the Amatino API, operations involving Entries always occur as part of a Transaction request. For example, when creating a Transaction, you will specify a list of Entry objects under the entries key. You will never send or recieve an Entry object on its own to or from the Amatino API.

Unlike almost all other classes in Amatino Python, Entries are initialised using the native `__init_\_` initialiser rather than through a class method.

## Parameters

### `.side` - _[Side](https://github.com/amatino-code/amatino-python/wiki/Side)_

Either a debit or a credit.

_Example_: `Side.debit`

---
### `.account_id` - _int_

The integer identifier of the [Account](https://github.com/amatino-code/amatino-python/wiki/Account) to which this Entry records value.

_Example_: `42`

---
### `. amount` - _decimal.Decimal_ 

A Decimal absolute magnitude of the value of this Entry

_Example_: `125.23`

---
### `.description`

A string human-readable description of this Entry

_Example_: `'Record deposit component of customer order'`

---
## Initialiser

Unlike most other Amatino Python classes, Entries require the use of their native __init__ initialiser.

#### Parameters

1. side: _[Side](https://github.com/amatino-code/amatino-python/wiki/Side)_
2. amount: _decimal.Decimal_
3. account: _[Account](https://github.com/amatino-code/amatino-python/wiki/Account)_
4. description: _Optional[str]_

#### Example

```python
debit = Entry(
  side=Side.debit,
  amount=Decimal(42),
  account=cash_account
)
```

## Methods

### classmethod `.create_balanced_pair` -> List[Entry]

Return a `list` containing pair of Entries. The two Entries will be in balance. Useful as a shorthand when creating a [Transaction](https://github.com/amatino-code/amatino-python/wiki/Transaction) to which only two [Accounts](https://github.com/amatino-code/amatino-python/wiki/Account) are party.

#### Parameters

1. debit_account: _[Account](https://github.com/amatino-code/amatino-python/wiki/Account)_
2. credit_account: _[Account](https://github.com/amatino-code/amatino-python/wiki/Account)_
3. amount: _decimal.Decimal_
4. description: _Optional[str]_

#### Example

```python
balanced_pair = Entry.create_balanced_pair(
  debit_account=cash_account,
  credit_account=revenue,
  amount=Decimal(42)
)
```

---
### classmethod `.plug()` -> Optional[Entry]

Return an Entry that plugs the balance gap in a set of given Entries. Or, return None if the Entries are already in balance. Handy as a shorthand when you know that the final Entry in a [Transaction](https://github.com/amatino-code/amatino-python/wiki/Transaction) is the remaining imbalance from already calculated Entries.

#### Parameters

1. account: _[Account](https://github.com/amatino-code/amatino-python/wiki/Account)_
2. entries: _List[Entry]_
3. description: _Optional[str]_

#### Example

```python
entry_1 = Entry(Side.debit, Decimal(5), cash_account)
entry_2 = Entry(Side.credit, Decimal(10), revenue_account)

plug_entry = Entry.plug(
  account=receivables,
  entries=[entry_1, entry_2]
)

print(plug_entry.amount)
# Prints '5'
```
