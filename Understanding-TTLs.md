## Data Cleanup

Data will be continuously cleaned up by the backend based on a TTL. You can extend the life of the data of a tree by using `persist` command with a TTL in milliseconds of how long you want to keep the nodes in the tree. A TTL of -1 means to keep the tree forever. Announcing a tree will also update the nodes' TTLs. TTLs are always monotonic, once set they only go forward.

By default, data you create will be around for 24h before getting cleaned up. When new nodes are added to a tree, the old nodes' TTLs are not updated. If you are continuously updating a tree, it is your job to use a TTL that will keep all the nodes of the tree around (ie `-1` or a long expiration). Use persist or announce at regular checkpoints to keep the data alive.

```bash
# Insert new nodes into a tree with a TTL of 3,000,000,000ms (Approximately 35days)
$ crisscross put "" "hello" "world" --ttl=3000000000
2UPodno55iocZqNGGav5MXi6LsFFqqzDvgQm5A9Qr3pebns
# When updating a node with a higher TTL, be aware that the old nodes' TTLs will not be updated.
# This can lead to incomplete trees so its important to update the old nodes TTLs if needed
$ crisscross put "2UPodno55iocZqNGGav5MXi6LsFFqqzDvgQm5A9Qr3pebns" "hello2" "world2" --ttl=36000000000
2UPe9oukYYpPvjGthmyazd1CtTQwddc1DNRxWykdxaXuE6M
# To update all the TTLs in a tree, call persist with a new TTL
$ crisscross persist "2UPe9oukYYpPvjGthmyazd1CtTQwddc1DNRxWykdxaXuE6M" --ttl=36000000000
True
# A TTL of -1 is equal to infinity and will permanently store the data. -1 is the default of persist
$ crisscross persist "2UPe9oukYYpPvjGthmyazd1CtTQwddc1DNRxWykdxaXuE6M"
True
```

There is currently not a built in way to reset TTLs for a tree. You will need to start a new node with a new database and clone the tree into it.
