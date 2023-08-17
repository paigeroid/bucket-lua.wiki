- desc: loops through the insides and checks if ONLY ONE entry passes a given action 
- returns: `Boolean`
- args: `Function`
```lua
local bucket = Bucket.new({ "a", "b", "c" })

bucket:Some(function(Key, Value, Index, Type)
    return Value == "a" -- true
end)

bucket:Some(function(Key, Value, Index, Type)
    return Value == "d" -- false
end)

bucket:Some(function(Key, Value, Index, Type)
    return type(Value) == "string" -- true
end)
```