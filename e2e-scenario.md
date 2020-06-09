* test entities: Post, Article, Log
* module configuration as: 
  * Post as read and write
  * Article as read
  * Log as write
* test 1. run test project, and call /synchronization/init expect empty object with watermellonDB format

```
{
  changes: {
    posts: {
      created: [],
      updated: [],
      deleted: [],
    },
   articles: {
      created: [],
      updated: [],
      deleted: [],
    },
   logs: {
      created: [],
      updated: [],
      deleted: [],
    },
  },
}
```
