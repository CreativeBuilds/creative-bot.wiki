In 2.0 you have access to advanced variables. For instance, you may edit/remove users in your users list through this custom variable or function.

To do so you must have eval on, this is how you interact with the code.

## Hints
- Promise<Some Object> - This is a Javascript Promise that returns `Some Object`. You can read up more on promises [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- username - This is the blockchain id of the user as denoted by the [dlive api](https://docs.dlive.tv/api/api/query)

***
## Functions
| name | inputs | returns | 
|--|--|--|
| GetUserById | username: the blockchain id of the user | Promise<User object> |