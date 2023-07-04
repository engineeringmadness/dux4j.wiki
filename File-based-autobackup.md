The Slice / Store APIs also provide a mechanism for auto backup of store state to a file on disk in the form of json.
This backup can be enabled and its triggered when application shuts down via a JVM Runtime hook.


```java
 this.slice = new DuxSliceBuilder<UserProfile>()
                .setInitialState(new UserProfile("Karan Gupta", "karan@hello.com"))
                .addReducer("setEmail", (action, state) -> {
                    state.setEmail(action.getPayload().toString());
                    return state;
                })
                .enableAutoBackup("path to backup file location")
                .build();
```

We also provide a method to restore the state from the same backup file path which can be configured to run on startup by application

```java
slice.restoreFromFile(UserProfile.class);
```