_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation) > TransactionVersionList_

Amatino retains a version history of every [Transaction](https://github.com/amatino-code/amatino-python/wiki/Transaction). That history allows you to step backwards and forwards through changes to the accounting information describing an [Entity](https://github.com/amatino-code/amatino-python/wiki/Entity). To view the history of a Transaction, you can retrieve a Transaction Version List.

UserList complies with the Python `Sequence` protocol, meaning you can iterate over constituent `Transactions`, call len(), and access elements by integer subscript.

## Properties

### `.entity` - [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)

The Entity that contains the versioned Transactions provided in this TransactionVersionList.

---
### `.session` - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-python/wiki/Session) used to initialise this TransactionVersionList.

---
### `.versions` - [_List[Transaction]_](https://github.com/amatino-code/amatino-python/wiki/Transaction)

A list of versions of the target Transaction.

---

## Methods

### classmethod `.retrieve()` -> TransactionVersionList

Retrieve a TransactionVersionList

#### Parameters

1. entity: [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)
2. transaction: [_Transaction_](https://github.com/amatino-code/amatino-python/wiki/Transaction)

#### Example

```python
versions = TransactionVersionList.retrieve(
  entity=mega_corp,
  transaction=big_sale
)
```