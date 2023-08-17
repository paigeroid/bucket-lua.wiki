- desc: filters out entries that don't pass a given function
- returns: Bucket: `Table`
- args: `Function`
```lua
bucket:Filter(function(Key, Value, Index, Type)
    return type(Value) == "string"
end)
```