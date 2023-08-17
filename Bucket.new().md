- desc: makes a new bucket
- returns: Bucket: `Table`
- args: Insides: `Table`
```lua
local bucket = Bucket.new({

    -- unis
    "abc",
    123,
    { "a", "b", "c" },

    
    -- pairs
    { key1 = "value1" },
    { key2 = 2 },
    { key3 = {
        "a", "b", "c"
    }}
})
```