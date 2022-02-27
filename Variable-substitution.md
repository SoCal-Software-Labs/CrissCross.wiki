Parts of commands can be substituted by lookups using the variable substitution syntax.

# Local Variables
Command parts starting with `^` will be substituted by the associated variable set with `VARSET`


# DNS Records
Command parts starting with "dns://" will use DNS `TXT` record lookups to find the variable. CrissCross will prepend "_crisscross." to the DNS name and expects the data in the format `data=<BASE58 DATA>`

For example to set your DNS entry for `docs.mydomain.com` set the TXT record for `_crisscross.docs.mydomain.com` to `data=2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNXf`

# HTTP Lookups

Command parts starting with "http://" or "https://" will load the associated url. It expects YAML or JSON as the body and the data should be under the "data" key.

For example to return the data `2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNX` make an endpoint that returns:



```yaml
data: 2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNX
```

or

```json
{"data": "2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNX"}
```

# Local files (CLI Only)

From the Python client you can reference local files by prefixing with `*`. It will load the YAML file and extract the data referenced in the hash anchor. for example `*./my_file/something.yaml#my_var` will load the file `./my_file/something.yaml`, parse the yaml, and extract the variable `my_var`

## Examples

```bash
$ dig +short TXT \_crisscross.docs.crisscross.cx
"data=2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNX"
$ crisscross ls dns://docs.crisscross.cx
...
```


```bash
$ curl https://example.crisscross.cx/something
{"data": "2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNX"}
$ crisscross ls https://example.crisscross.cx/something
...
```

```bash
$ crisscross var_set HELLO 2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNX
$ crisscross ls ^HELLO
...
```

```bash
$ crisscross ls *./my_file.yaml#location
```

Local variables, DNS and HTTP lookups work in python or Redis

```python
client.ls("^HELLO")
````