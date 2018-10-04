_[Documentation](https://github.com/amatino-code/amatino-python/wiki/Documentation)_ > Side

Sides are Amatino's name for the fundamental double-entry bookeeping building blocks, the debit and credit. They are constant and unchanging, so you can safely hard-code them into your application.

When working with the Amatino API, Sides primarily pop up when dealing with [Transactions](https://github.com/amatino-code/amatino-python/wiki/Transaction). Transactions are made up of multiple [Entries](https://github.com/amatino-code/amatino-python/wiki/Entry), each of which must include a Side.

The Side class is an enumeration of two potential values: `.debit` and `.credit`. Here's an example of using Side in an Entry context:

```python
debit_entry = Entry(
   account=cash_account,
   amount=Decimal(42),
   side=Side.debit
)
```