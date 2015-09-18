``` javascript
    is.array = function (_var) {
        return Object.prototype.toString.call(_var) === '[object Array]';
    };
```