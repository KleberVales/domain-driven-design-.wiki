Ubiquitous Language (or Omnipresent Language) is a central concept in DDD. It consists of a set of terms that must be fully understood by both domain experts (system users) and developers (system implementers).

The figure makes it clear that there are terms known only to domain experts. Other terms, of a technological nature, are known only to developers. However, there is a set of terms that should be known by both, which form the Ubiquitous Language of the system.

The terms of the Ubiquitous Language are used for two purposes:

- To enable fluid communication between developers and domain experts.

- To name entities in the system code, such as classes, methods, attributes, packages, modules, database tables, API routes, etc.

In addition to clarifying the meaning of the terms in the ubiquitous language, it is important to define the relationships and associations that exist between them.

On the other hand, some terms are only within the domain of developers, such as proxy, observers, cache, layers, routes, among others. There are also terms known only to librarians, such as certain formats for defining ISBNs, which are not used in Brazil.

We must also define the relationships and associations between these terms, as exemplified below:

- A Book can have one or more Copies.

- A Reservation can be made for a maximum of three Books.

- There are three types of User: Student, Teacher, and External User.

- The library's Collection consists of a set of Books.

To document these relationships, a UML Class Diagram can be used, as we studied in Chapter 4. However, this diagram can be simple and lightweight. It does not need, for example, to include all the attributes and methods of each class.

