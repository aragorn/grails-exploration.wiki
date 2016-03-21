작성: [KIM, Jung-gyum](https://github.com/aragorn), 2016년 1월

## 들어가면서

Grails 의 ORM 인 GORM 을 사용하면서 도메인 모델과 물리적인 DB 모델의 연결이 궁금하였다. 단순한 도메인 모델에서 상대적으로 복잡한 도메인 모델까지, 각 경우의 DB 모델을 확인하는 실험을 진행하고자 한다.

* 개발환경
  * Grails 2.4.4, Hibernate 4, mysql-connector-java 5.1.26
    * runtime(':hibernate4:4.3.6.1')
    * runtime 'mysql:mysql-connector-java:5.1.26'
  * JDK 1.8.0_31
  * MariaDB 5.5.24
* 준비사항
  * [[GORM : prerequisite]]

## Two Domains

### [[GORM : unidirectional many to one relationship]]

여러 Order1 이 하나의 Payment1 으로 연결된다. hasOne, hasMany, belongsTo 연결을 갖지 않고, Order1 의 속성으로 Payment1 개체를 하나 갖는다.

    Order1 { Payment1 payment }
    Payment1 { .. } // nothing about Order1

https://grails.github.io/grails-doc/3.0.x/guide/GORM.html#manyToOneAndOneToOne 에서 언급된 Example A 에 해당한다.

### [[GORM : bidirectional many to one relationship]]

여러 Order2 이 하나의 Payment2 으로 연결된다. Payment2 에서 hasOne 연결로 Order2 를 연결하고, Order2 의 속성으로 Payment2 개체를 하나 갖는다.

    Order2 { belongsTo = [payment: Payment2] }
    Payment2 { .. } // nothing about Order2

https://grails.github.io/grails-doc/3.0.x/guide/GORM.html#manyToOneAndOneToOne 에서 언급한 Example B 에 해당한다.

DDL을 확인하면, Example A, Example B 의 DDL 이 동일하다. 다만, 도메인 사이의 의존관계가 다르다. Unidirectional 관계에서는 ```o1.payment = p1``` 이라는 연결 전에, ```p1.save()``` 가 호출되어야 하고, ```o1.save()``` 는 이후 별도로 호출해야 한다. Bidirectional 에서는 ```o2.payment = p2``` 이후 ```p2.save()``` 한번의 호출로 Order2 개체까지 모두 save 상태로 바뀐다.

### GORM : bidirectional one to one relationship

Payment3 은 하나의 Order3 을 갖는 1:1 관계이다. 이때, Payment3 이 부모 또는 상위 도메인이 된다.

    Order3 { Payment3 payment }
    Payment3 { hasOne = [order: Order3] }

DDL의 특징을 보면, Payment3 에는 Order3 와 관련된 속성이 추가되지 않는다. 상위 도메인이 되는 Payment3 에는 하위 도메인 Order3 와 연결된 속성, 제약조건이 만들어지지 않는 것이다. 두 도메인의 연결관계는 모두 Order3 의 매핑 테이블에 생성된다.

https://grails.github.io/grails-doc/3.0.x/guide/GORM.html#manyToOneAndOneToOne 에서 언급한 Example C 에 해당한다. 이때, GORM guide 에서는 unique 제약을 추가하는 것이 좋다고 권해주는데, 아래와 같은 실제 실험 결과를 보면, 두 가지 모두 DDL 은 동일하게 생성되고, Order 측에 payment_id 가 unique 하다는 제약 조건이 추가되어 있다.
* [[GORM : bidirectional one to one relationship without unique]]
* [[GORM : bidirectional one to one relationship with unique]]

### GORM : unidirectional one to one relationship

Payment5 은 하나의 Order5 을 갖는 1:1 관계이다. 이때, Payment5 이 부모 또는 상위 도메인이 된다. 그런데, 앞의 경우와는 달리, Order5 쪽에 Payment5 를 속성을 갖지 않는 경우를 가정한다.

    Order5 { .. } // nothing about Payment5
    Payment5 { hasOne = [order: Order5] }

이 경우, 빌드 이후 실행과정에서 transactionManager bean 을 생성하지 못하고, 비정상 종료한다. hasOne 속성이 있지만, bidirectional 이 아니라는 에러 메시지가 나타난다. 즉, 반대편인 Order5 쪽에 속성을 추가해야 한다는 것이다.

```stacktrace
  Error | Fatal error running tests: 
  Error creating bean with name 'transactionManagerPostProcessor': Initialization of bean failed; 
  nested exception is org.springframework.beans.factory.BeanCreationException: 
  Error creating bean with name 'transactionManager': 
  Cannot resolve reference to bean 'transactionManager_experimental' while setting constructor argument with key [5]; 
  nested exception is org.springframework.beans.factory.BeanCreationException: 
  Error creating bean with name 'transactionManager_experimental': 
  Cannot resolve reference to bean 'sessionFactory_experimental' while setting bean property 'sessionFactory';
  nested exception is org.springframework.beans.factory.BeanCreationException: 
  Error creating bean with name 'sessionFactory_experimental': 
  Invocation of init method failed; 
  nested exception is org.hibernate.MappingException: 
  hasOne property [Payment5.order] is not bidirectional. 
  Specify the other side of the relationship! (Use --stacktrace to see the full trace)
```

### [[GORM : bidirectional one to one relationship with hasOne, belongsTo]]

Payment5 은 하나의 Order5 을 갖는 1:1 관계이다. 이때, Payment5 이 부모 또는 상위 도메인이 된다. Order5 에 belongsTo 관계로 Payment5 를 연결하고, Payment5 에 hasOne 관계로 Order5 를 연결한다.

    Order5 { belongsTo = [payment: Payment5] }
    Payment5 { hasOne = [order: Order5] }

정상적으로 작동할 것 같은데, 아래의 테스트 코드가 작동하지 않는다. p5.save() 과정에서 p5.order 의 createdAt, createdBy 등이 null 이라는 에러 메시지가 발생한다.

    Payment5 p5 = new Payment5(note: 'fifth')
    Order5 o5 = new Order5(status: 200)
    p5.order = o5 // To avoid error, 'rejected value [null]'
    p5.save()

테스트 코드를 아래와 같이 실행하면, 정상적으로 작동하는 것으로 보인다.

    Payment5 p5 = new Payment5(note: 'fifth')
    Order5 o5 = new Order5(status: 200)
    o5.beforeValidate.call()

    p5.order = o5 // To avoid error, 'rejected value [null]'
    p5.save()

Grails 2.4.4 에서 beforeValidate() 이벤트 내부에서 개체의 값을 수정하면, 이것이 이후 validation 에 제대로 반영되지 않는 경우가 있는 것으로 보인다. bidirectional 1:1 관계를 맺겠다면, guide에서 제시된 방식으로 구현하는 것이 적절해 보인다.

----
작성 중

### [[GORM : unidirectional one to many relationship]]

Payment11 가 여러 Order11 를 갖는 1:N 관계이다. 이때, Payment11 가 부모 또는 상위 도메인이 된다.

### [[Grails 2.4.x GORM Explored : One-to-one Case2]]


Payment2.groovy
```groovy
```

Order2.groovy
```groovy
```

TwoDomainsIntegrationSpec.groovy
```groovy
```

Generated DDL
```SQL
```
