The Slice / Store APIs also provide a mechanism for auto backup of store state to a file on disk in the form of JSON.
This backup can be enabled and its triggered when application shuts down via a JVM Runtime hook.
This helps achieve a level of inbuilt persistence on part of the Store at the same time leaving proper persistence in the hand of the application layer.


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

We also provide a method to restore the state from the same backup file path which can be configured to run on startup by application layer or backup state on demand.

```java
slice.restoreFromFile(UserProfile.class);
slice.backupToFile();
```