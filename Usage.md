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
```
<javac srcdir="${src.dir}" failonerror="false" fork="true">
	<compilerarg value="-proc:only"/>
	<compilerarg line="-processor info.ludwikowski.processor.FluentBuilderProcessor"/>
	<compilerarg line="-s src/test/generated"/>
	<compilerarg line="-Adebug=true"/>
	<compilerarg line="-AacceptJavaPersisentceAnnotations=true"/>
	<classpath refid="classpath"/>
</javac>
```

#### Eclipse
Not recomended, but can be configured in _Project Properties > Java Compiler > Annotation Processing_

#### Console
If you don't want, or simple can't, use maven, ant, or mark your classes with additional annotations. You can generate builder classes body to sysout and manually create this classes.
```
AbstractBuilderGenerator.forClass(Order.class)
								.withIndefiniteArticles(false)
								.withVarargsForCollections(false)
								// join two builders in one class
								// .printSingleBuilder();
								.printBuilders();
```

### Params description