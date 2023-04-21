To make the creation and usage of DuxStore easier a simpler API has been added called as DuxSlice. This is a wrapper on top of DuxStore which offers an easier way to declare the dux store. Using DuxSlice API we can specify a bunch of mini-reducers which can act on various attributes of state which eliminates the need for having one large reducer with tons of if else blocks or switch case statements.

DuxSlice provides a createSlice static method which can be called with a unique slice name, initial slice state,  A map of mini-reducers and a list of subscribers (optional).

```java

DuxSlice<UserProfile> slice = DuxSlice.createSlice(
                "slice1",
                new UserProfile("Karan Gupta", "karan@hello.com"),
                Map.ofEntries(
                        Map.entry("setEmail", (action, state) -> {
                            state.setEmail(action.getPayload().toString());
                            return state;
                        }),
                        Map.entry("setName", (action, state) -> {
                            state.setName(action.getPayload().toString());
                            return state;
                        })
                ),
                Arrays.asList(
                        (state) -> System.out.println(state),
                        (state) -> System.out.println("State has changed lol..")
                ));
```
The DuxSlice also provides type safety in the sense that you will be unable to dispatch an action which does not have a reducer registered which can process it. The actions are still dispatched using types but only types which were registered at the time of creation of slice will work with the store and any other values will throw exceptions

```
Consumer setName = slice.getAction("setName");
setName.accept(newName);

Consumer setEmail = slice.getAction("updateEmail"); // throws InvalidActionException as slice does not have any reducer corresponding to that action type
```
