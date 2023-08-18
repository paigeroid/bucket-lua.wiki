- desc: reverses (duh)
- returns: Bucket: `Table`
- args: None
- note: clones the original bucket
```lua
local bucket = Bucket.new({ 1, 2, 3, "a", "b", "c" })

bucket:Reverse() -- (( "c", "b", "a", 3, 2, 1 ))
```