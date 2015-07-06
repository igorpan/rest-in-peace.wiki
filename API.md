## Resource

### query([query])

> Used for retrieving **list** of **resource instances**. Returns a **promise**.

#### Params

1. **query** (optional): object which will be used to construct a query string

#### Examples

    // GET http://www.someapi.com/api/examples
    Resource.query().then(function (instances) {
        console.log('Found ' + instances.length + ' items');
        console.log('First item name: ' + instances[0].name);
    });

    // GET http://www.someapi.com/api/examples?a=5&q=Asd
    Resource.query({ a: 5, q: 'Asd' }).then(function (instances) {
        console.log('Found ' + instances.length + ' items');
        console.log('First item name: ' + instances[0].name);
    });


### get([id])

> Used for retrieving **single instance** of a resource. Returns a **promise**.

#### Params

1. **id** (optional): Resource ID to be retrieved. ID can be skipped for *singleton resources*, when there is only one instance of it. E.g. 'Dashboard', 'MyProfile' etc.

#### Examples

    // GET http://www.someapi.com/api/examples/15
    Resource.get(15).then(function (instance) {
        console.log('Item name: ' + instance.name);
    });

    // GET http://www.someapi.com/api/examples
    Resource.get().then(function (instance) {
        console.log('Item name: ' + instance.name);
    });

## Resource Instance

### $get()

> Used to refresh resource instance data from the server, not used very often.
 
#### Examples

    // instance: { id: 10, name: 'Some new name' }
    // GET http://www.someapi.com/api/examples/10
    instance.$get().then(function (resourceInstance) { 
        // instance.name: 'Old name from server'
        // Please note that resourceInstance === instance: They reference the same object.
    });

### $delete(), $remove(), $destroy()

> Used to delete resource instance from server.

#### Examples

    // instance: { id: 10, name: 'Some name' }
    // DELETE http://www.someapi.com/api/examples/10
    instance.$delete().then(function (resourceInstance) { 
        console.log('Example ' + instance.id + ' was deleted successfully');
        // Please note that resourceInstance === instance: They reference the same object.
    });

### $save()

> Used to create a new resource instance on server or updates existing one.

#### Examples


    // If instance doesn't have ID assigned, it will get created
    var instance = new Resource({ a: 5, b: 10 })
    // POST http://www.someapi.com/api/examples
    // { "a": 5, "b": 10 }
    instance.$save().then(function (resourceInstance) {
        console.log('A new example #' + instance.id + ' was created');
    });

    // If it has an id, it will be updated
    Resource.get(10).then(function (instance) {
        // PATCH http://www.someapi.com/api/examples/10
        // { "id": 10, "name": 'New name' }
        instance.name = 'New name';
        instance.$save();
    });

### $attrs([attrs])

> Used to get/set instance attributes

#### Params

1. **attrs** (optional): Object containing parameters to be assigned. If not provided, current parameters will be returned.

#### Examples

    var instance = new Resource({ a: 5, b: 10 });
    // get attributes
    var attributes = instance.$attrs();
    // attributes: { a: 5, b: 10 }
    
    // set attributes
    instance.$attrs({ a: 13 });
    attributes = instance.$attrs();
    // attributes: { a: 13, b: 10 }

### $url()

> Used to get URL to instance of a resource

#### Examples

    Resource.get(15).then(function (instance) {
        // instance.$url(): 'http://www.someapi.com/api/examples/15'
    });

### $id()

> Used to get ID of an instance of a resource

    Resource.get(15).then(function (instance) {
        // instance.$id(): 15
    });    