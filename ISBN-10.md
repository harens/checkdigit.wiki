[ISBN](https://en.wikipedia.org/wiki/International_Standard_Book_Number) codes are product identifiers used predominantly for books. `checkdigit` provides functions to validate ISBN-10 codes, which contain only 10 digits.

## Usage

### Import

```python
from checkdigit import isbn
```

### calculate10

Calculates ISBN-10 check digits. It takes a string of 9 characters as input, and returns a string representing the check digit that was missing.

```python

>>> isbn.calculate10("006196436")
'0'
>>> isbn.calculate10("0439-42089")
'X'
```

### validate10
Validates ISBN-10 codes. It takes a string of characters representing a full ISBN-10 code, and returns a boolean representing whether the check digit validates the data or not.

```python
>>> isbn.validate10("1-56619-909-3")
True
>>> isbn.validate10("423423")
False
>>> isbn.validate10("01-9323852")
False
```