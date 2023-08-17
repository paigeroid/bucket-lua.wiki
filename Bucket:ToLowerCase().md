- desc: turns all string values to lowercase
- returns: Bucket: `Table`
- args: Optional Index: `Number`
- note: clones the original bucket
- note 2: takes multiple optional indexes, if none are given it changes all
```lua
local bucket = Bucket.new({ "ABC", "DEF", { key == "VALUE"} })

bucket:ToLowerCase() -- (( "abc", "DEF", [ *key => "value" ] ))

bucket:ToLowerCase(1) -- (( "abc", "DEF", [ *key => "ABC" ] ))

bucket:ToLowerCase(1, 2) -- (( "abc", "def", [ *key => "ABC" ] ))

bucket:ToLowerCase(1, 3) -- (( "abc", "DEF", [ *key => "abc" ] ))
```