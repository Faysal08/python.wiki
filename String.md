
## Conversions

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
Two cautions here. First of all, your platform's default encoding is available in the sys module, but the encoding argument to bytes() is not optional, even though it is in str.decode() (and bytes.decode()). Second, although str() does not require the encoding argument like bytes() does, leaving it off in str() calls does not mean it defaults -- instead, a str() without an encoding returns the bytes object's print string, not its str converted form (this is usually not what you'll want!). Assuming B and S are still as in the prior listing:

```python
>>> import sys
>>> sys.platform                         # underlying platform
'win32'
>>> sys.getdefaultencoding()             # default encoding for str here
'utf-8'

>>> bytes(S)
TypeError: string argument without an encoding

>>> str(B)                               # str without encoding
"b'spam'"                                # print string, not conversion!
>>> len(str(B))
7

>>> len(str(B, encoding='ascii'))        # use encoding to convert to str
4

```

[FOR MORE INFORMATION](http://learning-python.com/strings30.html)