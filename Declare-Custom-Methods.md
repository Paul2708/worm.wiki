A repository provides CRUD operations out of the box.
To extend this functionality, adding new methods to the repository without implementing them is possible.
Worm transforms the Java method into a database operation based on the method name.

## Find By Multiple Attributes
By default, finding an entity by its unique id is only possible.
This can be extended to different and multiple attributes.

The following example showcases this feature.

```java
public interface PersonRepository extends CrudRepository<Person, String> {

  Optional<Person> findByNameAndAge(String name, int age);

  List<Person> findByName(String name);
}
```