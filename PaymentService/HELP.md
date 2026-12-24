# Getting Started

## Payment transactions

`POST /api/payment/makePayment/{policyNumber}` records a payment transaction. Card, UPI,
net banking, and wallet transactions are simulated as `COMPLETED`; cash, bank transfer, and
cheque transactions start as `PENDING` because they require manual settlement. No external
payment gateway is contacted. The JSON body requires a positive `amount` and a `paymentMethod`
value of `CARD`, `UPI`, `NET_BANKING`, `WALLET`, `CASH`, `BANK_TRANSFER`, or `CHEQUE`.
If `paymentMethod` is omitted or null, it defaults to `CARD`.

```json
{
  "amount": 125.50,
  "paymentMethod": "UPI"
}
```

`GET /api/payment/{policyNumber}` returns the policy's transactions, newest first.

### Reference Documentation

For further reference, please consider the following sections:

* [Official Apache Maven documentation](https://maven.apache.org/guides/index.html)
* [Spring Boot Maven Plugin Reference Guide](https://docs.spring.io/spring-boot/4.1.2/maven-plugin)
* [Create an OCI image](https://docs.spring.io/spring-boot/4.1.2/maven-plugin/build-image.html)
* [OpenFeign](https://docs.spring.io/spring-cloud-openfeign/reference/)
* [Spring Data JPA](https://docs.spring.io/spring-boot/4.1.2/reference/data/sql.html#data.sql.jpa-and-spring-data)
* [Spring Boot DevTools](https://docs.spring.io/spring-boot/4.1.2/reference/using/devtools.html)
* [Spring Web](https://docs.spring.io/spring-boot/4.1.2/reference/web/servlet.html)

### Guides

The following guides illustrate how to use some features concretely:

* [Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa/)
* [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
* [Serving Web Content with Spring MVC](https://spring.io/guides/gs/serving-web-content/)
* [Building REST services with Spring](https://spring.io/guides/tutorials/rest/)

### Additional Links

These additional references should also help you:

* [Declarative REST calls with Spring Cloud OpenFeign sample](https://github.com/spring-cloud-samples/feign-eureka)

### Maven Parent overrides

Due to Maven's design, elements are inherited from the parent POM to the project POM.
While most of the inheritance is fine, it also inherits unwanted elements like `<license>` and `<developers>` from the
parent.
To prevent this, the project POM contains empty overrides for these elements.
If you manually switch to a different parent and actually want the inheritance, you need to remove those overrides.
