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

https://grails.github.io/grails-doc/3.0.x/guide/GORM.html#manyToOneAndOneToOne 에서 언급된 Example A 에 해당한다.

### [[GORM : bidirectional many to one relationship]]

### [[GORM : bidirectional one to one relationship without unique]]

----
작성 중

### [[GORM : bidirectional one to one relationship with unique]]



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
