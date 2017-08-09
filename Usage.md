* [Maven](https://github.com/aludwiko/fluentbuilder/wiki/Usage#maven)
* [Ant](https://github.com/aludwiko/fluentbuilder/wiki/Usage#ant)
* [Eclipse](https://github.com/aludwiko/fluentbuilder/wiki/Usage#eclipse)
* [Console](https://github.com/aludwiko/fluentbuilder/wiki/Usage#console)
* [Params description](https://github.com/aludwiko/fluentbuilder/wiki/Usage#params-description)
* [Examples](https://github.com/aludwiko/fluentbuilder/wiki/Usage#examples)


#### Maven
Add repository:
```
<repositories>
	<repository>
		<id>my.mvn.repo</id>
		<url>https://raw.github.com/aludwiko/mvn-repo/master</url>
		<snapshots>
			<enabled>true</enabled>
			<updatePolicy>always</updatePolicy>
		</snapshots>
	</repository>
</repositories>
```
or [download](https://github.com/aludwiko/mvn-repo/tree/master/info/ludwikowski/fluentbuilder) latest version and install it manually in your maven repository. 

Add dependency:
```
<dependency>
    <groupId>info.ludwikowski</groupId>
    <artifactId>fluentbuilder</artifactId>
    <version>1.1.1</version>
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

It is also good idea to use *build-helper-maven-plugin* to attach generated sources for tests (also works in eclipse when importing existing maven project)
```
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
                    <source>src/test/generated</source>
                </sources>
            </configuration>
        </execution>
    </executions>
</plugin>
```

#### Ant
Add to your *classpath* latets version of [fluentbuilder](https://github.com/aludwiko/mvn-repo/tree/master/info/ludwikowski/fluentbuilder)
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
Not recomended for large projects, but can be configured in _Project Properties > Java Compiler > Annotation Processing_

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
* **builderClassPrefix** - default is _Abstract_
* **builderClassPostfix** - default is _Builder_ 
* **buildMethodName** - default is _build_
* **methodPrefix** - default is _with_
* **generateStaticCreateMethod** - default is _true_, generator aromatically generate builder static create method.
* **useIndefiniteArticles** - default is _true_, static method for builder creation will have a name as indefinite article of class name, eg. for class _Order_, builder creation method will have _anOrder_ name.
* **ignoredClassPrefix** - ignored class prefix for builder creation method name, useful for legacy code containing strange prefixes like "I", "C", etc.
* **staticCreateMethodName** - if not set, generator will produce builder creation method name based on class name (see useIndefiniteArticles, ignoredClassPrefix), otherwise it will use param value as method name.
* **generateVarargsForCollections** - default is _true_, builder will generate extra methods for collections initialization
* **acceptJavaPersisentceAnnotations** - defalut is _false_, if true, in addition to `GenerateBuilder` annotation builder will search also for JPA entity annotations.
* **debug** - default is false, additional information during processing
* **ignoreFields** - (since 1.1.0) semicolon separated lists of regexps that matches fields that should be ignored during builder generation. Useful when you want to skip some technical fields, e.g. from ORM.

#### Examples
You can find many examples in project [tests](https://github.com/aludwiko/fluentbuilder/tree/master/src/test/java/info/ludwikowski/fluentbuilder/sampletest).