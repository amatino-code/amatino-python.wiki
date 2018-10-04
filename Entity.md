_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation) > Entity_

An Amatino entity is a economic unit to be described by accounting information. Entities are described by accounts, transactions, and entries.

An example of an entity might be a legal company, a consolidated group of companies, a project, or even a person.

## Properties

### .session - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The underlying credentials used to retrieve this Entity

---
### .id_ - _str_

The unique identifier of this Entity across all of Amatino

_Example_: `'8AXpUrZx5fpBtl1o'`

---
### .name - _str_

The human-friendly name of this Entity

_Example_: `'Mega Corporation`

---
### .description - _str_

The description of this Entity

_Example_: `'A company devoted to complete and utter world domination'`

---
### .region_id - _int_

The integer identifier of the physical region in which this Entity's data is stored

_Example_: `4`

---
### .owner_id - _int_

The integer identifier of the User who owns this Entity

_Example_: `869067642534`

---
### .active - _bool_

A indicator of whether this Entity is in an active (`True`) or deleted (`False`) state.

---

### .permissions_graph - [_PermissionsGraph_](https://github.com/amatino-code/amatino-python/wiki/PermissionsGraph)

An object containing the permissions granted in this Entity to Users. For example, read access on a particular account.
---
## Methods

### classmethod `.create()` -> Entity

Create a new Entity.

#### Parameters

1. session: [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. name: _str_
3. description: _Optional[str]_
4. region: _Optional[[Region](https://github.com/amatino-code/amatino-python/wiki/Region)]_

#### Example

```python
mega_corp = Entity.create(
  session=session,
  name='Mega Corporation'
)
```
---
### classmethod `.retrieve()` -> Entity

Retrieve an existing Entity.

#### Parameters

1. session: [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. entity_id: _str_

#### Example

```python
mega_corp = Entity.retrieve(
  session=session,
  entity_id='8AXpUrZx5fpBtl1o'
)
```
---
### `.update()` -> Entity

Replace metadata describing this Entity. All parameters are optional, and those that you do not provide will default to the Entity's existing properties.

*NB* that .update() does *not* modify the Entity instance in place. The returned Entity instance is updated.

#### Parameters

1. name: _Optional[str]_
2. description: _Optional[str]_
3. owner: _Optional[User]_
4. permissions_graph: _Optional[PermissionsGraph]_

#### Example

```python
updated_entity = mega_corp.update(
  description="New, fancier description"
)
```

