[[Object|Checker#object]]
[[Array|Checker#array]]
## Object
### is.object
``` javascript 
_.is.object({});
=> true;
_.is.object([]);Q
=> false
_.is.object(1);
=> false
_.is.object("string");
=> false
```
### is.not.object
``` javascript 
_.is.not.object({});
=> false;
_.is.not.object([]);
=> true
_.is.not.object(1);
=> true
_.is.not.object("string");
=> true
```
### if.is.object
``` javascript 
_.if.is.object({},function(){
   console.log("is object");
});
=> "is object"
```
### if.is.not.object
``` javascript 
_.if.is.not.object([],function(){
   console.log("is not object");
});
=> "is not object"
```

## Array