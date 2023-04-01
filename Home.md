
# Welcome to the dux-java wiki!

Welcome to Dux, A unidirectional state management system written for Java. The implementation is inspired by the Flux Architecture by Facebook and Dan Abramov's library Redux.

**Key Terminologies**

**Actions**- just a POJO which specifies an event that has occurred and needs to be handled by the store. It has two mandatory fields - Type which is a string which gives metadata info on what kind of event has occured and Payload which has the data required to update the store

**State** - State is also just a POJO which represents the entire application state / a slice of state depending on how you use the DuxStore.

**Store** - Centralized location where we keep all application state. The store does not allow users to directly modify its internal state but only accepts different types of actions and updates its internal state accordingly. in DuxJava the implementation of Store is called DuxStore.

**Dispatcher** - Dispatcher is responsible for sending the actions to the Store. In Flux Architecture the Dispatcher is separate from the store but similar to Redux in DuxJava also the dispatcher is part of the store itself.

**Reducer** - A reducer is a pure function which takes an action and the current state and returns a new state which has updated itself based on the type of action supplied. DuxStore supports only a single reducer but the library comes with the classic combineReducer function which can be used to club together multiple reducers.

**Pure / Idempotent Function** - Given the same inputs, it will return the same output, regardless of the number of times a function is called.


![image](https://user-images.githubusercontent.com/15171039/229263642-14bda76f-7bd9-4d7a-8199-948a5b8be082.png)
