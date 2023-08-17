- desc: deletes the first entry
- returns: None
- args: Offset: `Number`
- note: you can offset it up
```lua
bucket:Shift() -- deletes the first entry

bucket:Shift(1) -- deletes the second to first entry
```