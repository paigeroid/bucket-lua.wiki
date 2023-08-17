- desc: checks if it starts with a given key
- returns: `Boolean`
- args: Key: `String`
```lua
local bucket = Bucket.new({
    "abc",
    "def"
})

bucket:StartsWith("abc") -- true
bucket:StartsWith("def") -- false
```a