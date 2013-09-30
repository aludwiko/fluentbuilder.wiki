Generator is basically the annotation processor implementation, which scan classes, looking for `GenerateBuilder` (or JPA) annotation, and create (or update) builder for this class.To be more specific, it generate a pair of classes. One of this class is always updated during the processing. The second one will be created only once, and you can put there you custom code to extend your builder functionality. Initialization of class fields is based on reflections and abstract proxy. 

The biggest advantage of this project is that **builders methods not required setters to works**, where almost all known generators use setters. From now on you don't have to ruin your class encapsulation to use builders.

For class:
```
@GenerateBuilder
public class Order {
	private List<OrderItem> items;
	private Date createDate;
	private boolean realized;

	public boolean isRealized() {
		return realized;
	}
	public void orderRealized() {
		// very complex implementation
		realized = true;
	}
}
```
Generator will produce:
```
public abstract class AbstractOrderBuilder<B> extends AbstractBuilder<Order, B> {
	public abstract B withItems(List<OrderItem> items);
	public abstract B withCreateDate(Date createDate);
	public abstract B withRealized(boolean realized);
	public B withItems(OrderItem... items){
		return withItems(new ArrayList<OrderItem>(Arrays.asList(items)));
	}
}
```
and:
```
public abstract class OrderBuilder extends AbstractOrderBuilder<OrderBuilder> {
	public static OrderBuilder anOrder(){
		return AbstractBuilderFactory.createImplementation(OrderBuilder.class);
	}
}
```
Usage:
```
@Test
public void shouldCreateRealizedOrder() {
	// when
	Order order = anOrder().withRealized(true).build();
	// then
	assertTrue(order.isRealized());
}
```
Builder can be extended by custom metods (remember not to put them in Abstract*Builder class), which can't be abstract. Those methods can also use domain methods of target class:
```
public abstract class OrderBuilder extends AbstractOrderBuilder<OrderBuilder> {
	public static OrderBuilder create() {
		return AbstractBuilderFactory.createImplementation(OrderBuilder.class);
	}
	public OrderBuilder realized() {
		Order order = targetObject();
		// invoking real domain method
		order.orderRealized();
		// other methods
		return builder();
	}
}
```
Usage:
```
@Test
public void shouldCreateRealizedOrder() {
	// when
	Order order = anOrder().realized().build();
	// then
	assertTrue(order.isRealized());
}
```