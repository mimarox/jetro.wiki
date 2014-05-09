## Transform json directly

This is useful if you don't need any mapping from json to object, if you just do smaller transformations (changing values, adding new properties), this stream-oriented transformation is very fast:

```
public class MyJsonTransformer extends UniformChainedJsonVisitor<String> {
    private boolean isMyValue = false;

    public JobsJsonTransformer(JsonVisitor<String> writer) {
        super(writer);
    }

    @Override
    protected String beforeVisitValue(String value) {
        String result = value;
        if (isMyValue) {
            result = "My new value string";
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
public String tranformJson(String in) {
    JsonReturningVisitor writer = new JsonReturningVisitor();
    MyJsonTransformer myTransformer = new MyJsonTransformer(writer);
	StreamVisitingReader reader = new StreamVisitingReader(new JsonReader(new StringReader(in)));
	try {
		reader.accept(myTransformer);
	} finally {
		try {
			reader.close();
		} catch (IOException e) {
			LOG.error("Failed executing transformation.", e);
		}
	}
	return writer.getVisitingResult();
}
```


## Map objects from json

Write your transformer:
```
class FavoritesTransformer extends UniformChainedJsonVisitor<String> {
	private ObjectMapper mapper = new ObjectMapper();

	public FavoritesTransformer(JsonVisitor<String> writer) {
		super(writer);
	}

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
JsonReturningVisitor writer = new JsonReturningVisitor();
FavoritesTransformer favoritesTransformer = new FavoritesTransformer(writer);
StreamVisitingReader reader = new StreamVisitingReader(new JsonReader(new StringReader(in)));
try {
	reader.accept(favoritesTransformer);
} finally {
	try {
		reader.close();
	} catch (IOException e) {
		LOG.error("Failed executing Favorites transformer.", e);
	}
}
return writer.getVisitingResult();
```
