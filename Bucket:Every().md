- desc: loops through the insides and checks if EVERY entry passes a given action 
- returns: `Boolean`
- args: `Function`
```lua
local bucket = Bucket.new({ "a", "b", "c" })

bucket:Every(function(Key, Value, Index, Type)
    return Value == "a" -- false
end)

bucket:Every(function(Key, Value, Index, Type)
    return Value == "d" -- false
end)

bucket:Every(function(Key, Value, Index, Type)
    return type(Value) == "string" -- true
end)
```