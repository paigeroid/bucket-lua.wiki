- desc: checks if it ends with a given value
- returns: `Boolean`
- args: Value: `Object`
- note: takes multiple arguments
```lua
local bucket = Bucket.new({
    { key1 = "value1" },
    { key2 = "value2" }
})

bucket:EndsWith("value1") -- false
bucket:EndsWith("value2") -- true

bucket:EndsWith("value1", "value2") -- true because one of them is true
```