- desc: deletes the last entry
- returns: None
- args: Offset: `Number`
- note: you can offset it down
```lua
bucket:Pop() -- deletes the last entry

bucket:Pop(1) -- deletes the second to last entry
```