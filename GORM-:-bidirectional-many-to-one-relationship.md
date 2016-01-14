Payment2.groovy
```groovy
package com.kakao.buy.experimental

class Payment2 extends BaseEntity {
	String note

	static constraints = {
		note size: 0..64
	}

	static mapping = {
		datasource('experimental')
	}
}
```

Order2.groovy
```groovy
package com.kakao.buy.experimental

class Order2 extends BaseEntity {
	Integer status

	static belongsTo = [payment: Payment2]

	static constraints = {
	}

	static mapping = {
		datasource 'experimental'

	}
}
```

TwoDomainsIntegrationSpec.groovy
```groovy
	void "bidirectional many to one"() {
		when:

		Payment2 p2 = new Payment2(note: 'second')

		Order2 o2 = new Order2(status: 100)
		o2.payment = p2

		p2.save()

		then:
		Payment2 loaded = Payment2.findByNote('second')
		loaded != null
	}
```

Generated DDL
```SQL
    create table order2 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        payment_id bigint not null,
        status integer not null,
        primary key (id)
    ) ENGINE=InnoDB

    create table payment2 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        note varchar(64) not null,
        primary key (id)
    ) ENGINE=InnoDB

    alter table order2 
        add constraint FK_eaad62e9bhit505vuw069843i 
        foreign key (payment_id) 
        references payment2 (id)

```
