Payment4.groovy
```groovy
package com.kakao.buy.experimental

class Payment4 extends BaseEntity {
	String note

	static hasOne = [order: Order4]

	static constraints = {
		order unique: true
		note size: 0..64
	}

	static mapping = {
		datasource('experimental')
	}
}
```

Order4.groovy
```groovy
package com.kakao.buy.experimental

class Order4 extends BaseEntity {
	Integer status
	Payment4 payment

	static constraints = {
	}

	static mapping = {
		datasource 'experimental'

	}
}
```

TwoDomainsIntegrationSpec.groovy
```groovy
	void "bidirectional one to one with unique"() {
		when:

		Payment4 p4 = new Payment4(note: 'fourth')

		Order4 o4 = new Order4(status: 100)
		//o4.payment = p4 // This can be omitted.

		p4.order = o4 // To avoid error, 'rejected value [null]'
		p4.save()

		then:
		Payment4 loaded = Payment4.findByNote('fourth')
		loaded != null
	}
```

Generated DDL
```SQL
    create table order4 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        payment_id bigint not null,
        status integer not null,
        primary key (id)
    ) ENGINE=InnoDB

    create table payment4 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        note varchar(64) not null,
        primary key (id)
    ) ENGINE=InnoDB

    alter table order4 
        add constraint UK_l6by7p0ut8ti08n8475n496r5  unique (payment_id)

    alter table order4 
        add constraint FK_l6by7p0ut8ti08n8475n496r5 
        foreign key (payment_id) 
        references payment4 (id)


```