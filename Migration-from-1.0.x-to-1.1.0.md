Because of many changes in package structure of the 1.1.0, there are few changes that must be done during the migration from 1.0.x version to 1.1.0:
* Change all occurrences (in classes, pom.xml, etc) of
`info.ludwikowski`
to
`info.ludwikowski.fluentbuilder`
* [optional] change dependency to fluentbuilder to exclude **cglib**:
```


```