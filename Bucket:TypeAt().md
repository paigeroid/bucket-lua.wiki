- desc: returns the type at an index
- returns: Type: `String`
- args: Index: `Number`
```lua
local bucket = Bucket.new({
    "abc",
    { key = "value" }
})

bucket:TypeAt(1) -- "uni"

bucket:TypeAt(2) -- "pair"
```