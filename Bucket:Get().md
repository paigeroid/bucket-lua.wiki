- desc: returns the value of a key 
- returns: Value: `Object`
- args: Key: `String`
```lua
bucket = Bucket.new({
    "abc",
    { key = "value" }
})

bucket:Get("abc") -- "abc"

bucket:Get("pair") -- "value"
```