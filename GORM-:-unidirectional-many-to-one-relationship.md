Payment1.groovy

```groovy
package com.kakao.buy.experimental

import com.kakao.buy.BaseDomain

class Payment1 extends BaseDomain {
	String note

	static constraints = {
		note(size: 0..64,)
	}

	static mapping = {
		datasource('experimental')
	}
}
```

Order1.groovy
```groovy
package com.kakao.buy.experimental

import com.kakao.buy.BaseDomain

class Order1 extends BaseDomain {
	Integer status
	Payment1 payment

	static constraints = {
	}

	static mapping = {
		datasource 'experimental'
	}
}
```

Domain1IntegrationSpec.groovy
```groovy
package com.kakao.buy.experimental

import grails.test.spock.IntegrationSpec

class Domain1IntegrationSpec extends IntegrationSpec {

	def setup() {
	}

	def cleanup() {
	}

	void "unidirectional many to one"() {
		when:

		Payment1 p1 = new Payment1(note: 'first')
		p1.save() // To avoid error, 'Not-null property references a transient value'.

		Order1 o1= new Order1(status: 100)
		o1.payment = p1
		o1.save()

		then:
		Payment1 loaded = Payment1.findByNote('first')
		loaded != null
	}
}
```

Generated DDL
```SQL
    create table order1 (
        id bigint not null auto_increment,
        created_at datetime,
        created_by varchar(255),
        modified_at datetime,
        modified_by varchar(255),
        payment_id bigint not null,
        status integer not null,
        primary key (id)
    ) ENGINE=InnoDB

    create table payment1 (
        id bigint not null auto_increment,
        created_at datetime,
        created_by varchar(255),
        modified_at datetime,
        modified_by varchar(255),
        note varchar(64) not null,
        primary key (id)
    ) ENGINE=InnoDB

    alter table order1 
        add constraint FK_ghgpfcfqfijgw0k08gb5hu60n 
        foreign key (payment_id) 
        references payment1 (id)

```