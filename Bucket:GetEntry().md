- desc: returns the entry of a key
- returns: Entry: `Table`
- args: Key: `String`
- note: equivalent to doing this:
```lua
Bucket[ Bucket:IndexOf( Key ) ]
```
```lua
local bucket = Bucket.new({
    "abc",
    { key = "value" }
})

bucket:GetEntry("abc") -- { 1, "abc", "uni" }

bucket:GetEntry("key") -- { "key", "value", "pair" }
```