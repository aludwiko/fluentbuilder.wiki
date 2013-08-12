## Fluent builder annotations processor driven generator

### Motivation
When you are practicing TDD, you often need to prepare some objects for test. When mocks or stubs are not the best choise, or simply the wrong choise, it is nice approach you use fluent builders or assembler. The only disadvantage of those, is the fact, that creating them is a boring job. Let's use generator for this.

### Usage
Generator is basically the annotation processor implementation, which scan classes, looking for `GenerateBuilder` annotation, and create (or update) builder for this class.

To be more specific, it generate a pair of classes. One of this class is always updated during the processing. The second one will be created only once, and you can put there you custom code to extend your builder functionality.

#### Maven

#### Ant
* builder code must be placed inside production classes
* no support for UPPERCASE package names

## Examples:
1. For class
```java
public class Sample implements Serializable {

	private static final long serialVersionUID = 2631948252607310591L;
	private final String SOME_CONSTANCE = "SOME_CONSTANCE";

	private int id;
	private String name;
}
```
usign defalts
```java
FluentBuilderGenerator.forClass(Sample.class).printBuilder();
```
builder will generatr code to sysout:
```java
/** 
 * Fluent builder for Sample
 * @formatter:off
 */
public static Builder builder() {
	return new Builder();
}

public static class Builder {

	private final Sample sample = new Sample();

	public Builder withId(int id) { sample.id = id; return this; }
	public Builder withName(String name) { sample.name = name; return this; }

	public Sample build() { return sample;}
}
/** @formatter:on */
```
this code should be placed inside our class:
```java
public class Sample implements Serializable {
	...
	private int id;
	private String name;
	
	/** 
	 * Fluent builder for Sample
	 * @formatter:off
	 */
	public static Builder builder() {
		return new Builder();
	}

	public static class Builder {

		private final Sample sample = new Sample();

		public Builder withId(int id) { sample.id = id; return this; }
		public Builder withName(String name) { sample.name = name; return this; }

		public Sample build() { return sample;}
	}
	/** @formatter:on */
}
```