작성 중: [KIM, Jung-gyum](https://github.com/aragorn), 2016년 3월

Hibernate 또는 GORM 기반의 프로그래밍을 할 때, [DTO](http://martinfowler.com/eaaCatalog/dataTransferObject.html)를 사용하는 디자인 패턴은 장점이 별로 없다.

Domain 개체를 View Model로 사용하거나, JSON 이나 XML 로 변환하거나, 또다른 개체에 메쏘드 호출을 하며 파라미터로 사용하게 되는데, 이때 도메인 개체를 DTO 로 전환하여 사용하는 디자인 패턴을 사용하는 것은 좋은 디자인이 아니라고 본다. 조금 더 구체적으로 한정한다면, 공용 DTO 를 만들어 여러 경우에 사용하는 것은 디자인 실수이다.

DTO를 사용하는 것은 MyBatis 와 같은 SQL Mapper 기반의 프로그래밍을 할 때, 사용하였던 디자인 패턴을 ORM 에 적용한 것인데, ORM 적용할 때의 장점을 없애는 결함을 만들어 낸다. 몇가지 결함을 간단히 나열하면 다음과 같다.

* Hibernate, GORM 에서 아름답게 구현하여 제공하는 Lazy Loading, Joined Fetch 를 실질적으로 사용할 수 없게 만든다.
* Lazy loading 이 적용된 도메인 모델에 공용 DTO를 사용하는 것은 [N+1 Selects Problem](http://stackoverflow.com/questions/97197/what-is-the-n1-selects-issue) 을 만들어내는 주원인이다.
  * `Domain.get(id)`, `Domain.findAllBy...()` 을 이용해 상위 Domain 개체를 가져오는 경우, DTO 변환 과정에서 연결된 하위 Domain 개체들에 대해 반복적인 조회 SQL이 실행되고, 이것이 [N+1 Selects Problem](http://stackoverflow.com/questions/97197/what-is-the-n1-selects-issue) 이다. 
  * GORM 의 `findAllBy...()` 메쏘드, 즉 [Dynamic Finder](https://grails.github.io/grails-doc/latest/guide/GORM.html#finders)에서 Joined Fetch를 적용하려면, 레퍼런스를 잘 찾아보아야 한다.
    * http://spring.io/blog/2010/07/28/gorm-gotchas-part-3/
    * [Grails 레퍼런스](https://grails.github.io/grails-doc/3.0.x/guide/GORM.html#finders)에 따르면, Dynamic Finder 에서도 [Domain.list()](https://grails.github.io/grails-doc/latest/ref/Domain%20Classes/list.html) 메쏘드의 sort, pagination, fetch 등 파라미터를 사용할 수 있다. 그러나, 명시적인 예제, 레퍼런스를 찾기 힘들다.
  * 공용 DTO를 사용하게 되면, 여러 경우에 필요로 하는 모든 연결된 도메인, 속성들을 한번에 담게 되며, 관심있는 Domain 모델들만 선별하여 가져올 수 없게 된다.
  * 공용 DTO가 아닌 개별 DTO를 사용하는 것은 개별 JSON Marshaller 를 사용하는 것에 비해 장점이 없다.
* Domain 모델의 비즈니스 로직을 DTO에 한번 더 구현하게 만들고, 이러한 과정이 반복되면 비즈니스 로직을 담은 Service 클래스도 한번 더 중복으로 구현하게 된다.
  * Domain 모델에 구현될 메쏘드를 DTO 나 서비스 클래스에 구현할 수 밖에 강제되는 잘못된 상황이 종종 발생한다. 역으로, 서비스 클래스에 구현하는 것이 적절한 기능을 도메인 모델 내부에 적용하게 되는 잘못된 상황도 발생한다.
  * 예를 들어, 공용 Service 클래스가 Domain 모델을 DTO로 변환하여 넘겨주는 경우, 추가적인 기능을 덧붙이는 메쏘드를 DTO 에 삽입되는 방식으로 구현하기 쉽다. 또다른 개별 Service 클래스를 만들어, 공용 Service 클래스를 호출한 이후, DTO 를 변형하는 방식으로 구현하게 되기도 한다. 그러나, 이러한 코드들은 결국 Domain 의 메쏘드, Domain 을 직접 파라미터로 사용하는 Service 클래스와 중복 코드가 될 가능성이 높다. 완전히 중복되는 것도 아니면서, 부분적으로 중복되어 거의 유사한 메쏘드가 만들어지는 경우는, 개발자가 실수하기 쉽고, 오류를 만들기 쉽다.

Hibernate 또는 GORM 기반의 프로그래밍을 할 때에는, View Model 을 비롯해 대부분의 경우, Domain 모델 개체를 직접 사용하는 것이 적절하다. Domain 모델 개체를 직접 사용하는 경우, DTO 의 기능들은 다음과 같이 대체된다.

* 조회를 위해 Domain 모델을 가져오는 경우, Criteria 쿼리 또는 HQL 을 사용하여 `FetchMode.JOIN` 을 적용한다.
  * `FetchMode.JOIN`은 Eager Loading가 비슷하게 작동하기는 하나, 실제 SQL이 추가적으로 실행되지 않고, 여러 DB 테이블을 한번에 INNER JOIN 또는 OUTER JOIN 으로 묶는 쿼리가 실행된다. 즉, 잘 만드는 경우, 한번의 조회에 하나의 SQL이 실행된다.
  * 한번에 묶여서 가져온 값들은 View Model 에서 해당 값에 접근할 때, Lazy Loading 에 의해 추가적인 SQL이 실행되지 않으며, 이미 Hibernate 세션 영역에 로딩된 개체가 바로 연결되어 있고, 이 개체에 접근하게 된다.
* Domain 모델을 가져온 이후, 추가적으로 실행해야 하는 API 조회가 있는 경우, 조회된 값을 Domain 모델 내 `transients` 속성에 일시 저장하는 방법을 적용한다. 별도의 DTO를 만들어 확장된 일시적 속성을 관리하는 방식을 쓰지 않아도 된다.
  * 예를 들어, DB에 저장된 user_id 만으로 내부 API 를 조회하여 '이용자 별명' 문자열을 추가로 가져와야 하는 경우, DTO 를 사용하지 않더라도, Domain 개체 내에 `String nickname` 이라는 속성을 추가한 후, `static transients ['ㅜnickname',...]` 과 같이 일시적으로 사용되는 속성이라고 명시하면 된다.
* Domain 모델의 Relation 을 정의할 때, 가능하면 모두 Lazy Loading 을 적용하도록 구성한다.
  * 특정 Domain 모델에 접근할 때, 관심이 없는 다른 연결된 Domain 을 가져오지 않도록 만들기 위해, Lazy Loading 방식으로 연결한다.
  * 한번에 가져오고자 하는 연결된 모델들은 `FetchMode.JOIN`으로 자유롭게 지정할 수 있다.
* 공용 DTO를 이용해 JSON, XML 로 변환하지 않고, 각 경우에 필요한 JSON, XML Marshaller 를 명시적으로 정의한다.
  * 명시적으로 정의된 Marshaller 는 하나의 경우의 하나씩 만들어지기 때문에, 다른 경우에 의존적으로 작동하지 않고, 해당 기능만을 위해 자유롭게 재정의할 수 있다. 예를 들어, JSON 의 필드이름을 변경할 때, 공용 DTO를 사용하는 경우에는 추가는 할 수 있어도, 변경하거나 삭제하는 경우 다른 사용 경우를 모두 한번에 수정해야 한다. 외부 시스템과 연계된 경우에는 일괄적인 수정이 실질적으로 불가능해진다.
  * Grails 의 경우, `JSON.createNamedConfig('config_name')`, `JSON.use('config_name')`로 Marshaller 설정에 이름을 붙여 사용할 수 있다. `'config_name'`을 view file 의 이름과 유사하게 구분하면, 직관적으로 Marshaller 를 관리하기 쉽다.

이러한 사례들에 대해 더 구체적으로 살펴본다.

### 데이터를 조회하는 경우

Controller의 action 파라미터로 넘겨 받은 데이터 id를 이용해 Domain 개체를 가져온 후, 이 Domain 개체를 View Model 로 넘긴다. Domain 개체를 가져올 때, view 내에서 출력하려는 연결된 Domain 개체를 JOIN 하여 가져온다.



```groovy
class OrderController {
	def completed() {
		ViewType viewType = ViewType.of(request)
		Channel channel = Channel.of(params['channel'] as Long, viewType)
		Long id = params['id'] as Long

		Payment payment = frontOrderService.findPaymentUsingJoin(id)

		if (payment.status in [BillingPaySuccess]) {
			String layout = (channel.id == 3L ? 'main.farmer' : 'main.v2.header')
			render(view: "/order/completed", layout: layout, model: [
					channel: channel, viewType: viewType,
					title  : '주문완료',
					payment: payment,
			])
		} else if (payment.status in [BillingPayCreateSuccess]) {
			forward(action: 'waiting', params: params)
		} else {
			throw new ChannelOrderException("주문시 오류가 발생하였습니다.")
		}
	}
}
```

### FetchMode.JOIN 으로 도메인 모델 가져오기

도메인 개체를 가져올 때, GORM Criteria Query 또는 HQL Query 를 이용해 도메인 개체들을 하나의 SQL 로 가져온다. 아래와 같이 `FetchMode.JOIN`을 적용하면, Hibernate는 연결된 도메인 개체의 DB 테이블에 대해 INNER JOIN 또는 OUTER JOIN 을 적용하여 하나의 SQL 에서 해당 값들을 모두 가져온다.

`FetchMode.JOIN`을 적용하면, criteria.list() 는 SQL ResultSet 의 각 row 에 해당하는 도메인 개체를 넘겨주게 되고, SQL JOIN 에 따라 여러 row 에 반복적으로 동일한 도메인 개체가 나타날 수 있다. 이렇게 도메인 개체가 반복되는 경우, 중복되는 도메인 개체를 하나로 묶어서 결과를 만들어 내는 기능이 `criteria.listDistict()` 이다.
 
아래의 예제 코드의 경우와 같이 GORM의 [criteria.listDistinct()](https://grails.github.io/grails-doc/latest/ref/Domain%20Classes/createCriteria.html)를 사용하면, Payment 개체가 중복 없이 리스트에 담겨 넘어오게 되며, JOIN 된 여러 개체들은 Payment 의 속성에서 collection 에 담겨 넘어온다.

```groovy
	List<Payment> findPaymentsUsingJoin(List<Long> ids) {
		BuildableCriteria criteria = Payment.createCriteria()
		List<Payment> list = criteria.listDistinct() {
			'in'('id', ids)
			fetchMode('orders', FetchMode.JOIN)
			fetchMode('orders.orderItem', FetchMode.JOIN)
			fetchMode('orders.orderItemOption', FetchMode.JOIN)
			fetchMode('orders.shipping', FetchMode.JOIN)
			fetchMode('orders.shipping.userShippingAddress', FetchMode.JOIN)
			fetchMode('orders.refund', FetchMode.JOIN)
			fetchMode('refund', FetchMode.JOIN)

			order("id", "desc")
		} as List<Payment>
		logger.debug("done criteria.listDistinct(): size=${list.size()}")
		return list
	}
```

### Domain 에 `transients` 속성 사용하기

Order 에 선물받은 수신자의 id 정보만 저장되고, 닉네임을 내부 API로 가져와야 하는 경우를 가정해 본다. 아래 코드와 같이, Payment 에 속한 여러 Order 에 대해, 수신자 id (receiverTalkId) 를 리스트로 만들고, 이 리스트에 대해 API 를 호출할 수 있다. API의 응답 결과를 참조하여 Order 도메인 개체의 transient 속성인 receiverNickname 을 채울 수 있다.

이와 같은 방식으로 `static transients = [ ... ]` 설정을 활용하면, 영속적으로 저장되지 않는 속성을 Domain 개체에 적용할 수 있으며, 이러한 일시적 속성들은 view, JSON Marshaller 등에서 사용할 수 있다.

```groovy
class Order extends BaseDomain {
	// ...
	String receiverNickname
	// ...
	static transients = [
		'receiverNickname',
		// ...
	]
	// ...
}
```

```groovy
class Payment extends BaseDomain {
	// ...

	void fetchReceiverNickname() {
		fetchReceiverNickname(this.orders, icelandPApiService)
	}

	static void fetchReceiverNickname(Collection<Order> orders, def iceland) {
		List<Long> talkUserIds = orders*.receiverTalkId
				.flatten().collect({ it as Long }).unique().asList()
		def icelandResponse = iceland.getUserIdMapByUserIds(talkUserIds)
		Map<Integer,User> userIdMap = icelandResponse.userIdMap ?: [:]

		orders*.each({ Order it ->
			/* Long 을 Integer 로 올바르게 변환하여야 Map에서 항목을 찾을 수 있다. */
			Integer talkUserId = Integer.valueOf(it.receiverTalkId.intValue())
			User talkUser = userIdMap[talkUserId]

			// 선물하기 수신자 정보에서 talkUserId 는 필수항목이며, accountId 가 선택적이다.
			// receiverTalkId 를 기준으로 구매자와 수신자가 동일한지 여부를 판단한다.
			if ( it.receiverIsBuyer() ) {
				it.receiverNickname = "나에게"
			} else {
				it.receiverNickname = talkUser ? talkUser.nickname : "(알 수 없음)"
			}
		})
	}
	// ...
}
```

### JSON Marshaller 의 Named Config

`작성 중`

### Open Session In View 패턴에서 방어적 프로그래밍

OSIV 패턴을 사용할 때, View 내부에서 도메인 모델을 변경하여 의도하지 않은 데이터수정이 발생하는 것을 방지하는 것을 고려할 수 있다. View Template 내부의 코드를 개발자가 직접 코딩하여 문제가 발생하지 않도록 코드를 관리하는 것이 일차적인 해결책이 될 것이다. 그러나 더 방어적인 안전장치를 두겠다면, DTO 를 사용하지 않고, 도메인 개체를 View Model 를 사용하면서, 다음과 같이 접근할 수 있다.

`작성 중`