[_Documentation_](https://github.com/amatino-code/amatino-python/wiki/Documentation) > GlobalUnit

Global Units are units of account available by default in all [Entities](https://github.com/amatino-code/amatino-python/wiki/). There are thirty-six Global Units available to choose from, covering most major currencies.

Any [Account](https://github.com/amatino-code/amatino-python/wiki/Account) or [Transaction](https://github.com/amatino-code/amatino-python/wiki/Transaction) may be denominated in any Global Unit, and any [Ledger](https://github.com/amatino-code/amatino-python/wiki/Ledger), [Balance](https://github.com/amatino-code/amatino-python/wiki/Balance) or other derived object may be retrieved in any Global Unit. You can insert, store, and retrieve account information in heterogenous units and Amatino will seamlessly convert units for you.

Each Global Unit has a daily price in every other Global Unit. All prices are closing day prices per the European Central Bank.

If you require a higher temporal resolution than Global Units provide, or a Global Unit does not meet your requirements in some other way, you can create a [Custom Unit](https://github.com/amatino-code/amatino-python/wiki/CustomUnit) with your required characteristics. Global Units and Custom Units can be intermingled at will, and Amatino will seamlessly convert between them as required.

## Properties

### `.session` - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-python/wiki/Session) used to initialise this GlobalUnit

---

### `.id_` - _int_

The integer identifier of this GlobalUnit, unique across Amatino

_Example_: `5`

---

### `.code` - _str_

A short-hand string name for this GlobalUnit. Usually the underlying ISO 4217 currency code.

_Example_: `'USD'`

---

### `.name` - _str_

A long-form string name for this GlobalUnit.

_Example_: `'U.S. Dollar'`

---

### `.priority` - _int_

An integer sorting priority, useful when presenting GlobalUnits in lists. Major traded global currencies have a higher sorting priority.

_Example_: `1`

---

### `.description` - _str_

A long-form string description of this Global Unit

_Example_: `United States Dollar`

---

### `.exponent` - _int_

The integer number of base-10 digits required to store this CustomUnit's smallest fractional unit. For example, a U.S. Dollar has an exponent of 2, as its smallest fractional unit is one-hundredth - a cent.

_Example_: `2`

## Methods

### classmethod `.retrieve()` -> GlobalUnit

Return a retrieved GlobalUnit

#### Parameters

1. session - [_Session_](https://github.com/amatino-code/amatino-python/wiki/Session)
2. id_ - _int_

#### Example

```python
usd = GlobalUnit.retrieve(
  session=session,
  id_=5
)
```

