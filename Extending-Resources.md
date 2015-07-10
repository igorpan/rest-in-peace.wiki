By default, Resource offers a few handy methods that will suffice for most use-cases. Sometimes, however, you might want to add additional abilities to them.

Fortunately, that's a really easy thing to do!

### Extending Resource: adding a `count()` method

Say you have an `Article` resource. But other than default REST actions, it has one more: **count**. So by calling `GET /api/articles/count`, you'll get total number of Articles that exist.
Let's see how we can add that functionality to our `Article` resource:

    var ArticleModel = resource({
        url: '/api/articles'
    });

    ArticleModel.count = function () {
        return ArticleModel.httpClient.request('GET', this.url() + '/count');
    };

    ArticleModel.count().then(function (response) {
        console.log(response); // Ta-da!
    });

### Extending Resource instance: adding a `$getTotalLength()` method

Now let's imagine you want to get joined lengths of title and content of an article. Doing `article.title.length + article.content.length` would be annoying and would be duplicated if you're using it multiple places. Let's make **every** article instance have a `$getTotalLength()` which will do that for us!

    var ArticleModel = resource({
        url: '/api/articles
    });

    ArticleModel.prototype.$getTotalLength = function () {
        return this.title.length + this.content.length;
    };

    ArticleModel.get(123).then(function (article) {
        console.log('My total length is: ' + article.$getTotalLength()); 
    });

> Have in mind that all methods/properties attached to Resource prototype should be prefixed with a `$`. This prevents serialization/deserialization issues as properties that start with `$` are simply skipped.
