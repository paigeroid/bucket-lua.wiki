- desc: returns the entry at an index
- returns: Entry: `Table`
- args: Index: `Number`
- note: equivalent to doing this:
```lua
Bucket[Index]
```
```lua
local bucket = Bucket.new({
    "abc",
    { key = "value" }
})

bucket:EntryAt(1) -- { 1, "abc", "uni" }

bucket:EntryAt(2) -- { "key", "value", "pair" }
```