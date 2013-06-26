## Fluent builder generator (under development)

Java liblary that provides easy way for generating simple object fluent builder, based on fields. Such builder may be very usefull for testing.

### Advatages:
* easy to use
* no reflections

### Disadvantages:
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