Domain-Driven Design (DDD) was proposed with systems implemented in object-oriented languages ​​in mind. Therefore, when defining the design of these systems, some important types of objects stand out. Among them, DDD lists the following:

- Entities
- Value Objects
- Services
- Aggregates
- Repositories

These types of domain objects should be understood as the conceptual tools that a designer must use to successfully design a given system. For this reason, they are also called the building blocks of DDD. We will discuss each of them below.

### Entities and Value Objects

An entity is an object that possesses a unique identity, distinguishing it from other objects of the same class. For example, each User in our library is an entity, whose identifier is their university registration number.

On the other hand, value objects do not have a unique identifier. Thus, they are characterized only by their state, that is, by the values ​​of their attributes. For example, a library User's Address is a value object. Note that if two Addresses have exactly the same values ​​for street, number, city, zip code, etc., they will be identical.

Other examples of value objects include: Currency, Date, Phone, Email, Time, Color, etc.

Why distinguish between entities and value objects? Entities are more important objects, and we must, for example, carefully design how they will be persisted and then retrieved from a database. We must also be careful with the lifecycle of entities. For example, there may be rules governing the creation and removal of entities. In the case of our library, a User cannot be removed if they have a pending Loan.

Value objects, however, are simpler. They must also be immutable; that is, once created, it should not be possible to change their internal values. For example, to change a User's Address, we must discard the old object and create a new one with the new Address. The benefits of immutable objects have already been discussed in Chapter 9.

It is also interesting to mention that recently, some programming languages ​​have begun to offer syntactic support for implementing value objects. For example, in the most recent versions of Java, they can be implemented using records.

### Services

There are important domain operations that don't fit into entities and value objects. Therefore, the ideal is to create specific objects to implement these operations. In DDD jargon, these objects are called services. In some systems, it's common to see these objects also called managers or controllers.

The signature of a service object's operations can include entities and value objects. However, service objects should not have state; that is, they should be stateless. Therefore, they usually don't have attributes, but only methods.

Services are typically implemented as singletons, meaning they have only one instance during system execution.

### Aggregates

Aggregates are collections of entities and value objects. That is, sometimes it doesn't make sense to reason about entities and value objects individually. Instead, we have to think in groups of objects to have a view consistent with the domain we are modeling.

An aggregate has a root object, which must be an entity. Externally, the aggregate is accessed from this root. The root, in turn, references the aggregate's internal objects. However, these internal objects should not be visible to the rest of the system; that is, only the root can reference them.

Because they form a coherent unit, aggregates are persisted together in databases. Deleting an aggregate from main memory or a database implies deleting its root and all internal objects.

Since they are more complex objects with internal objects, it may be interesting to implement methods specifically for creating aggregates, which are called factories. That is, such methods are implementations of the design pattern of the same name.

### Repositories

To implement certain domain services, we first need to obtain references to specific objects.

For example, suppose a service lists the Loans made by a User. To implement it, we cannot assume that all aggregates of the Loan type are in main memory. In fact, in any real system, they are stored in a database.

A repository is then an object used to retrieve other domain objects from a database. Its purpose is to provide an abstraction that shields developers from concerns related to database access. Typically, repositories are created to retrieve entities or aggregates.

In other words, a repository offers an abstraction for the database used by the system and thus allows developers to remain focused on the domain, instead of having their attention diverted, at certain times, to a data storage technology. In more concrete terms, a repository allows manipulating domain objects as if they were lists (or collections) stored in main memory. The repository's internal implementation handles reading and saving these lists to the database.