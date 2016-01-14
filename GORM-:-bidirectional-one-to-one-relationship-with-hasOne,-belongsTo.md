Payment5.groovy
```groovy
package com.kakao.buy.experimental

class Payment5 extends BaseEntity {
	String note

	static hasOne = [order: Order5]

	static constraints = {
		order unique: true
		note size: 0..64
	}

	static mapping = {
		datasource('experimental')
	}
}
```

Order5.groovy
```groovy
package com.kakao.buy.experimental

class Order5 extends BaseEntity {
	Integer status

//	Payment5 payment
	static belongsTo = [payment: Payment5]

	static constraints = {
	}

	static mapping = {
		datasource 'experimental'

	}
}
```

TwoDomainsIntegrationSpec.groovy - 정상 실행하는 코드
```groovy
	void "bidirectional one to one with hasOne and belongsTo"() {
		when:

		Payment5 p5 = new Payment5(note: 'fifth')

		Order5 o5 = new Order5(status: 200)
		//o5.payment = p5 // This can be omitted.
		o5.beforeValidate.call()

		p5.order = o5 // To avoid error, 'rejected value [null]'
		p5.save()

		then:
		Payment5 loaded = Payment5.findByNote('fifth')
		loaded != null
	}
```



TwoDomainsIntegrationSpec.groovy - 에러 발생하는 코드
```groovy
	void "bidirectional one to one with hasOne and belongsTo"() {
		when:

		Payment5 p5 = new Payment5(note: 'fifth')

		Order5 o5 = new Order5(status: 200)
		//o5.payment = p5 // This can be omitted.

		p5.order = o5 // To avoid error, 'rejected value [null]'
		p5.save()

		then:
		Payment5 loaded = Payment5.findByNote('fifth')
		loaded != null
	}
```

Generated DDL
```SQL
    create table order5 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        payment_id bigint not null,
        status integer not null,
        primary key (id)
    ) ENGINE=InnoDB

    create table payment5 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        note varchar(64) not null,
        primary key (id)
    ) ENGINE=InnoDB

    alter table order5 
        add constraint UK_ajjqmaibworuccjn6cgptpqm5  unique (payment_id)

    alter table order5 
        add constraint FK_ajjqmaibworuccjn6cgptpqm5 
        foreign key (payment_id) 
        references payment5 (id)
```

