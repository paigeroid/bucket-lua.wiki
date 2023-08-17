- desc: filters out entries that don't pass a given function
- returns: Bucket: `Table`
- args: `Function`
- note: clones the original bucket
```lua
bucket:Filter(function(Key, Value, Index, Type)
    return type(Value) == "string"
end)
```