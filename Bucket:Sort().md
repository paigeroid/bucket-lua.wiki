- desc: sorts it (duh)
- returns: Bucket: `Table`
- args: Optional Direction: `Function`
- note: clones the original bucket
```lua
local bucket = Bucket.new({
    "b",
    3,
    { key2 = "value" },
    "c",
    "a",
    { key3 = "value" },
    1,
    2,
    { key1 = "value" }
})

bucket:Sort() -- (( ))
```