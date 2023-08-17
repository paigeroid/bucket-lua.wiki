- desc: writes over all keys with the return from the given function
- returns: Bucket: `Table`
- args: `Function`
- note: clones the original bucket
```lua
bucket:MapKeys(function(Key, Value, Index, Type)
    return Key..Index
end)
```