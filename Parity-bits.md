A [parity bit](https://en.wikipedia.org/wiki/Parity_bit) is added to the end of a block of binary as a form of data validation.

## Usage

### Import

```python
from checkdigit import parity
```

### calculate
Adds a parity bit onto the end of a block of data. Its first parameter takes a string containing binary digits, whilst its second takes a boolean representing whether to use even parity or not. It returns the original data with the parity bit added to the end.

```python
>>> parity.calculate("0110")
'01100'
>>> parity.calculate("0110", False)
'01101'
```