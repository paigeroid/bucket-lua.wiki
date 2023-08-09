- desc: returns the value at an index
- returns: Value: `Object`
- args: Index: `Number`
```lua
local bucket = Bucket.new({
    "abc",
    { key = "value" }
})

bucket:At(1) -- "abc"

bucket:At(2) -- "value"
```