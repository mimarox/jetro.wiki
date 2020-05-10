## The transformation API

The transformation API is what sets Jetro apart from other JSON libraries. You can use it like so:

```
public InputStream transformJson(final InputStream source) {
    return Jetro.transform(source).applying(
        new TransformationSpecification() {
            
            @Override
            public void specify() {
                at("$.foo[-]").addJsonValue(true);
                at("$.bar").replaceIf(jsonType -> jsonType instanceof JsonBoolean).with(1);
            }
        }).andReturnAsInputStream();
}
```

Besides the source and returned type there are a number of other types supported falling into three categories: stream, tree and objects. Besides the shown manipulation methods there are a number of other methods to support various other transformation patterns.

## Transform json directly

If you need transformations not supported by the transformation API, you can implement your own JsonVisitors.

```
public class MyJsonTransformer extends UniformChainedJsonVisitor<String> {
    private boolean isMyValue = false;

    @Override
    protected String beforeVisitValue(String value) {
        String result = value;
        if (isMyValue) {
            result = "My new value string";
            isMyValue = false;
        }
        return result;
    }

    @Override
    protected void afterVisitProperty(String name) {
        isMyValue = "myvalueProperty".equalsIgnoreCase(name);
    }
}
```

Start your transformation:
```
public String tranformJson(final String source) {
    return Jetro.transform(source).applying(new MyJsonTransformer()).andReturnAsJson();
}
```


## Map objects from json

Write your transformer:
```
class FavoritesTransformer extends UniformChainedJsonVisitor<String> {
	private ObjectMapper mapper = new ObjectMapper();

	@Override
	protected String beforeVisitValue(String value) {
		// TODO Implement logic to determine the correct values for the favorite object
		Favorite favorite = new Favorite();
		favorite.setPath(value);
		favorite.setTitle("Title for: " + value);

		mapper.merge(favorite).into(getNextVisitor());

		// return null to prevent writing the original value to the resulting JSON
		return null;
	}
}
```

Init your transformation:
```
return Jetro.transform(source)
.applying(new FavoritesTransformer())
.andReturnAsObject(BeanContainingFavorite.class);
```
