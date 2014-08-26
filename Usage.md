##Getting Started

###Builder Generation Before Test Phase

To use the FluentBuilderGenerator for generating builder classes you need to add the FluentBuilderGenerator as a dependency to your Maven POM. After that you must also add the maven-processor-plugin to the build plugins. Here you define your settings for the FluentBuilderGenerator:

```xml
<plugin>
        <groupId>org.bsc.maven</groupId>
        <artifactId>maven-processor-plugin</artifactId>
        <version>2.0.5</version>
        <executions>
          <execution>
            <id>generate-fluentbuilders</id>
            <phase>generate-test-sources</phase>
            <goals>
              <goal>process</goal>
            </goals>
            <configuration>
              <compilerArguments>-Adebug=true -AuseIndefineArticles=true -encoding UTF-8</compilerArguments>
              <processors>
                <processor>info.ludwikowski.fluentbuilder.processor.FluentBuilderProcessor</processor>
              </processors>
              <sourceDirectory>src/test/java/de/bluecarat/dummy/example</sourceDirectory>
              <outputDirectory>target/generated-sources</outputDirectory>
            </configuration>
          </execution>
        </executions>
</plugin>
```

Now add a @GenerateBuilder annotation (and its import) to every class for which you want to generate a builder.

With these settings you will generate builder classes for every annotated class which is found in "src/test/java/de/bluecarat/dummy/example" and its subdirectories. This will take place during the "generate-test-sources" phase. The generated builders can be found in "target/generated-sources". The "compilerArguments" tag can be used to set additional parameters and settings for the generator.

###Usage of the Builder Classes for Tests

At first you have to make sure that your "target/generated-sources" (or custom directory) is in your project's build path during the test phase. The build-helper-maven-plugin can help with that:

```xml
<plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>build-helper-maven-plugin</artifactId>
        <version>1.9</version>
        <executions>
          <execution>
            <id>add-test-source</id>
            <phase>generate-test-sources</phase>
            <goals>
              <goal>add-test-source</goal>
            </goals>
            <configuration>
              <sources>
                <source>target/generated-sources</source>
              </sources>
            </configuration>
          </execution>
		</executions>
</plugin>
```

After that you can statically import the necessary builders into your test class.

```java
import static de.bluecarat.dummy.example.SampleClassBuilder.aSampleClass;
```

Now you can finally create custom SampleClass objects by chaining your parameters together and initializing it with the build() method at the end of your chain.

```java
final SampleClass testObject = aSampleClass.withName("Test").withId(0).build();
```

##Advanced Features
###Selecting a Specific Constructor
Let's assume you have a class with different constructors and you want to test the object creation routine of a specific constructor. For this case the Fluent Builder Generator generates "constructedWith" methods. To identify which constructor will be used the names of these methods is "constructedWith" as prefix and the constructor's parameter names as suffix. As an example we take a look into the MultiConstructorSampleClass which is used for integration testing the Fluent Builder Generator.

```java
@GenerateBuilder
public class MultiConstructorSampleClass {

    final private boolean thirdCon;
    final private int constructorCounter;

    public MultiConstructorSampleClass() {
        this.constructorCounter = 1;
        this.thirdCon = false;
    }

    public MultiConstructorSampleClass(final int parameter1) {
        this.constructorCounter = 2;
        this.thirdCon = false;
    }

    public MultiConstructorSampleClass(final int parameter1, final boolean parameter2) {
        this.constructorCounter = 3;
        this.thirdCon = true;
    }

    public int getIndexOfConstructorUsedForInitialization() {
        return constructorCounter;
    }

    public boolean getThirdCon() {
        return thirdCon;
    }

}
```
For this class the following builder will be generated.

```java
public abstract class AbstractMultiConstructorSampleClassBuilder<B> extends AbstractBuilder<MultiConstructorSampleClass, B> {

	public abstract B constructedWith();
	public abstract B constructedWithParameter1(int parameter1);
	public abstract B constructedWithParameter1AndParameter2(int parameter1, boolean parameter2);
}
```
Now you can choose which constructor you use to get an instance of the MultiConstructorSampleClass.
```java
import static de.bluecarat.fluentbuilder.integration.samples.MultiConstructorSampleClassBuilder.aMultiConstructorSampleClass;

public class ConstructedWithExample	{

final MultiConstructorSampleClass constructedByFirstConstructor = aMultiConstructorSampleClass.constructedWith().build();
final MultiConstructorSampleClass constructedBySecondConstructor = aMultiConstructorSampleClass.constructedWithParameter1(1).build();
final MultiConstructorSampleClass constructedByThirdConstructor = aMultiConstructorSampleClass.constructedWithParameter1AndParameter2(2, true).build();

assertThat(constructedByFirstConstructor.getIndexOfConstructorUsedForInitialization(), 1);
assertThat(constructedByFirstConstructor.getThirdCon(), false);
assertThat(constructedBySecondConstructor.getIndexOfConstructorUsedForInitialization(), 2);
assertThat(constructedBySecondConstructor.getThirdCon(), false);
assertThat(constructedByThirdConstructor.getIndexOfConstructorUsedForInitialization(), 3);
assertThat(constructedByThirdConstructor.getThirdCon(), true);

}
```

