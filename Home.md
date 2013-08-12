## Fluent builder annotations processor driven generator

### Motivation
When you are practicing TDD, you often need to prepare some objects for test. When mocks or stubs are not the best choise, or simply the wrong choise, it is nice approach you use fluent builders or assembler. The only disadvantage of those, is the fact, that creating them is a boring job. Let's use generator for this.

### [Description](https://github.com/aludwiko/fluentbuilder/wiki/Description)
### Description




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