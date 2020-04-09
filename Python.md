
### Functions
```
Def foo(Var1,Var2...Var3 = DeFualtVAlue):
  return Value1,Value2 #optional 

#if foo returns two values, the values can be passed as follows
num1,num2 = foo(var1,var2)
````

## Strings
Strings can be multiplied 
```
abc * 3
#Result
abcabcabc
```

### String functions

```
.find()  # Finds the leftmost char in a string
.strip() # removes all whitespaces
.upper() # Transform all to all uppercase
.lower() # Transform all to all lowercase
.title() # Capitalize only the first letter of each string
```

### For/While
```
#print hi X3
msg = "hi"
for i in range(3):
  print(msg)
```
Can use break to exit any look

### Moduls
```
import ModuleName  #The entire module
import FunctionName from ModuleName # Just one function from a module
import ModuleName as LocalModuleName # Alias
```
### Dictionary
```
EmptyDictionary = {}
dic = {key : vakue}
dic.update({})
```
* Values can be overwritten
```
dic["key"] = newValue
```
* Assigning using ZIP
```
dic = {key:value for key, value in zip(list1, list2)}
```
* Delete a key
```
dic.pop()
```
```
hasattr
getattr()
```
### File
```
.readline()
.readlines()
```
