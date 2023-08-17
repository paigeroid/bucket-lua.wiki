- desc: loops through the insides and makes a new bucket with the returns of the action given
- returns: Returns: `Bucket`
- args: `Function`
```lua
bucket:ForBack(function(Key, Value, Index, Type)
   return Value
end)
```