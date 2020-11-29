<img align="right" width="200" src="https://cdn.pixabay.com/photo/2016/05/03/12/19/credit-card-1369111__340.png">

The [luhn algorithm](https://en.wikipedia.org/wiki/Luhn_algorithm) has a variety of applications, including in credit cards and IMEI numbers.

## Usage

### Import

```python
from checkdigit import luhn
```

### calculate

Calculates the luhn check digit. It takes a block of data that is missing a check digit, and returns a string representing what the check digit should be.

```python
>>> luhn.calculate("10-408772-972296")
'9'
>>> luhn.calculate("37266630277430")
'0'
>>> luhn.calculate("950123440000")
'8'
```

### validate

Validates a luhn check digit. It takes a string of characters representing a full luhn code, and returns a boolean representing whether the check digit validates the data or not.

```python
>>> luhn.validate("526012730485489")
True
>>> luhn.validate("79927398713")
True
>>> luhn.validate("3720-98369-216316")
True
>>> luhn.validate("49927398717")
False
>>> luhn.validate("12345-67812-345678")
False
```

### missing

Calculates a missing digit in a luhn code. It takes a string of characters representing a full luhn code with a question mark for a missing character. It then returns the missing value that should've been where the question mark was.

```python
>>> luhn.missing("54175611658527?")
'7'
>>> luhn.missing("?72098369216316")
'3'
>>> luhn.missing("78369216316")
'Invalid'
```