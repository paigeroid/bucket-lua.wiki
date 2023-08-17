- desc: checks if the given object is a bucket or not
- returns: `Boolean`
- args: `Object`
```lua

local bucket = Bucket.new({ 1, 2, 3 })
local nonbucket = { 1, 2, 3 }

Bucket.is(bucket) -- true
Bucket.is(nonbucket) -- false
```