###Setting a hidden field
Let's assume you have a class which hides a field from its superclass because the fields have the same name. The BLUECARAT Edition of the Fluent Builder Generator is able to handle this case and you can choose which specific field you want to set.
Let's take a look at the example classes.

TopSampleClass.java
```java
@GenerateBuilder
public class TopSampleClass {

    private int duplicatedInTopAndSingleInheritanceClass;

    public int getTopSampleClassDuplicatedInTopAndSingleInheritanceClass() {
        return duplicatedInTopAndSingleInheritanceClass;
    }
```

SingleInheritanceClass.java
```java
@GenerateBuilder
public class SingleInheritanceClass extends TopSampleClass {

    private int duplicatedInTopAndSingleInheritanceClass;

    public int getSingleInheritanceClassDuplicatedInTopAndSingleInheritanceClass() {
        return duplicatedInTopAndSingleInheritanceClass;
    }

}
```

For the SingleInheritanceClass the following builder class is generated.

```java
public abstract class AbstractSingleInheritanceClassBuilder<B> extends AbstractBuilder<SingleInheritanceClass, B> {
	@ReferencedField("de.bluecarat.fluentbuilder.integration.samples.SingleInheritanceClass.duplicatedInTopAndSingleInheritanceClass")
	public abstract B withDuplicatedInTopAndSingleInheritanceClass(int duplicatedInTopAndSingleInheritanceClass);
	public abstract B constructedWith();
    @ReferencedField("de.bluecarat.fluentbuilder.integration.samples.TopSampleClass.duplicatedInTopAndSingleInheritanceClass")
	public abstract B withTopSampleClassDuplicatedInTopAndSingleInheritanceClass(int duplicatedInTopAndSingleInheritanceClass);
}
```
As you can see both classes have a field named "duplicatedInTopAndSingleInheritanceClass". The field of the SingleInheritanceClass hides the field of its superclass.
The Fluent Builder Generator generates "with" methods for both fields in the SingleInheritanceClass' builder. The setter for the hidden field uses the superclass' name as prefix in front of the field name. This way you can choose which field you want to set.
```java
import static de.bluecarat.fluentbuilder.integration.samples.SingleInheritanceClassBuilder.aSingleInheritanceClass;

public class HiddenFieldExample	{

final SingleInheritanceClass ownFieldChanged = aSingleInheritanceClass.withDuplicatedInTopAndSingleInheritanceClass(1).build();
final SingleInheritanceClass superFieldChanged = aSingleInheritanceClass.withTopSampleClassDuplicatedInTopAndSingleInheritanceClass(2).build();

assertThat(ownFieldChanged.getSingleInheritanceClassDuplicatedInTopAndSingleInheritanceClass(), 1);
assertThat(superFieldChanged.getTopSampleClassDuplicatedInTopAndSingleInheritanceClass(), 2);

}
```

### Processor Arguments
In the compilerArguments Tag of the maven-processor-plugin configuration you can add arguments for the processor. The following options are available.

Argument Name | Argument Type | Description
--------------|---------------|------------
debug|Boolean|Choose if you want to print debug information (default: false)
methodPrefix|String|Prefix for setter methods (default: with)
buildMethodName|String|Name for target object creation method (default: build)
builderClassPostfix|String|Postfix for builder class name (default: Builder)
builderClassPrefix|String|Prefix for abstract builder class names (default: Abstract)
staticCreateMethodName|String|Sets the name for the static create method.
generateStaticCreateMethod|Boolean|Choose if a static create method should be generated (default: true)
generateVarargsForCollections|Boolean|Choose if setters with varargs should be generated for collection fields (default: true)
acceptJavaPersistenceAnnotations|Boolean|Choose if Java Persistence Annotations should be allowed. (default: false)
ignoredClassPrefix|String|Prefix which is ignored when getting a class name. (default: empty)
useIndefiniteArticles|Boolean|Choose if you want to add an indefinite article in front of the static create method. (default: true)