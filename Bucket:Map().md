- desc: writes over all values with the return from the given function
- returns: Bucket: `Table`
- args: `Function`
- note: clones the original bucket
```lua
bucket:Map(function(Key, Value, Index, Type)
    return Value..Index
end)
```