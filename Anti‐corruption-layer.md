Sometimes, we need to integrate systems that are in different, delimited contexts. For example, system A needs to use services from system B, which may even be an external system, that is, from another organization. To prevent A from having to adapt and use, even partially, the ubiquitous language of B, an Anti-Corruption Layer can be used to mediate this communication.

This layer is formed by three main types of classes:

- Service Classes, whose methods will be called by A and therefore follow the ubiquitous language of that system.

- Adapter Classes, which convert the model and data types of B to the model and data types of A. In other words, these classes will isolate elements specific to B and prevent them from reaching system A.

- A Facade Class, used to access system B. The role of this class is to facilitate the use of B, especially when it is a legacy system with a complex and outdated interface.