Dependency Injection (DI) is a design pattern. It promotes loose coupling and modularity by providing dependencies at runtime and separates the concern of object creation from business logic.

# ** Constructor Injection**
In constructor injection, Spring provides the dependencies of a class through its constructor at the time of initializing the object.
When Spring creates an instance of the class, it passes the required dependencies as arguments to the constructor. In Spring, we achieve constructor injection by annotating the constructor with @Autowired

**# why is it better to use than @Autowire ?**

**1.Immutability**
Spring provides immutable objects to be set during object instantiation in constructor injection. It makes the fields immutable by marking them as final, ensuring you cannot accidentally modify the injected dependencies in your code.

**2. Explicit Dependencies**
Constructor injection makes the dependencies of a class explicit, as you list them as parameters in the constructor. It makes the dependencies of a class clear and visible, making it easier for other developers to understand the relationships between classes and their dependencies.

**3.Compile-time Safety**
Constructor injection provides compile-time safety by ensuring that we provide all the required dependencies when creating an instance of a class. It helps catch missing or incorrect dependencies at compile-time, reducing the likelihood of runtime errors.

**4.Fail Fast**
Suppose a required dependency is missing or cannot be resolved. In that case, constructor injection will cause the application to fail during startup. It is considered a good practice, allowing developers to catch configuration issues early rather than discover them later during runtime.

