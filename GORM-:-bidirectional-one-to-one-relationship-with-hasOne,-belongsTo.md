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

TwoDomainsIntegrationSpec.groovy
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