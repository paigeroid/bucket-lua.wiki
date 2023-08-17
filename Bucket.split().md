- desc: splits a string into a new bucket
- returns: Bucket: `Table`
- args: Insides: `String`, Splitter: `String`
```lua
Bucket.split("abc 123") -- (( "a", "b", "c", " ", "1", "2", "3" ))

Bucket.split("abc 123", " ") -- (( "abc" "123" ))
```