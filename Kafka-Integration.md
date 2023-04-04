DuxStore has a built in integration with Kafka in the form of native producer. The producer can be instantiated during store definition and by default any state changes will be sent across to a specific Kafka topic in the form of a JSON string.

```java
Properties properties = new Properties();
// add all properties here such as bootstrap servers and authentication related properties

properties.setProperty("security.protocol", "SASL_SSL");
properties.setProperty("sasl.mechanism", "PLAIN");
properties.setProperty("sasl.jaas.config", "");
properties.setProperty("bootstrap.servers", "localhost:9092");

myStore.initializeKafkaProducer(properties, topicName);

myStore.dispatch(Utilities.actionCreator(ACTION_SET_AUTHOR, new Author(newAuthor)));
```

![image](https://user-images.githubusercontent.com/15171039/229747337-49c19b56-e8d1-4764-97e9-f5fc067922bf.png)
