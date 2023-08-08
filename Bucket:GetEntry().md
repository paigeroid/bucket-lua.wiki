- desc: returns the entry of a key
- returns: Entry: `Table`
- args: Key: `String`
- note: equivalent to doing this:
```lua
Bucket[ Bucket:IndexOf( Key ) ]
```