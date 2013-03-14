Sometimes you need to be able to initialize a vertex or edge is added to the graph knowing the type of frame that it was created with.

The `FrameInitializer` interface allows a newly added vertex or edge to be initialized before it is returned to the user.

```java
public interface FrameInitializer {
	/**
	 * @param kind The kind of frame. 
	 * @param framedGraph The graph.
	 * @param element The new element that is being inserted into the graph.
	 */
	public void initElement(final Class<?> kind, final FramedGraph<?> framedGraph, final Element element);
}
```

To use the initializer simply register it with the `FramedGraph` graph.
```java
FrameInitializer myInitializer = new FrameInitializer();
FramedGraph g = new FramedGraph(...);
g.registerFrameInitializer(myInitializer);

Person p = g.addVertex(Person.class); //myInitializer is called.
```
Every registered initializer is called before returning the new element.

Some possible use cases
* You want to save the type information of the frame to the vertex.
* You want to set the default property values of the vertex based on the frame type.