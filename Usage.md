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