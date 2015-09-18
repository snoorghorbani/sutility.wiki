# camelCase
# dashCase
## pascalCase


Alternatively you can also use curly brackets:
```javascript
// identical to previous example
url: "/contacts/{contactId}" 
```

**Examples:**
 * `'/hello/'` - Matches only if the path is exactly '/hello/'. There is no special treatment for trailing slashes, and patterns have to match the entire path, not just a prefix.
 * `'/user/:id'` - Matches '/user/bob' or '/user/1234!!!' or even '/user/' but not '/user' or '/user/bob/details'. The second path segment will be captured as the parameter 'id'.
 * `'/user/{id}'` - Same as the previous example, but using curly brace syntax.
 * `'/user/{id:int}'` - The param is interpreted as Integer.


**Note:**
 * Parameter names may contain only word characters (latin letters, digits, and underscore) and must be unique within the pattern (across both path and search parameters).


#### Regex Parameters
A bonus to using curly brackets is the ability to set a Regular Expression rule for the parameter:
```javascript
// will only match a contactId of one to eight number characters
url: "/contacts/{contactId:[0-9]{1,8}}"
```

**Examples:**
 * `'/user/{id:[^/]*}'` - Same as `'/user/{id}'` from the previous example.
 * `'/user/{id:[0-9a-fA-F]{1,8}}'` - Similar to the previous example, but only matches if the id parameter consists of 1 to 8 hex digits.
 * `'/files/{path:.*}'` - Matches any URL starting with '/files/' and captures the rest of the path into the parameter 'path'.
 * `'/files/*path'` - Ditto. Special syntax for catch all.


**Warning:**
 * Don't put capturing parentheses into your regex patterns, the UrlMatcher in ui-router adds those itself around the entire regex. You're effectively introducing a second capture group for the same parameter, which trips up the numbering in the child URL. You can use non-capturing groups though, i.e. (?:...) is fine.
 * Regular expression can't include forward slashes as that's route segment delimiter
 * Route parameters with regular expressions can't be optional or greedy

