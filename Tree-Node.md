_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation) > Balance_

A Tree Node is a specialised view of an [Account](https://github.com/amatino-code/amatino-python/wiki/Account). It provides a recursive and individual balance for an Account. You will never interact with Tree Nodes' directly, instead you will receive lists of Tree Nodes as components of requests for Trees, [Positions](https://github.com/amatino-code/amatino-python/wiki/Position), and [Performances](https://github.com/amatino-code/amatino-python/wiki/Performance).

Tree Nodes are recursive objects that may contain other Tree Nodes, depending on whether the Account in question has any children.

Trees, Positions, and Performances describe entire [Entities](https://github.com/amatino-code/amatino-python/wiki/Entity). The User from whose perspective you retrieve a Tree, Position, or Performance may not have read access to every Account in the Entity. In such cases, Tree Nodes describing Accounts to which a User does not have read access will be returned with null in their balance fields, and a generic [AMType](https://github.com/amatino-code/amatino-python/wiki/AMType) in place of the actual Account name.

## Properties

### `.session` - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-python/wiki/Session) used to initialise the higher-order object that owns this TreeNode

---
### `.entity` - [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)

The [Entity](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Entity) to which the Account described by this TreeNode belongs.

---
### `.account_id` - _int_

The integer identifier of the [Account](https://github.com/amatino-code/amatino-python/wiki/Account) this TreeNode describes.

_Example_: `42`

---
### `.account` - [_Account_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Account)

The Account that this TreeNode describes. Initial access to the `.account` property causes a new synchronous call to the API. Subsequence accesses return cached data.

_Example_: See [Account](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Account)

---
### `.depth` - _int_

The number of levels into the hierarchy at which the Account this TreeNode describes sits. Top level accounts are 1.

_Example_: `2`

---
### `.account_balance` - _Decimal_

The sum total of all Transactions party to the Account this TreeNode describes, as at the date of the higher-order object that controls this TreeNode.

_Example_: `Decimal('1142')

---
### `.recursive_balance` - _Decimal_

The sum total of all Transactions party to the Account this TreeNode describes, and all of the children of that Account.

_Example_: `Decimal('4211')`

---
### `.name` - _str_

The string name of the Account this TreeNode describes.

_Example_: `Current Assets`

---
### `.am_type` - [_AMType_](https://github.com/amatino-code/amatino-code/amatino-python/wiki/AMType)

The AMType of the Account this TreeNode describes, one of asset, liability, equity, income, or expense.

_Example_: `AMType.asset`

---
### `.children` - _[List[TreeNode]](https://github.com/amatino-code/amatino-code/amatino-python/wiki/TreeNode)_

A recursive list of TreeNodes describing the children of the Account this TreeNode describes. It said Account has no children, the list will be empty.

---
### `.has` - _int_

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