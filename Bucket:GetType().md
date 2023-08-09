- desc: returns the type of a key
- returns: Type: `String`
- args: Key: `String`
```lua
local bucket = Bucket.new({
    "abc",
    { key = "value" }
})

bucket:GetType("abc") -- "uni"

bucket:GetType("key") -- "pair"
```