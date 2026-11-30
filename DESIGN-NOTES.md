# Understand how to design and justify the steps in an architectural design process.

## 1. Modularity

A modular and layered architecture in which every layer relies on the layer below it via an interface [1] (controller - service - repository).
The use of Dependency Inversion is to depend on abstractions instead of concrete classes, In the following case, we use the name of the 
`ProductRepository` interface instead of that of `InMemoryProductRepository` [2] as an argument in the class name of the service, `ProductService`.

## 2. Testability

The fields may be final due to the refactoring from field injection to constructor injection in ProductController and ProductService, 
meaning that fields will never be null or reassigned [3, 4]. The constructor signature specifies all the collaborators that the class requires, 
and the class can be instantiated easily in a test using the keyword new and passed mock implementations without private field injection using 
spring's reflection mechanism [3].

## 3. The Swap Test

Anything above the ProductRepository interface (ProductService & ProductController) will only rely on the signature of its methods [5].
Anything below (the storage implementation) can be changed, for example, change from InMemoryProductRepository to a database repository, 
without anything above being aware of it. Ensuring that the service is unaware and/or indifferent of how products are stored [5, 6].