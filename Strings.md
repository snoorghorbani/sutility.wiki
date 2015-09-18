## camelCase
```javascript
_.camelCase("to be or Not-to be_this isThe.problem")
=> "toBeOrNotToBeThisIsTheProblem"
```

## dashCase
```javascript
_.dashCase("to be orNot-to be_this isThe.problem")
=> "to-be-or-not-to-be-this-is-the-problem"
```

## pascalCase
```javascript
_.pascalCase("to be or Not-to be_this isThe.problem")
=> "ToBeOrNotToBeThisIsTheProblem"
```

## trim
```javascript
_.trim("    to be    orNot-to be_this is.problem    ")
=> "to be    orNot-to be_this is.problem"
```

## spliteAndTrim
```javascript
_.spliteAndTrim("    to be    orNot-to be_this is.problem    ")
=> ["to", "be", "or", "not-to", "be_this", "is.problem"]
```