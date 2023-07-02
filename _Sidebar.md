## Important Note from Author

**DuxSlice** is considered to be the default implementation that should be used unless you need some specific feature of the DuxStore like replaceReducer capability.

- It has a clean and modern API
- Uses Builder pattern to elegantly declare the store creation
- Removes capability of changing reducers, subscribers and middleware dynamically to encourage declarative implementations over imperative ones
- Simplify the API surface area

The constructor and static creators have been hidden on purpose to make the store declaration code clean and elegant.


## Sample Implementations


**Spring Boot Todo List REST API**

https://github.com/compscikaran/dux-spring-todo

**CQRS implementation**

https://github/com/compscikaran/dux-cqrs