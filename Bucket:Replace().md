- desc: replaces mentions of a given string
- returns: Bucket: `Table`
- args: From: `String`, To: `String`
- note: clones the original bucket
```lua
local bucket = Bucket.new({ "abc 123", { ["abc 123"] == "abc 123"} })

bucket:Replace("123", "def") -- (( "abc def", [ *abc def => "abc def" ] ))
```