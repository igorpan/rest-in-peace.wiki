Very often will you encounter a situation where you want to add same functionality to multiple Resources. R.IP. provides an easy way to do this: through plugins. They are incredibly easy and simple to write. As a matter of fact, some "core" functionality is provided through plugins which are just enabled by default.


Plugin is really nothing more than a **simple function** which receives **one parameter: Resource object**.


### Console logger plugin

Let's create a console logger plugin. It will log in browser console whenever a resource instance is saved or deleted.

```
function ConsoleLogger(Resource) {
    Resource.on('save', function (instance) {
        console.log(instance.singularName + ' has been saved!');
    });
    Resource.on('delete', function (instance) {
        console.log(instance.singularName + ' has been deleted!');
    });
}

var ArticleModel = resource({
    url: '/api/articles',
    plugins: [ConsoleLogger]
});
ArticleModel.singularName = 'Article';

var CategoryModel = resource({
    url: '/api/categories',
    plugins: [ConsoleLogger]
});
CategoryModel.singularName = 'Category';

var CarModel = resource({
    url: '/api/cars'
});
```

Done! Now whenever you save or delete an `Article` or a `Category`, it will get logged in the console. If you, however, save/delete a `Car` instance, it won't get logged.

You can check out the code of [`SnapshotPlugin`](https://github.com/igorpan/rest-in-peace/blob/master/plugins/snapshot.js) (included by default) to see how it works.