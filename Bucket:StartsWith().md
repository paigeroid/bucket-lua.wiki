- desc: checks if it starts with a given key
- returns: `Boolean`
- args: Key: `String`
- note: takes multiple arguments
```lua
local bucket = Bucket.new({
    "abc",
    "def"
})

bucket:StartsWith("abc") -- true
bucket:StartsWith("def") -- false

bucket:StartsWith("abc", "def") -- true because one of them is true
```