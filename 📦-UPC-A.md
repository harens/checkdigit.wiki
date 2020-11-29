<img align="right" width="200" src="https://upload.wikimedia.org/wikipedia/commons/e/e9/UPC-A-036000291452.svg">

UPC-A codes are the main variant of [Universal Product Codes](https://en.wikipedia.org/wiki/Universal_Product_Code). They contain 12 digits and are mainly used for product identification.

## Usage

### Import

```python
from checkdigit import upc
```

### calculate

Calculates UPC Check Digits. It takes a string of UPC digits without the check digit, and returns what it should be.

```python
>>> upc.calculate("69645331139")
'0'
>>> upc.calculate("73799324006")
'8'
```

### validate

Determines if the calculated check digit of the data is the last digit given. It takes a string of characters representing a full UPC code, and returns a boolean representing whether the check digit validates the data or not.

```python
>>> upc.validate("73799-32400-68")
True
>>> upc.validate("696453311390")
True
>>> upc.validate("641-6129-52555")
False
>>> upc.validate("696453311393")
False
```