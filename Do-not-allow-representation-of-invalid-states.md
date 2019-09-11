When creating objects, make it mandatory to provide all relevant information during creation. If absolutely necessary it is ok to allow the change in some fields as long as the state of the object instance remains valid.

# Bad example

```csharp

class Person {
  public string Name {get; set;}

  public Person() {}
}

...

Person programmer = new Person();
programmer.Name = "Alberto";

```

This is incorrect because it allows us to create a person without a name. Even though this could be a "valid" state for some newborns, it is usually not what we want to represent (and anyway anybody that is old enough to program should have a name 😄)

# Good Example

```csharp

class Person {
  public string Name { get; }

  public Person(string name) {
    Name = name ?? throw new ArgumentNullException(nameof(Name));
  }
}

...