# Enabling Multicodec

Command arguments can be substituted using [Multicodec support](https://github.com/multiformats/multicodec).

Prefix your redix command with "R" (for resolve) and write the command like normal, except substituting the command arguments with Multicodec arguments.

* identity - encodes a variable, substitutes the value set with `VARSET`
* raw - encodes raw data
* https - encodes a url at which data lives base58 encoded in JSON or YAML under the "data" key
* http - encodes a url at which data lives base58 encoded in JSON or YAML under the "data" key
* dnsaddr - encodes a host. Crisscross prefixes it by "_crisscross." and looks under TXT record in the format `data=<BASE58 DATA>`

These arguments are resolved from the instance, so make sure it has access to any necessary resources.

For your redis command change

```elixir
["MULTIGET", <tree>, <key>]
```

to

```elixir
["R", "MULTIGET", encode_multicodec(<tree>, "raw"), encode_multicodec(key, "raw")]
```

# Python client automatic decoding

Using `read_var` from the crisscross client or inputting commands from the CLI will automatically wrap the values in the appropriate codec.

## Local Variables
Command parts starting with `^` will be wrapped in `identity`

## DNS Records
Command parts starting with "dns://" will be wrapped in `dnsaddr`

For example to set your DNS entry for `docs.mydomain.com` set the TXT record for `_crisscross.docs.mydomain.com` to `data=2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNXf`

## HTTP Lookups

Command parts starting with "http://" or "https://" will be wrapped in `http` or `https` respectively. It expects YAML or JSON as the body and the data should be under the "data" key.

For example to return the data `2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNX` make an endpoint that returns:



```yaml
data: 2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNX
```

or

```json
{"data": "2UPkZmzFeeux8C5kVgVXRWMomgZfdHZ4yv2SqndCLrM4PNX"}
```

## Local files

From the Python client or CLI you can reference local files by prefixing with `*`. It will load the YAML file and extract the data referenced in the hash anchor. for example `*./my_file/something.yaml#my_var` will load the file `./my_file/something.yaml`, parse the yaml, and extract the variable `my_var`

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
client.ls(cx.read_var("^HELLO"))
````

Try it with the echo command to test

```python
client.echo(cx.read_var("http://echo.jsontest.com/data/StV1DL6CwTryKyV"))
```