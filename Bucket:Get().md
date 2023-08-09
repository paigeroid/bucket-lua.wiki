- desc: returns the value of a key 
- returns: Value: `Object`
- args: Key: `String`
```lua
local bucket = Bucket.new({
    "abc",
    { key = "value" }
})

bucket:Get("abc") -- "abc"

bucket:Get("key") -- "value"
```