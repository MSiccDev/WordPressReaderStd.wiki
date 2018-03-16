To get a new instance, either create an inline variable or use your favorite Locator:

```csharp
//inline var
var handler = new PostsHandler();

//MVVMLight (or any other Locator):
SimpleIoc.Default.Register<IPostsHandler>(()=> new PostsHandler());
```
If you want to add the "If-Modified-Since"-Header and "User-Agent"-Header, just fill in the parameters:

```csharp
//inline var
var handler = new PostsHandler(DateTime.Now, "MyAwesomeApp", "1.0.0");

//MVVMLight (or any other Locator):
SimpleIoc.Default.Register<IPostsHandler>(()=> new PostsHandler(DateTime.Now, "MyAwesomeApp", "1.0.0"));
```

#### getting a list of pages with default parameters:
```csharp
var pages = handler.GetPagesAysnc("yourBaseUrl");
```
Note that you have optional parameters for pages, page counts, and order of the results.

#### get a single page by its id:
```csharp
var page = handler.GetPageAsync("yourBaseUrl", 12345);
```
All above calls will result in a WordPressEntitySet<TWordPressEntity> or a WordPressEntity<TWordPressEntity>. If there was an error on the API side, the `Error` property will be filled, otherwise it will be `null` and the `Value` will hold the result.

