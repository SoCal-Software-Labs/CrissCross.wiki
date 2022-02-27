# Types

* tree() - 34 Byte Multihash identifier of a tree
* cluster() - 34 Byte Multihash cluster name
* name() - 34 Byte Multihash of pointer or service name
* binary() - raw binary string
* bert() - Binary ERlang Term encoded binary
* ttl() - integer as decimal ASCII string >= -1 in milliseconds. -1 is infinity
* cypher() - 32 byte AES256-GCM cypher
* public_key() - Schnorr Public Key bytes or the name of a key in the KEYS_DIR
* private_key() - Schnorr Private Key bytes or the name of a key in the KEYS_DIR
* signature() - Bytes representing a Schnorr signature
* num_peers() - Integer as decimal string
* boolean() - 1 or 0 indicating true or false
* str_bool() - "true" or "false" as a binary string
* timeout() - Decimal ASCII string representing how long to wait for a job
* method() - Binary representing a function in a service
* ref() - A reference to correlate a response to a job


# Commands

Each command represents a Redis command array. Elements after `->` are the return type. For an example of how to use, see the Elixir client tutorial: https://github.com/SoCal-Software-Labs/CrissCross/wiki/Redis-Example-(Elixir-Client)

## Insert Data

`PUTMULTI*` expects a flattened list of key value pairs.

```elixir
"PUTMULTIBIN", tree(), binary(), binary(), [binary(), binary(), ...] -> tree()
```

```elixir
"PUTMULTI", tree(), bert(), bert(), [bert(), bert(), ...] -> tree()
```

## Delete Data

```elixir
"DELMULTIBIN", tree(), binary(), [binary(), ...] -> tree()
```

```elixir
"DELMULTI", tree(), bert(), [bert(), ...] -> tree()
```

## Retrieve Data

```elixir
"GETMULTIBIN", tree(), binary(), [binary(), ...] -> [binary(), ...]
```

```elixir
"GETMULTI", tree(), bert(), [bert(), ...] -> [bert(), ...]
```

```elixir
"FETCH", tree(), bert() -> (bert() | nil)
```

```elixir
"FETCH", tree(), binary() -> (binary() | nil)
```

```elixir
"HASKEY", tree(), bert() -> boolean
```

```elixir
"HASKEYBIN", tree(), binary() -> boolean
```

## Run SQL

```elixir
"SQL", tree(), binary(), [binary(), ...] -> tree(), bert(), [bert() ...]
```

```elixir
"SQLREAD", tree(), binary(), [binary(), ...] -> bert(), [bert() ...]
```

## Announce trees to cluster

```elixir
"ANNOUNCE", cluster(), tree(), ttl() -> "OK"
```

```elixir
"HASANNOUNCED", cluster(),  tree(), ttl() -> bolean()
```

## Use pointers

```elixir
"POINTERLOOKUP", cluster(),  name(), generation() -> (nil | tree())
```

```elixir
"POINTERSET", cluster(),  private_key(), tree(), ttl() -> name()
```

## Push data to cluster

```elixir
"PUSH", cluster(),  private_key(), tree(), ttl() -> "OK"
```

## Generate keys to use for pointer


```elixir
"KEYPAIR" -> name(), public_key(), private_key()
```

## Generate new cluster

```elixir
"CLUSTER" -> cluster(), cypher(), public_key(), private_key()
```

## Total bytes written to disk by tree

```elixir
"BYTESWRITTEN", tree() -> integer()
```

## Run compaction on a tree

```elixir
"COMPACT", tree(), ttl() -> tree()
```

## Update the TTL of all data in a tree

```elixir
"PERSIST", tree(), ttl() -> "OK"
```

# Iterating

You can start iterating a tree and lazy consume it:

```elixir
"ITERSTART", tree() -> "OK"
"ITERSTART", tree(), min_key=bert_term(), max_key=bert_term(), inc_min=str_bool(), inc_max=str_bool(), reverse=str_bool()  -> "OK"
```

That will put the connection into iterator mode. Call `ITERNEXT` repeatedly to get the next key and value, until you get nil or you call `ITERSTOP` 

```elixir
"ITERNEXT" -> ([bert_term(), bert_term()] | nil)
"ITERSTOP" -> "OK"
```


# Job / Task Queue
Announce a job so others can send you tasks.
```elixir
"JOBANNOUNCE", cluster(), name(), ttl() -> "OK"
```

Block until next job or timeout is reached
```elixir
"JOBGET", name(), timeout() -> method(), bert_term(), ref()
```

Respond to a job
```elixir
"JOBRESPOND", ref(), response(), private_key()
```

Put a job in the queue and block until it returns a list of responses. One element responses are errors, two element responses contain the response and the signature

```elixir
"JOBDO", name(), timeout(), method(), bert_term(), [method(), bert_term(), ...] -> [[bert_term(), signature()] | [error()], ...]
"REMOTE", cluster(), num_peers(), "JOBDO", name(), timeout(), method(), bert_term(), [method(), bert_term(), ...] -> [[bert_term(), signature()] | [error()], ...]
```

Verify the response of a Job

```elixir
"JOBVERIFY", name(), method(), argument=bert_term(), response=bert_term(), signature(), public_key() -> boolean
```

## Job subscriptions

Subscribe to jobs sent to the name. Turns the connection into Redis PubSub connection. See your Redis client documentation about how to use subscribe and retrieve messages. The stream emits a BERT encoded list of `[method=binary(), argument=bert(), timeout=int]`

```elixir
"SUBSCRIBE, name()
```

Unubscribe to responses from jobs sent on the stream
```elixir
"UNSUBSCRIBE, name()
```



# Streams

Start a stream to a job name. 

```elixir
"STREAMSTART", name() -> ref()
```

Close a stream.

```elixir
"STREAMSTOP", ref() -> "OK"
```

Send a job to the stream. All jobs sent on this steram will arrive in order at-least-once (remember to deduplicate if needed). All jobs on the same stream share the same reference and a stream can handle one or more responses to a single job. 

CrissCross will wait for timeout milliseconds for a response. a timeout of 0 means the stream does not expect a response. Responses are sent to the pubsub subscription (see `PSUBSCRIBE`)

A ref does not have any meaning outside of the instance it was generated on.

```elixir
"STREAMSEND", ref(), method=binary(), argument=bert_term(), timeout_str() -> "OK"
```

## Stream subscriptions

Subscribe to responses from jobs sent on the stream. Turns the connection into Redis PubSub connection. See your Redis client documention about how to use psubscribe.  The stream emits a BERT encoded list of `[result=bert(), signature()]`

```elixir
"PSUBSCRIBE, name()
```

Unubscribe to responses from jobs sent on the stream
```elixir
"PUNSUBSCRIBE, name()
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

See [variable substitution](https://github.com/SoCal-Software-Labs/CrissCross/wiki/Variable-substitution) for more information.
 
 ```elixir
"VARSET", binary(), binary() -> "OK"
```
  ```elixir
"VARGET", binary() -> binary()
```
 

