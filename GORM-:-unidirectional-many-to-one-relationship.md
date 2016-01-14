Payment1.groovy

```groovy
package com.kakao.buy.experimental

class Payment1 extends BaseEntity {
	String note

	static constraints = {
		note size: 0..64
	}

	static mapping = {
		datasource('experimental')
	}
}
```

Order1.groovy
```groovy
package com.kakao.buy.experimental

class Order1 extends BaseEntity {
	Integer status
	Payment1 payment

	static constraints = {
	}

	static mapping = {
		datasource 'experimental'

	}
}
```

TwoDomainsIntegrationSpec.groovy
```groovy
package com.kakao.buy.experimental

import grails.test.spock.IntegrationSpec

class TwoDomainsIntegrationSpec extends IntegrationSpec {

	def setup() {
	}

	def cleanup() {
	}

	void "unidirectional many to one"() {
		when:

		Payment1 p1 = new Payment1(note: 'first')
		p1.save() // To avoid error, 'Not-null property references a transient value'.

		Order1 o1 = new Order1(status: 100)
		o1.payment = p1
		o1.save()

		then:
		Payment1 loaded = Payment1.findByNote('first')
		loaded != null
	}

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
}
```

Generated DDL
```SQL
    create table order1 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        payment_id bigint not null,
        status integer not null,
        primary key (id)
    ) ENGINE=InnoDB

    create table payment1 (
        id bigint not null auto_increment,
        created_at datetime not null,
        created_by varchar(64) not null,
        modified_at datetime not null,
        modified_by varchar(64) not null,
        note varchar(64) not null,
        primary key (id)
    ) ENGINE=InnoDB

    alter table order1 
        add constraint FK_ghgpfcfqfijgw0k08gb5hu60n 
        foreign key (payment_id) 
        references payment1 (id)

```