테스트 코드 실행 과정의 에러 메시지
```
--Output from bidirectional one to one with hasOne and belongsTo--
2016-01-14 18:30:10,710 [main] DEBUG experimental.BaseEntity  - beforeValidate is triggered.
Failure:  |
bidirectional one to one with hasOne and belongsTo(com.kakao.buy.experimental.TwoDomains1IntegrationSpec)
 |
grails.validation.ValidationException: Validation Error(s) occurred during save():
- Field error in object 'com.kakao.buy.experimental.Payment5' on field 'order.createdAt': rejected value [null]; codes [com.kakao.buy.experimental.Order5.createdAt.nullable.error.com.kakao.buy.experimental.Payment5.order.createdAt,com.kakao.buy.experimental.Order5.createdAt.nullable.error.order.createdAt,com.kakao.buy.experimental.Order5.createdAt.nullable.error.createdAt,com.kakao.buy.experimental.Order5.createdAt.nullable.error.java.util.Date,com.kakao.buy.experimental.Order5.createdAt.nullable.error,order5.createdAt.nullable.error.com.kakao.buy.experimental.Payment5.order.createdAt,order5.createdAt.nullable.error.order.createdAt,order5.createdAt.nullable.error.createdAt,order5.createdAt.nullable.error.java.util.Date,order5.createdAt.nullable.error,com.kakao.buy.experimental.Order5.createdAt.nullable.com.kakao.buy.experimental.Payment5.order.createdAt,com.kakao.buy.experimental.Order5.createdAt.nullable.order.createdAt,com.kakao.buy.experimental.Order5.createdAt.nullable.createdAt,com.kakao.buy.experimental.Order5.createdAt.nullable.java.util.Date,com.kakao.buy.experimental.Order5.createdAt.nullable,order5.createdAt.nullable.com.kakao.buy.experimental.Payment5.order.createdAt,order5.createdAt.nullable.order.createdAt,order5.createdAt.nullable.createdAt,order5.createdAt.nullable.java.util.Date,order5.createdAt.nullable,nullable.com.kakao.buy.experimental.Payment5.order.createdAt,nullable.order.createdAt,nullable.createdAt,nullable.java.util.Date,nullable]; arguments [createdAt,class com.kakao.buy.experimental.Order5]; default message [Property [{0}] of class [{1}] cannot be null]
- Field error in object 'com.kakao.buy.experimental.Payment5' on field 'order.createdBy': rejected value [null]; codes [com.kakao.buy.experimental.Order5.createdBy.nullable.error.com.kakao.buy.experimental.Payment5.order.createdBy,com.kakao.buy.experimental.Order5.createdBy.nullable.error.order.createdBy,com.kakao.buy.experimental.Order5.createdBy.nullable.error.createdBy,com.kakao.buy.experimental.Order5.createdBy.nullable.error.java.lang.String,com.kakao.buy.experimental.Order5.createdBy.nullable.error,order5.createdBy.nullable.error.com.kakao.buy.experimental.Payment5.order.createdBy,order5.createdBy.nullable.error.order.createdBy,order5.createdBy.nullable.error.createdBy,order5.createdBy.nullable.error.java.lang.String,order5.createdBy.nullable.error,com.kakao.buy.experimental.Order5.createdBy.nullable.com.kakao.buy.experimental.Payment5.order.createdBy,com.kakao.buy.experimental.Order5.createdBy.nullable.order.createdBy,com.kakao.buy.experimental.Order5.createdBy.nullable.createdBy,com.kakao.buy.experimental.Order5.createdBy.nullable.java.lang.String,com.kakao.buy.experimental.Order5.createdBy.nullable,order5.createdBy.nullable.com.kakao.buy.experimental.Payment5.order.createdBy,order5.createdBy.nullable.order.createdBy,order5.createdBy.nullable.createdBy,order5.createdBy.nullable.java.lang.String,order5.createdBy.nullable,nullable.com.kakao.buy.experimental.Payment5.order.createdBy,nullable.order.createdBy,nullable.createdBy,nullable.java.lang.String,nullable]; arguments [createdBy,class com.kakao.buy.experimental.Order5]; default message [Property [{0}] of class [{1}] cannot be null]
- Field error in object 'com.kakao.buy.experimental.Payment5' on field 'order.modifiedAt': rejected value [null]; codes [com.kakao.buy.experimental.Order5.modifiedAt.nullable.error.com.kakao.buy.experimental.Payment5.order.modifiedAt,com.kakao.buy.experimental.Order5.modifiedAt.nullable.error.order.modifiedAt,com.kakao.buy.experimental.Order5.modifiedAt.nullable.error.modifiedAt,com.kakao.buy.experimental.Order5.modifiedAt.nullable.error.java.util.Date,com.kakao.buy.experimental.Order5.modifiedAt.nullable.error,order5.modifiedAt.nullable.error.com.kakao.buy.experimental.Payment5.order.modifiedAt,order5.modifiedAt.nullable.error.order.modifiedAt,order5.modifiedAt.nullable.error.modifiedAt,order5.modifiedAt.nullable.error.java.util.Date,order5.modifiedAt.nullable.error,com.kakao.buy.experimental.Order5.modifiedAt.nullable.com.kakao.buy.experimental.Payment5.order.modifiedAt,com.kakao.buy.experimental.Order5.modifiedAt.nullable.order.modifiedAt,com.kakao.buy.experimental.Order5.modifiedAt.nullable.modifiedAt,com.kakao.buy.experimental.Order5.modifiedAt.nullable.java.util.Date,com.kakao.buy.experimental.Order5.modifiedAt.nullable,order5.modifiedAt.nullable.com.kakao.buy.experimental.Payment5.order.modifiedAt,order5.modifiedAt.nullable.order.modifiedAt,order5.modifiedAt.nullable.modifiedAt,order5.modifiedAt.nullable.java.util.Date,order5.modifiedAt.nullable,nullable.com.kakao.buy.experimental.Payment5.order.modifiedAt,nullable.order.modifiedAt,nullable.modifiedAt,nullable.java.util.Date,nullable]; arguments [modifiedAt,class com.kakao.buy.experimental.Order5]; default message [Property [{0}] of class [{1}] cannot be null]
- Field error in object 'com.kakao.buy.experimental.Payment5' on field 'order.modifiedBy': rejected value [null]; codes [com.kakao.buy.experimental.Order5.modifiedBy.nullable.error.com.kakao.buy.experimental.Payment5.order.modifiedBy,com.kakao.buy.experimental.Order5.modifiedBy.nullable.error.order.modifiedBy,com.kakao.buy.experimental.Order5.modifiedBy.nullable.error.modifiedBy,com.kakao.buy.experimental.Order5.modifiedBy.nullable.error.java.lang.String,com.kakao.buy.experimental.Order5.modifiedBy.nullable.error,order5.modifiedBy.nullable.error.com.kakao.buy.experimental.Payment5.order.modifiedBy,order5.modifiedBy.nullable.error.order.modifiedBy,order5.modifiedBy.nullable.error.modifiedBy,order5.modifiedBy.nullable.error.java.lang.String,order5.modifiedBy.nullable.error,com.kakao.buy.experimental.Order5.modifiedBy.nullable.com.kakao.buy.experimental.Payment5.order.modifiedBy,com.kakao.buy.experimental.Order5.modifiedBy.nullable.order.modifiedBy,com.kakao.buy.experimental.Order5.modifiedBy.nullable.modifiedBy,com.kakao.buy.experimental.Order5.modifiedBy.nullable.java.lang.String,com.kakao.buy.experimental.Order5.modifiedBy.nullable,order5.modifiedBy.nullable.com.kakao.buy.experimental.Payment5.order.modifiedBy,order5.modifiedBy.nullable.order.modifiedBy,order5.modifiedBy.nullable.modifiedBy,order5.modifiedBy.nullable.java.lang.String,order5.modifiedBy.nullable,nullable.com.kakao.buy.experimental.Payment5.order.modifiedBy,nullable.order.modifiedBy,nullable.modifiedBy,nullable.java.lang.String,nullable]; arguments [modifiedBy,class com.kakao.buy.experimental.Order5]; default message [Property [{0}] of class [{1}] cannot be null]

	at org.codehaus.groovy.grails.orm.hibernate.metaclass.AbstractSavePersistentMethod.doInvokeInternal(AbstractSavePersistentMethod.java:190)
	at org.codehaus.groovy.grails.orm.hibernate.metaclass.AbstractDynamicPersistentMethod.invoke(AbstractDynamicPersistentMethod.java:68)
	at org.codehaus.groovy.grails.orm.hibernate.HibernateGormInstanceApi.save(HibernateGormInstanceApi.groovy:156)
	at com.kakao.buy.experimental.TwoDomains1IntegrationSpec.bidirectional one to one with hasOne and belongsTo(TwoDomains1IntegrationSpec.groovy:84)
```