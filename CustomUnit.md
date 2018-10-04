[_Documentation_](https://github.com/amatino-code/amatino-python/wiki/Documentation) > CustomUnit

Custom Units are units of account created by Amatino users. Their scope is limited to the [Entity](https://github.com/amatino-code/amatino-python/wiki/Entity) in which they are created. They can be used anywhere a [Global Unit](https://github.com/amatino-code/amatino-python/wiki/GlobalUnit) would be used, allowing you to denominate [Transactions](https://github.com/amatino-code/amatino-python/wiki/Transactions) and [Accounts](https://github.com/amatino-code/amatino-python/wiki/Accounts) as you please.

Custom Unit identifiers need not be unique with reference to Global Units. Therefore, it is possible to create a Custom Unit substitute of a Global Unit. For example, a USD Custom Unit using a preferred source of foreign exchange rates, with higher temporal resolution, or some other desired characteristic.

## Properties

### `.session` - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-python/wiki/Session) used to initialise this CustomUnit

---
### `.entity` - [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)

The [Entity](https://github.com/amatino-code/amatino-code/amatino-python/wiki/Entity) of which this CustomUnit is a member

---
### `.id_` - _int_

The integer identifier of this Custom Unit, unique within an [Entity](https://github.com/amatino-code/amatino-python/wiki/Entity)

_Example_: `420`

---
### `.code` - _str_

A string short-hand name for this Custom Unit

_Example_: `'BTC'`

---
### `.name` - _str_

A human readable long-form name for this Custom Units

_Example_: `Bitcoin`

---
### `.priority` - _int_

An integer sorting priority useful when displaying this CustomUnit in lists

_Example_: `0`

---
### `.description` - _str_

A long-form description of this Custom Unit

_Example_: `BTC @ 0600UTC per CoinBase`

---
### `.exponent` - _int_

The integer number of base-10 digits required to store this CustomUnit's smallest fractional unit. For example, a U.S. Dollar has an exponent of 2, as its smallest fractional unit is one-hundredth - a cent.

_Example_: `6`

## Methods

### classmethod `.create()` -> CustomUnit

Return a newly created CustomUnit

#### Parameters

1. entity: [_Entity_](https://github.com/amatino-code/amatino-python/wiki/Entity)
2. session: [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
3. name: _str_
4. code: _str_
5. exponent: _int_
6. description: _Optional[str]_
7. priority: _Optional[int]_

#### Example

```python
btc = CustomUnit.create(
  session=session,
  entity=mega_corp,
  name='Bitcoin',
  code='BTC',
  exponent=6
)
```

---
### classmethod `.retrieve()` -> CustomUnit

Return an existing CustomUnit

#### Parameters

1. entity: _[Entity](https://github.com/amatino-code/amatino-python/wiki/Entity)_
2. session: _[Session](https://github.com/amatino-code/amatino-python/wiki/Session)_
3. custom_unit_id: _int_

#### Example

```python
btc = CustomUnit.retrieve(
  entity=mega_corp,
  session=session,
  custom_unit_id=420
)
```

---
### `.update()` -> CustomUnit

Return a CustomUnit whose metadata have been updated. *NB* that the original CustomUnit instance is *not* updated in place. The returned CustomUnit instance is updated.

All parameters are optional. Those parameters that you don't supply will 

#### Parameters

1. name: _Optional[str]_
2. code: _Optional[str]_
3. priority: _Optional[int]_
4. description: _Optional[str]_
5. exponent: _Optional[str]_

#### Example

```python
updated_btc = original_btc.update(
  description='New, fancier description'
)

### `.delete()` -> None

_Not yet implemented_