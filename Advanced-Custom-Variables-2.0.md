In 2.0 you have access to advanced variables. For instance, you may edit/remove users in your users list through this custom variable or function.

To do so you must have eval on, this is how you interact with the code.

## Hints
- Promise<Some Object> - This is a Javascript Promise that returns `Some Object`. You can read up more on promises [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- username - This is the blockchain id of the user as denoted by the [dlive api](https://docs.dlive.tv/api/api/query) not to be confused with *DISPLAYNAME* which is the actual name you see on dlive.

***
## Functions
| name | inputs | returns | 
|--|--|--|
| GetUserById | username (NOT DISPLAYNAME) | Promise<User object> |