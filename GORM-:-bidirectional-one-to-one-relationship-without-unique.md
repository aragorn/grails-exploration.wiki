Payment3.groovy
```groovy
package com.kakao.buy.experimental

class Payment3 extends BaseEntity {
	String note

	static hasOne = [order: Order3]

	static constraints = {
		note size: 0..64
	}

	static mapping = {
		datasource('experimental')
	}
}
```

Order3.groovy
```groovy
package com.kakao.buy.experimental

class Order3 extends BaseEntity {
	Integer status
	Payment3 payment

	static constraints = {
	}

	static mapping = {
		datasource 'experimental'

	}
}
```

TwoDomainsIntegrationSpec.groovy
```groovy
	void "bidirectional one to one without unique"() {
		when:

		Payment3 p3 = new Payment3(note: 'third')

		Order3 o3 = new Order3(status: 100)
		//o3.payment = p3 // This can be omitted.

		p3.order = o3 // To avoid error, 'rejected value [null]'
		p3.save()

		then:
		Payment3 loaded = Payment3.findByNote('third')
		loaded != null
	}
```

Generated DDL
```SQL
    create table order3 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        payment_id bigint not null,
        status integer not null,
        primary key (id)
    ) ENGINE=InnoDB

    create table payment3 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        note varchar(64) not null,
        primary key (id)
    ) ENGINE=InnoDB

    alter table order3 
        add constraint UK_d5gs803xocdfbpvhqvm8rrexi  unique (payment_id)

    alter table order3 
        add constraint FK_d5gs803xocdfbpvhqvm8rrexi 
        foreign key (payment_id) 
        references payment3 (id)
```