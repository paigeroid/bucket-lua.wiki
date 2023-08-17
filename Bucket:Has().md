- desc: checks if it contains a given key
- returns: `Boolean`
- args: Key: `String`
```lua
local bucket = Bucket.new({
    "abc",
    { key1 = "value1" }
})

bucket:Has("abc") -- true
bucket:Has("def") -- false

bucket:Get("key1") -- true
bucket:Get("key2") -- false
```