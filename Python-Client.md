# Details

[CrissCrossPy](https://github.com/SoCal-Software-Labs/crisscross_py) is a very thin wrapper around the Redis client. It uses [elixir_py](https://github.com/hansonkd/elixir_py) to encode between Python and BERT format automatically.

For a full list of commands available see https://github.com/SoCal-Software-Labs/CrissCross/wiki/Redis-API

It is important to always use the raw binary forms of clusters, trees and other values, not their Base58 representation.

# Basic Usage

```bash
pip install crisscross-py
```

```python
>>> client = CrissCross(host=host, port=port, username=username, password=password)
```

```python
>>> client = CrissCross()
>>> location = client.put_multi("", [(("wow", 1.2), {1: (True, None)})])
>>> client.get_multi(location, [("wow", 1.2)])
{1: (True, None)}
``````

```python 
>> new_location = client.put_multi(location, [("cool", 12345)], ttl=1000 * 60 * 60 * 60 * 24 * 30)
>> client.get(new_location, "cool")
12345
``````

# Files

Upload and download python file objects (Or BytesIO, etc)

```python
with open("somefile.txt", "b") as f:
    tree = r.upload(f)

with open("mypath.txt", "wb") as f:
    r.download(tree, f)

tree = r.upload_dir("", "./my/dir")
r.download_dir(tree, "./other_dir")
```

# Remote

To connect to a remote cluster prefix *read* commands with `"REMOTE", cluster(), num_peers()`

If you do not want to cache the data on your local machine or use your local database to read the data, replace "REMOTE" with "REMOTENOLOCAL".

```elixir
"REMOTE", cluster(), num_peers(), "GETMULTI", tree(), bert(), [bert(), ...] -> [bert(), ...]
"REMOTE", cluster(), num_peers(), "SQLREAD", tree(), binary(), [binary(), ...] -> bert(), [bert() ...]
"REMOTENOLOCAL", cluster(), num_peers(), "SQLREAD", tree(), binary(), [binary(), ...] -> bert(), [bert() ...]
```

Available commands for remote:

```elixir
"GETMULTIBIN"
"GETMULTI"
"FETCH"
"FETCHBIN"
"HASKEY"
"HASKEYBIN"
"SQL"
"SQLJSON"
"ITERSTART"
"PERSIST"
"COMPACT"
"BYTESWRITTEN"
```
  
 # Using Variables
 
 ```elixir
"VARSET", bin(), tree() -> "OK"
```
  ```elixir
"VARGET", bin() -> tree()
```
 
`VARWITH` will replace the `tree()` of the command with the what you set as var. To use it, prefix with `VARWITH bin()` and ommit the tree() from the rest of the command.

 ```elixir
"VARWITH", bin(), "GETMULTI", bert(), [bert(), ...] -> [bert(), ...]
"VARWITH", bin(), "PUTMULTI", bert(), bert(), [bert(), bert(), ...] -> tree()

client.var_with_remote_get_multi("myvar", cluster, "hello")
```

## Combining `VARWITH` and `REMOTE`

Prefix your command with `var_with_remote`

 ```python
client.var_with_remote_get_multi("myvar", cluster, "hello")
```


# Sql

Execute SQL write statements with `sql` to get a new hash back and SQL read statements with `sql_read` to not modify the tree.

```python
>> client = CrissCross()
>>> location, ret = client.sql("", "CREATE TABLE MyCrissCrossTable (id INTEGER);")
>>> print(ret) # Get the result of the execution
[(Atom(b'ok'), b'Create')]
>>> location2, _ = client.sql(location, "INSERT INTO MyCrissCrossTable VALUES (100);")
>>> location3, _ = client.sql(location2, "INSERT INTO MyCrissCrossTable VALUES (200);")
# When reading from a table, use the read variant to avoid setting TTL on nodes
>>> ret = client.sql_read(location3, "SELECT * FROM MyCrissCrossTable WHERE id > 100;")
>>> print(ret[0][1])
{b'Select': {b'labels': [b'id'], b'rows': [[{b'I64': 200}]]}}
```
Execute many statements at once:

```python
>>> location, sqlreturns = client.sql("", "CREATE TABLE MyCrissCrossTable (id INTEGER);", "INSERT INTO MyCrissCrossTable VALUES (100);", "INSERT INTO MyCrissCrossTable VALUES (200);", "SELECT * FROM MyCrissCrossTable WHERE id > 100;")
>>> print(sqlreturns)
[(Atom(b'ok'), b'Create'), (Atom(b'ok'), {b'Insert': 1}), (Atom(b'ok'), {b'Insert': 1}), (Atom(b'ok'), {b'Select': {b'labels': [b'id'], b'rows': [[{b'I64': 200}]]}})]
```