- desc: loops through the insides and runs the action given
- returns: None
- args: `Function`
```lua
bucket:ForEach(function(Key, Value, Index, Type)
   print(Key, Value, Index, Type)
end)
```