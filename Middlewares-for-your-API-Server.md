### Express Router: router.param(_name_, callback)

.param method adds callback triggers to route parameters, where _**name**_ is the name of the parameter and callback is the callback _function (req, res, next, id)_. 
* req, the request object.
* res, the response object.
* next, indicating the next middleware function.
* The value of the name parameter.
* The name of the parameter.

### The 4 types of Mongoose Middlewares 
#### - _document, model, aggregate & query_
In document middleware functions, `this` refers to the document.
* validate
* save
* remove
* init (note: init hooks are synchronous)

Model middleware is supported for the following model functions. In model middleware functions, `this` refers to the model.

* insertMany

Aggregate middleware is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object. In aggregate middleware, `this` refers to the aggregation object.

* aggregate

The following are model AND query functions. In query middleware functions, `this` refers to the query.

* count
* deleteMany
* deleteOne
* find
* findOne
* findOneAndDelete
* findOneAndRemove
* findOneAndUpdate
* remove
* update
* updateOne
* updateMany


to be continued

sources:

[express router param](https://expressjs.com/en/4x/api.html#router.param)

[mongoose middleware docs](https://mongoosejs.com/docs/middleware.html)

[mongoose populate virtuals](https://mongoosejs.com/docs/populate.html#populate-virtuals)

[mongoose subdocs](https://mongoosejs.com/docs/subdocs.html)