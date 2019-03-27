The Amatino API is structured as model of objects, like "Account", and actions that may be taken with respect to those objects, such as "Create". Amatino Python mirrors the HTTP API structure. In place of raw HTTP requests, Amatino Python provides expressive, object-oriented syntax.

Amatino objects can be categorised as primary, derived, and ancillary. The primary objects are [Entity](https://github.com/amatino-code/amatino-python/wiki/Entity), [Account](https://github.com/amatino-code/amatino-python/wiki/Account), and [Transaction](https://github.com/amatino-code/amatino-python/wiki/Transaction). Every other object exists to support or extend those primary objects in some manner.

Derived objects organise and present accounting information stored using primary objects. For example, a [Ledger](https://github.com/amatino-code/amatino-python/wiki/Ledger) (derived) presents Transactions (primary) in a list form.

Ancillary objects support interactions with primary and derived objects. For example, a [Session](https://github.com/amatino-code/amatino-python/wiki/Session) object holds authentication information that must be supplied with any request for other objects.

**Note:** Where objects are not hyperlinked, the object is still under construction. Follow [@AmatinoAPI](https://twitter.com/amatinoapi) on Twitter or subscribe to the [development newsletter](https://amatino.io/newsletter) to be notified when new versions of Amatino Python are released.

## Objects

### Primary

* [Account](https://github.com/amatino-code/amatino-python/wiki/Account)
* [Entity](https://github.com/amatino-code/amatino-python/wiki/Entity)
* [Transaction](https://github.com/amatino-code/amatino-python/wiki/Transaction)

### Derived

* [Balance](https://github.com/amatino-code/amatino-python/wiki/Balance)
* [Ledger](https://github.com/amatino-code/amatino-python/wiki/Ledger)
* [Performance](https://github.com/amatino-code/amatino-python/wiki/Performance)
* [Position](https://github.com/amatino-code/amatino-python/wiki/Position)
* [Recursive Ledger](https://github.com/amatino-code/amatino-python/wiki/RecursiveLedger)
* [Recursive Balance](https://github.com/amatino-code/amatino-python/wiki/Recursive-Balance)
* [Tree](https://github.com/amatino-code/amatino-python/wiki/Tree)

### Ancillary

* [Custom Unit](https://github.com/amatino-code/amatino-python/wiki/CustomUnit)
* [Entry](https://github.com/amatino-code/amatino-python/wiki/Entry)
* [Global Unit](https://github.com/amatino-code/amatino-python/wiki/GlobalUnit)
* Global Unit List
* [Ledger Row](https://github.com/amatino-code/amatino-python/wiki/LedgerRow)
* [Session](https://github.com/amatino-code/amatino-python/wiki/Session)
* [Side](https://github.com/amatino-code/amatino-python/wiki/Side)
* [Transaction Version List](https://github.com/amatino-code/amatino-python/wiki/Transaction-Version-List)
* [Tree Node](https://github.com/amatino-code/amatino-python/wiki/Tree-Node)
* [AMType](https://github.com/amatino-code/amatino-python/wiki/AMType)
* [User](https://github.com/amatino-code/amatino-python/wiki/User)
* [UserList](https://github.com/amatino-code/amatino-python/wiki/UserList)