## Fluent builder annotations processor driven generator

### Motivation
When you are practicing TDD, you often need to prepare some objects for test. When mocks or stubs are not the best choise, or simply the wrong choise, it is nice approach you use fluent builders or assembler. The only disadvantage of those, is the fact, that creating them is a boring job. Let's use generator for this.

### Usage
Generator is basically the annotation processor implementation, which scan classes, looking for `GenerateBuilder` annotation, and create (or update) builder for this class.

To be more specific, it generate a pair of classes. One of this class is always updated during the processing. The second one will be created only once, and you can put there you custom code to extend your builder functionality.

#### Maven


#### Ant

#### Eclipse

Not recomended, but can be configured in _Project Properties > Java Compiler > Annotation Processing_

#### Console

### Params description