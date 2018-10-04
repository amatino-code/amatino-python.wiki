_[Documentation](https://github.com/amatino-code/amatino-python/wiki/documentation)_ > LedgerRow

A Ledger Row is a specialised view of a Transaction, delivered as part of a [Ledger](https://github.com/amatino-code/amatino-python/wiki/Ledger) or [Recursive Ledger](https://github.com/amatino-code/amatino-python/wiki/RecursiveLedger). The Ledger Row describes a [Transaction](https://github.com/amatino-code/amatino-python/wiki/Transaction) from the perspective of the [Account](https://github.com/amatino-code/amatino-python/wiki/Account) targeted by the controlling Ledger or Recursive Ledger.

When consuming the Amatino API, you will never encounter a Ledger Row on its own. They are only ever delivered under the ledger_rows key as part of a Ledger or Recursive Ledger object.

## Properties

### `.transaction_id` - _int_

The integer identifier of the [Transaction](https://github.com/amatino-code/amatino-python/wiki/Transaction) this LedgerRow summarises

__Example__: `5346254`

---
### `.transaction_time` - _datetime.datetime_

The time at which the summarised Transaction was or is to be executed

---
### `.description` - _str_

The description of the summarised Transaction

__Example__: `'Recognise receipt of sweet loot'`

---
### `.opposing_account_id` - _Optional[int]_

The integer identifier of the Account to which the opposing [Entry](https://github.com/amatino-code/amatino-python/wiki/Entry) allocates value. Or, if there are more than two Entries party to the summarised Transaction, `None`.

__Example__: `None`

---
### `.opposing_account_name` - _str_

The string name of the `Account` to which the opposing Entry allocates value. If more than two Entries are party to the summarised Transaction, the special reserved word `'[Split Transaction]` is returned.

__Example__: `'Current Assets'`

---
### `.debit` - _decimal.Decimal_

The magnitude of the debit allocated by the Entry party to the Account of the controlling Ledger. If the Entry was a credit, a zero Decimal is returned.

__Example__: `42.20`

---
### `.credit` - _decimal.Decimal_

The magnitude of the credit allocated by the Entry party to the Account of the controlling Ledger. If the Entry was a debit, a zero Decimal is returned.

__Example__: `0`

---
### `.balance` - _decimal.Decimal_

The sum of all previous debits and credits party to the Ledger's controlling Account up until the time of the summarised Transaction, from the beginning of time.

__Example__: `1,000,420`

## Methods

_None_
