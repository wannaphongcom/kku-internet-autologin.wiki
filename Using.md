## GUI

![KKU Internet Autologin](https://i.imgur.com/nDwF3k9.png)

open run.bat than input

- user is id student. (not need -)

- password is kku-wifi password.

than enter or click OK.

## Python API

```python
from login import *
```

### Check connect

```python
is_connected()
```

return True or False

### login 

```python
login(id student,password)
```

### AutoLogin

```python
login_cli(id student,password)
```