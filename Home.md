## Fluent builder annotations processor driven generator

### Motivation
When you are practicing TDD, you often need to prepare some objects for test. When mocks or stubs are not the best choise, or simply the wrong choise, it is nice approach you use fluent builders or assembler. The only disadvantage of those, is the fact, that creating them is a boring job. Let's use generator for this.

### Description
Generator is basically the annotation processor implementation, which scan classes, looking for `GenerateBuilder` annotation, and create (or update) builder for this class.

To be more specific, it generate a pair of classes. One of this class is always updated during the processing. The second one will be created only once, and you can put there you custom code to extend your builder functionality.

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
Builder can be extended by custom metods:
```
public abstract class OrderBuilder extends AbstractOrderBuilder<OrderBuilder> {
	public static OrderBuilder anOrder(){
		return AbstractBuilderFactory.createImplementation(OrderBuilder.class);
	}	
	public OrderBuilder realized(){
		return withRealized(true);
	}
}

@Test
public void shouldCreateRealizedOrder() {
	// when
	Order order = anOrder().realized().build();
	// then
	assertTrue(order.isRealized());
}
```




### Usage

#### Maven
Add dependency:
```
<dependency>
    <groupId>info.ludwikowski</groupId>
    <artifactId>fluentbuilder</artifactId>
    <version>1.0.4</version>
</dependency>
```
Configure *maven-processor-plugin*
```
<plugin>
    <groupId>org.bsc.maven</groupId>
    <artifactId>maven-processor-plugin</artifactId>
    <version>2.0.5</version>
    <executions>
        <execution>
            <id>generate-fluentbuilders</id>
            <goals>
                <goal>process</goal>
            </goals>
            <phase>generate-test-sources</phase>
            <configuration>
                <compilerArguments>
                <!-- additional generator params -->
                -Adebug=true -AuseIndefineArticles=true
                </compilerArguments>
                <processors>
                    <processor>info.ludwikowski.processor.FluentBuilderProcessor</processor>
                </processors>
                <outputDirectory>src/test/generated</outputDirectory>
            </configuration>
        </execution>
    </executions>
</plugin>
```

#### Ant

#### Eclipse

Not recomended, but can be configured in _Project Properties > Java Compiler > Annotation Processing_

#### Console

### Params description