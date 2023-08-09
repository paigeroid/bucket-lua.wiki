- desc: returns the type of a key
- returns: Type: `String`
- args: Key: `String`
```lua
bucket = Bucket.new({
    "abc",
    { key = "value" }
})

bucket:GetType("abc") -- "uni"

bucket:GetType("pair") -- "pair"
```