This application was created to demonstrate deploying a Websphere application to JBoss.  Leverage JBoss Windup to migrate the Websphere EJB and Web descriptors to JBoss EAP compatible configurations.

When this is deployed successfully, it demonstrates:

* RMI
* EJB 2.x Local & Remote Interfaces
* JAX-WS
* JAX-RS
* JMS
* JPA

The following URLs can be leveraged to execute the underlying services:

##RMI
```http://localhost:8080/sample-app-web/rest/BookingService/sendEvent?message=Hello world!```

##Remote EJB

```http://localhost:8080/sample-app-web/rest/BookingService/registerUser?name=Brad Davis&password=123123&userName=braddavis3```

##Local EJB
```http://localhost:8080/sample-app-web/rest/BookingService/sendNotification?message=Hello world!```

