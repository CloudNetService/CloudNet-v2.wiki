This is a small overview of guidelines regarding new and changed code.

### Code style and conventions

All new and changed code must adhere to the [Java Code Conventions](https://www.oracle.com/technetwork/java/codeconventions-150003.pdf) from Oracle or the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html).  
We reserve to be lenient with existing code and arbitrary restrictions regarding row and column counts.

Use your IDE's formatter liberally and regularly. A code style file for IntelliJ exists and matches our preferred style.

### Do's and Don'ts

| Category                | Importance | What                                                                                                                                                                       | Example                                            |
| ----------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Modern Language Feature | High       | Use lambdas instead of anonymous classes. This improves readability and maintainability                                                                                    | Use `() -> {}` instead of `new Runnable() { ... }` |
| Modern Language Feature | High       | Use functional built-in types for lambdas and functional expressions instead of custom counterparts. There are numerous classes that have direct built-in variants in Java | Use `Consumer<T>` instead of `Runnabled<T>`        |
