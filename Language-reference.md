# Summary
- [Quick start]()
- [Language reference](#)
  - [Primitives](#Primitives)
  - [Constants](#Constants)
  - [Variables](#Variables)
  - [Functions](#Functions)

# Primitives
Modern Assembly supports three essential primitives.

| Name | Type | Example |
|------|------|---------|
|Boolean|Bool|``true``|
|Integer|i64|``173``|
|String|str|``"Hello World!"``|

# Constants
You can declare global or local constants with ``const``

### Global
```
const msg "Hello World!"

fn main:
  print(msg)
end
```

### Local
```
fn main:
  const msg "Hello World!"
  print(msg)
end
```

# Variables
Modern Assembly supports local mutable variables.<br>
```
fn example:
  let x 6
end
```

You can define there type with ``<var_name>-<type>)``<br>
```
fn exampel:
  let x-i64 6
end
```

# Functions
## Syntax
Modern Assembly's functions are defined with the ``fn`` keyword.
```
fn <name> <args>:<return>
  # function code here
end
``` 
* ``<name>`` -> function name
* ``<args>`` -> function arguments (mutable)
* ``<return> -> return type
* ``end`` -> function end

### Example
```
fn example a-i64 b-i64: i64
  let sum-i64 
  add sum a b
  return sum
end
```
## Call
You can call function using ``<fn_name>(<args>)``
```
print("Hello world!") # prints 'Hello World!'
example(4 6) # returns 10
```