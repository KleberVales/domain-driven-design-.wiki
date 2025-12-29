Over time, software systems become more complex and comprehensive. Therefore, it's unrealistic to imagine that systems in large, complex organizations will possess a single domain model based on the same ubiquitous language.

Instead, it's natural for such organizations to have systems that serve users with different profiles and needs, complicating the definition of a ubiquitous language. The solution to this problem lies in breaking down these complex domains into smaller domains, which in DDD are called Bounded Contexts.

Example: Suppose our library has a finance department. This department has specific needs that begin to justify a separate project with its own language. For example, in this finance domain, the User class could even be called Client and have new attributes.