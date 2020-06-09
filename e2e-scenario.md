# Show main flow, get data, update data, get updated data

* test entities: Post, Article, Log
* module configuration as: 
  * Post as read and write
  * Article as read
  * Log as write
* test 1. run test project, and call "/synchronization/init", expect empty object with watermellonDB format

```
{
  "changes": {
    "posts": {
      created: [],
      updated: [],
      deleted: [],
    },
   "articles": {
      created: [],
      updated: [],
      deleted: [],
    },
   "logs": {
      created: [],
      updated: [],
      deleted: [],
    },
  },
  "lastPulledAt": 1591574768655
}
```
* test 2 - run test project, and call "/synchronization/push", with new Posts and with new Logs
```
{
  changes: {
    posts: {
      created: [
        {id: '1', foo: 'test'},
        {id: '2', foo: 'test2'}
      ],
      updated: [],
      deleted: [],
    },
   articles: {
      created: [],
      updated: [],
      deleted: [],
    },
   logs: {
      created: [
        {id: 1, text: "Login"}, 
        {id: 2, text: "Logout"}
      ],
      updated: [],
      deleted: [],
    },
  },
}
```
 expect 200 status code

* test 3. - run test project, and call "/synchronization/init", expect data in object with watermellonDB format
```
{
  changes: {
    posts: {
      created: [
        {id: '1', foo: 'test'},
        {id: '2', foo: 'test2'}
      ],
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
  "lastPulledAt": 1591574768655
}
```

* test 4. push changes - run test project, and call "/synchronization/push", expect data in object with watermellonDB format
```
{
  changes: {
    posts: {
      created: [],
      updated: [
        {id: '1', foo: change}
      ],
      deleted: [
        '2'
      ],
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

* test 5. pull changes - run test project, and call "/synchronization/pull", with query param lastPulledAt with timestamp from latest init api call, expect changes data in object with watermellonDB format
```
{
  changes: {
    posts: {
      created: [],
      updated: [
        {id: 1, foo: change}
      ],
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
* test 6. admin add new Article and edit Post outside of synchronization protocol e.g from back-office 
```
articleRepository.save({id: '1', name: "Product"})
postRepository.update({id: '1', foo: "adminChange"})
```
change data by typeORM (logic in `AbstractSynchronizableEntity` should do all work)
 - run test project,  and call "/synchronization/pull", with query param lastPulledAt with timestamp from latest api call, expect changes data in object with watermellonDB format
```
{
  changes: {
    posts: {
      created: [],
      updated: [
        {id: '1', foo: "adminChange"}
      ],
      deleted: [],
    },
   articles: {
      created: [{id: '1', name: "Product"}],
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