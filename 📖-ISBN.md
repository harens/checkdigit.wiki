<img align="right" width="200" src="https://upload.wikimedia.org/wikipedia/en/c/cc/ISBN_81-7525-766-0.svg">

[ISBN](https://en.wikipedia.org/wiki/International_Standard_Book_Number) codes are product identifiers used predominantly for books. checkdigit provides functions to validate them.

## Usage

### Import

```python
from checkdigit import isbn
```

### missing

Calculates a missing digit in an ISBN Code. It takes a string of characters representing either a full ISBN-10 or ISBN-13 code with a question mark representing a missing character. It then returns the missing value that should've been where the question mark was.

```python
# ISBN-10
>>> isbn.missing("15688?111X")
'1'
>>> isbn.missing("020161586?")
'X'

# ISBN-13
>>> isbn.missing("978186197876?")
'9'
>>> isbn.missing("023456789128")
'Invalid'  # No question mark

```

### ISBN-10

#### calculate10

Calculates ISBN-10 check digits. It takes a string of 9 characters as input, and returns a string representing the check digit that was missing.

```python

>>> isbn.calculate10("006196436")
'0'
>>> isbn.calculate10("0439-42089")
'X'
```

#### validate10

Validates ISBN-10 codes. It takes a string of characters representing a full ISBN-10 code, and returns a boolean representing whether the check digit validates the data or not.

```python
>>> isbn.validate10("1-56619-909-3")
True
>>> isbn.validate10("423423")
False
>>> isbn.validate10("01-9323852")
False
```

### ISBN-13

It is useful to note that __the following functions can also be used for EAN-13 and Bookland-13__ codes (_see [here](https://www.barcoding.com/blog/bookland-13-ean-13-and-isbn-numbers-one-in-the-same/) for more details_).

#### calculate13

Calculates ISBN-13 Check Digits. It takes a string of 12 characters as input, and returns a string representing the missing check digit.

It optionally has a second parameter called `barcode`, which takes either _isbn_ or _upc_. This is since the method of calculating UPC check codes is very similar to that of ISBN-13 (the only major difference being that the odd placed digits instead of the even are multiplied by 3).

```python
>>> isbn.calculate13("01234-56789-12")
'8'
>>> isbn.calculate13("978186197876")
'9'
```

#### validate13

Validates ISBN-13 codes. It takes a string of characters representing a full ISBN-13 code and returns a boolean representing whether the check digit validates the data.

```python
>>> isbn.validate13("978-1-56619-909-4")
True
>>> isbn.validate13("9781861978769")
True
>>> isbn.validate13("0123456789168")
False
```