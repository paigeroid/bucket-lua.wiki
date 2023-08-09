- desc: returns the key at an index
- returns: Key: `String`
- args: Index: `Number`
```lua
local bucket = Bucket.new({
    "abc",
    { key = "value" }
})

bucket:KeyAt(1) -- 1

bucket:At(2) -- "key"
```