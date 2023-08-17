- desc: checks if it contains a given value
- returns: `Boolean`
- args: Value: `Object`
```lua
local bucket = Bucket.new({
    "abc",
    { key1 = "value1" }
})

bucket:Has("abc") -- true
bucket:Has("def") -- false

bucket:Get("value1") -- true
bucket:Get("value2") -- false
```