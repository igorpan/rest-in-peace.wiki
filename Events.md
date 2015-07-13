Resources fire the following events which you can use to customize different things.

## Listening to events

Attaching event listeners to your resources is easy and can be done in one of the following ways.

### Through config object when creating a Resource

```
var articleStorage = [];

var ArticleModel = resource({
   url: '/api/articles',
   on: {
       deserialize: function (data) {
           // Create date object from date string
           data.createdAt = new Date(data.createdAt);
       },
       initialize: function (article) {
           // Once initialized, push article to storage array
           articleStorage.push(article); 
       },
       delete: function (article) {
           // Remove article from storage array after it has been
           // deleted from the server
           var index = articleStorage.indexOf(article);
           articleStorage.splice(index, 1);
       }
   } 
});
```

### By attaching it afterwards using `on` method

```
ArticleModel.on('save', function () {
    console.log('An Article has been saved');
});
```

## List of available events

### initialize

Fired right after instance of a resource has been initialized and attributes have been assigned to it. Useful for attaching additional calculated properties, or modifying existing ones.

### save

Fired after resource instance has been saved on the server.

### query

Fired after list of resource instances has been fetched from the server.

### delete

Fired after resource instance has been deleted from the server.

### get

Fired after resource instance has been fetched from the server.

### deserialize

Fired **after data is fetched** from server and **just before attributes are sent** to resource instance. Very useful for transforming data (like Dates) from string representation returned from server to objects / instances.

### serialize

Fired **just before data is sent** to server. Useful for transforming data from object to string representation where needed (Date objects for example).

### pre_request

Fired **just before request** is sent to server. Useful for attaching additional data to request (attaching CSRF token for example).

### post_request

Fired after response has been has been received from the server.