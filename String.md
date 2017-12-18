
* str.encode() as well as bytes(S, encoding) create a bytes from a str
* bytes.decode() as well as str(B, encoding) create a str from a bytes

**Example**
```python
>>> S = 'eggs
>>> S.encode()                     # str to bytes: encode text into raw bytes
b'eggs'

>>> bytes(S, encoding='ascii')     # str to bytes, alternative
b'eggs'

>>> B = b'spam'
>>> B.decode()                     # bytes to str: decode raw bytes into text
'spam'

>>> str(B, encoding='ascii')       # bytes to str, alternative
'spam'

```
  